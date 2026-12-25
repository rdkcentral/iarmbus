# Spec Delta

## Purpose

IARM Bus provides a platform-agnostic inter-process communication bus for RDK middleware, offering named bus members, asynchronous events, synchronous RPC, and daemon-coordinated resource ownership and state-change notifications.

## ADDED Requirements

### Requirement: Member lifecycle ordering
A process SHALL use the bus in the order Init, Connect, (use), Disconnect, Term. Init identifies the process by a member name; Connect joins the bus; Disconnect leaves it; Term releases library resources and returns the library to its pre-Init state.

#### Scenario: Successful lifecycle
- **WHEN** a process calls Init with a member name, then Connect
- **THEN** both return success and the process can publish events, subscribe to events, register RPC methods, and invoke RPC

#### Scenario: Connect before Init
- **WHEN** a process calls Connect without a prior successful Init
- **THEN** the call reports an invalid-state result

#### Scenario: Disconnect while not connected
- **WHEN** a process calls Disconnect while not connected
- **THEN** the call reports an invalid-state result

#### Scenario: Term while not initialized
- **WHEN** a process calls Term while not initialized
- **THEN** the call reports an invalid-parameter result

#### Scenario: Term releases registrations
- **WHEN** a process calls Term after Disconnect
- **THEN** all locally registered event handlers and RPC methods are discarded and a later Init starts with none registered

### Requirement: Operations require a connected member
Event publish, event subscribe/unsubscribe, RPC registration, RPC invocation, event registration, and registration queries SHALL report an invalid-state result when the calling process is not both initialized and connected.

#### Scenario: Broadcast while disconnected
- **WHEN** a process that is not connected calls BroadcastEvent
- **THEN** the call reports an invalid-state result and no event is sent

#### Scenario: RPC call while disconnected
- **WHEN** a process that is not connected calls Call or Call_with_IPCTimeout
- **THEN** the call reports an invalid-state result

### Requirement: Name length limit
Member names and method names SHALL be limited to 64 characters including the terminating null (`IARM_MAX_NAME_LEN`), and over-length names SHALL be rejected with an invalid-parameter result where the API validates them.

#### Scenario: Over-length method name on registration
- **WHEN** a member registers an RPC method whose name is 64 or more characters
- **THEN** registration reports an invalid-parameter result

#### Scenario: Over-length member name in registration query
- **WHEN** a member queries registration status with a member name of 64 or more characters
- **THEN** the query reports an invalid-parameter result

### Requirement: Daemon member registration on connect
When a non-daemon member connects, the bus SHALL register that member with the daemon; when it disconnects, the bus SHALL unregister it. The daemon itself, which uses the member name `Daemon`, SHALL NOT register with itself.

#### Scenario: Member becomes registered
- **WHEN** a member named "A" connects successfully
- **THEN** the daemon's registry contains "A" and a registration query for "A" reports it as registered

#### Scenario: Member leaves the bus
- **WHEN** member "A" disconnects
- **THEN** the daemon's registry no longer contains "A"

#### Scenario: Duplicate member name reconnects
- **WHEN** a member connects using a name already present in the daemon registry
- **THEN** the daemon removes the stale entry and registers the new one

### Requirement: Registration status query
The bus SHALL let a connected member ask whether a named member is currently registered with the daemon, returning success with the flag set only when the member is registered.

#### Scenario: Registered member
- **WHEN** a connected member queries a member name that is registered
- **THEN** the query returns success and sets the registered flag to 1

#### Scenario: Unregistered member
- **WHEN** a connected member queries a member name that is not registered
- **THEN** the query returns a failure result and sets the registered flag to 0

#### Scenario: Null arguments
- **WHEN** the member name or the result pointer is NULL
- **THEN** the query reports an invalid-parameter result

### Requirement: Event publication
A connected member SHALL be able to publish an event identified by an owner name and event id with a data payload, and publication SHALL return once the event is sent without waiting for subscribers to finish handling it.

#### Scenario: Subscriber receives event
- **WHEN** member A publishes event E with owner "A" and a payload, and member B has subscribed to owner "A" event E
- **THEN** B's handler is invoked with owner "A", event id E, the payload bytes, and the payload length

#### Scenario: Null payload
- **WHEN** a member publishes an event with a NULL data pointer
- **THEN** publication reports an invalid-parameter result

#### Scenario: Over-length owner name
- **WHEN** a member publishes an event with an owner name longer than 64 characters
- **THEN** publication reports an invalid-parameter result

#### Scenario: Subscribers on different bus instances
- **WHEN** a subscriber is connected to a different bus instance than the publisher
- **THEN** the subscriber does not receive the event

### Requirement: Event subscription management
A connected member SHALL be able to subscribe a handler to an (owner name, event id) pair, remove all handlers for a pair, or remove one specific handler. A NULL handler SHALL be rejected, and registering the same handler twice for the same pair SHALL be rejected.

#### Scenario: Duplicate handler
- **WHEN** a member registers the same handler for the same owner and event id a second time
- **THEN** registration reports an invalid-parameter result and the handler is still invoked only once per event

#### Scenario: Multiple distinct handlers
- **WHEN** a member registers two different handlers for the same owner and event id
- **THEN** both handlers are invoked when that event is received

#### Scenario: NULL handler
- **WHEN** a member registers or removes a NULL handler
- **THEN** the call reports an invalid-parameter result

#### Scenario: Remove specific handler
- **WHEN** a member removes one of two handlers registered for the same pair
- **THEN** the removed handler is no longer invoked and the other continues to be invoked

#### Scenario: Remove unknown handler
- **WHEN** a member removes a handler that is not registered for the pair
- **THEN** the call reports an invalid-parameter result

### Requirement: Event handler dispatch context
Event handlers and RPC handlers SHALL be invoked on the library's own dispatch thread for the receiving process, not on the thread that published the event or issued the call.

#### Scenario: Handler runs asynchronously
- **WHEN** a subscribed event arrives
- **THEN** the handler runs on a library dispatch thread while the publisher's call has already returned

### Requirement: RPC method registration
A connected member SHALL be able to register a named RPC method with a handler so that other members can invoke it by (owner name, method name).

#### Scenario: Registered method is invokable
- **WHEN** member A registers method "M" and member B calls owner "A" method "M"
- **THEN** A's handler is invoked with the caller's argument bytes

#### Scenario: NULL method name
- **WHEN** a member registers a method with a NULL name
- **THEN** registration reports an invalid-parameter result

### Requirement: RPC invocation
A connected member SHALL be able to invoke a named method on another member synchronously, with the handler's modifications to the argument buffer copied back to the caller and the handler's result code returned.

#### Scenario: Output returned to caller
- **WHEN** a handler writes output fields into the argument buffer and returns success
- **THEN** the caller's argument buffer contains the output and the call returns success

#### Scenario: Handler failure
- **WHEN** the handler returns a non-success result
- **THEN** the call returns that result

#### Scenario: Transport failure
- **WHEN** the call cannot be delivered or no reply is received
- **THEN** the call reports an IPC-core-failure result

#### Scenario: No argument
- **WHEN** the caller passes a NULL argument with length 0
- **THEN** the call is still delivered to the handler

### Requirement: RPC timeout control
The bus SHALL let a caller specify a reply timeout in milliseconds, with a default timeout value and an infinite timeout value defined by the API.

#### Scenario: Reply within timeout
- **WHEN** a caller invokes a method with an explicit timeout and the handler replies within it
- **THEN** the call returns the handler's result

#### Scenario: Reply exceeds timeout
- **WHEN** the handler does not reply within the specified timeout
- **THEN** the call returns without a successful result

### Requirement: By-value argument transfer
RPC arguments and event payloads SHALL be transferred as opaque byte copies of the stated length; pointers inside them are not dereferenced across processes.

#### Scenario: Payload copied by value
- **WHEN** a payload structure is sent
- **THEN** the receiver gets a byte-for-byte copy of the sender's bytes of the stated length

### Requirement: Daemon RPC argument size enforcement
The daemon SHALL reject a call to any of its own methods whose argument size does not exactly equal the size of that method's parameter structure, returning an invalid-parameter result without running the handler.

#### Scenario: Undersized argument
- **WHEN** a caller invokes a daemon method with an argument smaller than the expected structure
- **THEN** the call returns an invalid-parameter result

#### Scenario: Oversized argument
- **WHEN** a caller invokes a daemon method with an argument larger than the expected structure
- **THEN** the call returns an invalid-parameter result

#### Scenario: Exact size
- **WHEN** a caller invokes a daemon method with the exact expected size
- **THEN** the handler runs normally

### Requirement: Member name validation in daemon
The daemon SHALL reject member-name inputs that are NULL, empty, or not null-terminated within 64 bytes, with an invalid-parameter result.

#### Scenario: Empty member name
- **WHEN** a RegisterMember request carries an empty member name
- **THEN** the daemon returns an invalid-parameter result and adds no member

#### Scenario: Unterminated name
- **WHEN** a request carries a member name with no null terminator in its 64-byte field
- **THEN** the daemon returns an invalid-parameter result

#### Scenario: Unregister unknown member
- **WHEN** UnRegisterMember names a member that is not registered
- **THEN** the daemon returns an invalid-state result

### Requirement: Resource ownership grant
The daemon SHALL arbitrate exclusive ownership of resources (focus, decoder 0/1, plane 0/1, power, resolution), granting an unowned resource to a registered requester. A member SHALL be required to have registered the ReleaseOwnership method before it can request ownership.

#### Scenario: Unowned resource
- **WHEN** a registered member that has registered ReleaseOwnership requests an unowned resource
- **THEN** the request succeeds and that member becomes the owner

#### Scenario: Requester lacks ReleaseOwnership
- **WHEN** a member that has not registered ReleaseOwnership requests a resource
- **THEN** the request reports an invalid-state result

#### Scenario: Invalid resource type
- **WHEN** a member requests a resource type outside the defined range
- **THEN** the request reports an invalid-parameter result

#### Scenario: Unregistered requester
- **WHEN** a requester name not present in the daemon registry requests ownership
- **THEN** the daemon reports an invalid-parameter result

### Requirement: Resource ownership transfer
When a resource is owned by another member, the daemon SHALL ask the current owner to release it and, only if that call succeeds, transfer ownership to the requester.

#### Scenario: Owner releases
- **WHEN** member B requests a resource owned by member A and A's ReleaseOwnership handler returns success
- **THEN** B becomes the owner and the request succeeds

#### Scenario: Owner refuses
- **WHEN** A's ReleaseOwnership handler returns failure
- **THEN** A remains the owner and the request returns that failure

#### Scenario: Already owner
- **WHEN** the current owner requests the same resource again
- **THEN** the request reports an invalid-state result and ownership is unchanged

### Requirement: Resource release and availability event
The daemon SHALL let the current owner release a resource and SHALL then broadcast a resource-available event from owner `Daemon` carrying the resource type.

#### Scenario: Owner releases
- **WHEN** the owner of a resource releases it
- **THEN** the resource becomes unowned and the resource-available event is broadcast with that resource type

#### Scenario: Non-owner releases
- **WHEN** a member that does not own the resource releases it
- **THEN** the release reports an invalid-state result and no event is broadcast

#### Scenario: Invalid resource type
- **WHEN** a release names a resource type outside the defined range
- **THEN** the release reports an invalid-parameter result

### Requirement: Ownership cleanup on unregister
When a member is unregistered while owning resources, the daemon SHALL clear that member's ownership of every resource it held.

#### Scenario: Owner disconnects
- **WHEN** a member that owns a resource disconnects
- **THEN** the resource becomes unowned and another member can obtain it without a ReleaseOwnership call

### Requirement: Coordinated change notifications
The daemon SHALL provide power pre-change, deep-sleep wakeup, resolution pre-change, resolution post-change, and system-mode change operations (system modes: normal, EAS, warehouse). Each SHALL call the matching method on every registered member that has declared that method as a change handler, passing the supplied parameters.

#### Scenario: Handler members are called
- **WHEN** a power pre-change is requested with new and current states and members A and B declared PowerPreChange handlers
- **THEN** both A and B are called with the same new and current states

#### Scenario: Non-handler members skipped
- **WHEN** member C has not declared the matching handler
- **THEN** C is not called

#### Scenario: Resolution parameters
- **WHEN** a resolution pre-change or post-change is requested with a width and height
- **THEN** handler members receive that width and height

#### Scenario: One handler fails
- **WHEN** one member's handler returns failure
- **THEN** the remaining members are still called and the daemon operation returns success

#### Scenario: NULL parameters
- **WHEN** a change operation is invoked with NULL parameters
- **THEN** it reports an invalid-parameter result

### Requirement: Change handler declaration
A non-daemon member registering an RPC method named PowerPreChange, DeepSleepWakeup, ResolutionPreChange, ResolutionPostChange, or SysModeChange SHALL be recorded by the daemon as a handler for that change; registering other method names SHALL NOT declare a handler.

#### Scenario: Handler declared
- **WHEN** a member registers the method "PowerPreChange"
- **THEN** subsequent power pre-change operations call that member

#### Scenario: Duplicate declaration
- **WHEN** the same member declares the same change handler more than once
- **THEN** the member is recorded once and called once per change

#### Scenario: Ordinary method
- **WHEN** a member registers a method with any other name
- **THEN** the daemon records no change handler for it

### Requirement: Daemon service lifecycle
The daemon SHALL start after the system D-Bus, join the bus as `Daemon`, expose its member, ownership, change-notification, and registration-query methods, register the daemon event range, signal readiness to the service manager when built with that support, and on SIGINT or SIGTERM disconnect and exit cleanly.

#### Scenario: Startup
- **WHEN** the daemon starts
- **THEN** it is connected as `Daemon`, its methods are callable by members, and readiness is signaled to the service manager when supported

#### Scenario: Shutdown signal
- **WHEN** the daemon receives SIGINT or SIGTERM
- **THEN** it disconnects from the bus, terminates the library, and exits

#### Scenario: Fresh state on restart
- **WHEN** the daemon restarts
- **THEN** the member registry and resource ownership table are empty

### Requirement: Well-known bus identity
The bus SHALL be reachable under the well-known name `com.comcast.rdk.iarm.bus`, with member method calls and event signals carried on distinct D-Bus interfaces so that members connected to the same bus can interoperate.

#### Scenario: Same bus instance
- **WHEN** two members connect to the system bus using the default bus name
- **THEN** they can exchange events and RPC calls

### Requirement: Optional trace context propagation
When built with trace-parent support, a caller SHALL be able to set a W3C traceparent that is attached to the next outgoing RPC or event on that thread and exposed to the receiving handler; without that support, setting is a no-op and retrieval returns NULL.

#### Scenario: Propagation enabled
- **WHEN** a caller sets a valid traceparent and then invokes an RPC
- **THEN** the callee's handler can read the same traceparent, and the value is cleared after that one outgoing call

#### Scenario: Invalid traceparent
- **WHEN** a caller sets a malformed traceparent
- **THEN** no traceparent is attached to the next call

#### Scenario: Propagation not built
- **WHEN** the library is built without trace-parent support
- **THEN** GetTraceparent returns NULL

### Requirement: Process-local memory allocation
The library SHALL provide typed allocation and release for process-local memory, with allocation failure reported as an out-of-memory result.

#### Scenario: Allocation failure
- **WHEN** an allocation cannot be satisfied
- **THEN** the call reports an out-of-memory result
