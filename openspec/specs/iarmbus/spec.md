# iarmbus Specification

## Overview
IARM Bus provides a platform-agnostic inter-process communication bus for RDK middleware, offering named bus members, asynchronous events, synchronous RPC, and daemon-coordinated resource ownership and state-change notifications.

## Purpose
IARM Bus provides a platform-agnostic inter-process communication bus for RDK middleware, offering named bus members, asynchronous events, synchronous RPC, and daemon-coordinated resource ownership and state-change notifications.

## Description
This spec covers two cooperating roles: the client library that every middleware process links against, and the bus daemon (member name `Daemon`) that coordinates the bus. Client processes join as uniquely named members, exchange asynchronous events and synchronous RPC calls, and rely on the daemon for member registration, exclusive resource ownership, and ordered change notifications (power, deep-sleep wakeup, resolution, system mode). Members connected to different bus instances cannot communicate.

## Requirements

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

#### Scenario: Over-length member name on Init
- **WHEN** a process calls Init with a member name of 64 or more characters
- **THEN** Init reports an invalid-parameter result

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

### Requirement: Unique bus names per member
Init SHALL acquire three non-replaceable D-Bus names derived from the member name (the base name, a `.Event` name, and a `.Method` name, all under the `process.iarm.` prefix) and SHALL report an IPC-core failure if the bus is unreachable or any of the names is already held.

#### Scenario: Name held by another connection
- **WHEN** another connection already owns one of the three names for the requested member
- **THEN** Init reports an IPC-core-failure result

#### Scenario: Bus unreachable
- **WHEN** the system bus address cannot be reached
- **THEN** Init reports an IPC-core-failure result

#### Scenario: Replacement attempt
- **WHEN** another connection tries to take over a name held by a connected member, requesting replacement
- **THEN** the request is refused and the connected member keeps the name

### Requirement: Event signal name validity
BroadcastEvent SHALL report an invalid-parameter result when the owner name cannot be used as a D-Bus signal member name, even though the same name is accepted for Init and Connect.

#### Scenario: Hyphenated member name
- **WHEN** a member named with a hyphen connects and broadcasts an event under its own name
- **THEN** BroadcastEvent reports an invalid-parameter result

### Requirement: Daemon unavailability
When the daemon is not reachable, operations that depend on it (registration query, resource ownership, and change notifications) SHALL report an invalid-state result, while purely local operations such as RPC registration and Disconnect SHALL still succeed.

#### Scenario: Daemon stopped while connected
- **WHEN** the daemon stops and a connected member requests ownership or issues a change notification
- **THEN** the call reports an invalid-state result

#### Scenario: Registration query without daemon
- **WHEN** a connected member queries registration while the daemon is stopped
- **THEN** the query reports an invalid-state result and sets the registered flag to 0

#### Scenario: Local registration still works
- **WHEN** a member registers an RPC method while the daemon is stopped
- **THEN** the registration succeeds locally

### Requirement: Malformed message tolerance
The library SHALL ignore inbound D-Bus messages that are malformed, carry an inconsistent size, use a foreign interface, or have no matching registered handler, without invoking callbacks, and SHALL contain exceptions thrown by event or RPC handlers.

#### Scenario: Malformed signal or method call
- **WHEN** a signal or method call arrives with missing or invalid fields, or a declared size that does not match its payload
- **THEN** no handler is invoked and the process continues running

#### Scenario: Foreign interface
- **WHEN** a message arrives on an interface other than the IARM method and signal interfaces
- **THEN** it is not delivered to any IARM handler

#### Scenario: Handler throws
- **WHEN** a registered event or RPC handler throws an exception
- **THEN** the exception does not propagate out of the dispatch thread

#### Scenario: Unregistered method
- **WHEN** a method call names a method with no registered handler
- **THEN** no handler runs and the library keeps dispatching

### Requirement: RPC reply validation
The library SHALL accept an RPC reply only if its size is consistent with the caller's argument buffer, and SHALL leave the caller's argument and result unchanged when a reply is malformed.

#### Scenario: Reply size mismatch
- **WHEN** the reply payload size differs from the caller's argument size
- **THEN** the call reports a failure result and the caller's argument is not modified

#### Scenario: Reply declares data but carries none
- **WHEN** a reply declares a positive size but contains no data
- **THEN** the call reports a failure result and the caller's argument is not modified

### Requirement: Diagnostic logging
The library SHALL send diagnostic messages to the callback registered through IARM_Bus_RegisterForLog, or to standard output when none is registered, writing each message verbatim (never as a format string) and truncated to fewer than 200 characters. Diagnostic dump helpers SHALL produce no output.

#### Scenario: Callback registered
- **WHEN** a log callback is registered and the library logs a message such as the not-initialized notice from Term
- **THEN** the callback receives the message text

#### Scenario: No callback
- **WHEN** no log callback is registered
- **THEN** the message is written to standard output

#### Scenario: Message containing format specifiers
- **WHEN** a logged message contains `%` sequences
- **THEN** they are output literally

#### Scenario: Dump helpers
- **WHEN** the component-dump or memory-statistics helpers run as the library registers calls, events, or listeners, or terminates
- **THEN** no output is produced and behavior is unchanged

### Requirement: Dispatch thread naming
The library SHALL name each member's dispatch thread by appending the suffix `_IARMD` to the member name, truncating the member name so that the thread name does not exceed 15 characters.

#### Scenario: Short member name
- **WHEN** a member named "Cec" connects
- **THEN** its dispatch thread is named "Cec_IARMD"

#### Scenario: Long member name
- **WHEN** a member name is longer than 9 characters
- **THEN** the thread name uses the first 9 characters followed by `_IARMD`

### Requirement: Library context access
The library SHALL return its context handle while a member is initialized and NULL before Init and after Term.

#### Scenario: Context lifetime
- **WHEN** a process calls the context accessor before Init, after Init, and after Term
- **THEN** it returns NULL, a non-NULL handle, and NULL respectively

### Requirement: PID file writing
IARM_Bus_WritePIDFile SHALL write the calling process id followed by a newline to the given path, and SHALL log an error without failing the caller if the file cannot be opened or fully written. When built with a PID file path, the daemon SHALL write `iarmbusd.pid` in that directory at startup.

#### Scenario: Writable path
- **WHEN** a process calls WritePIDFile with a writable path
- **THEN** the file contains the process id

#### Scenario: Unwritable path
- **WHEN** the path cannot be opened or the write is incomplete
- **THEN** an error is logged and the call returns normally

### Requirement: Daemon heartbeat and command line
While running, the daemon SHALL log a heartbeat message every 300 seconds, and SHALL accept `--debugconfig <file>` to select a logger configuration, tolerating a trailing `--debugconfig` with no value.

#### Scenario: Trailing option without value
- **WHEN** the daemon is started with `--debugconfig` as its last argument
- **THEN** it starts normally without a configuration file

#### Scenario: Idle daemon
- **WHEN** the daemon has been running for 300 seconds
- **THEN** a heartbeat message is logged

## Architecture / Design

IARM Bus uses a hub-and-spoke model: one daemon process coordinates the bus, and every middleware process (including the daemon, as member `Daemon`) links the same client library.

```mermaid
flowchart LR
    subgraph Client["Client process"]
        App["Middleware code"] --> Bus["Bus API\n(libIBus-dbus.c)"]
        Bus --> Core["Transport core\n(libIARM-dbus.c)"]
        Core --> Dsp["Dispatch threads"]
    end
    subgraph Daemon["IARMDaemonMain"]
        DMain["Process entry\n(IARMDaemonMain-dbus.c)"] --> DLib["Daemon logic\n(libIBusDaemon-dbus.c)"]
        DLib --> Reg["Member registry"]
        DLib --> Own["Resource ownership table"]
        DLib --> Pre["Change-handler list"]
    end
    Core -- "D-Bus system bus" --> DLib
    Core -- "events and RPC" --> Core2["Other members"]
```

Component mapping:

| Component | Responsibility | Code |
| --- | --- | --- |
| Bus API | Member lifecycle, events, RPC, daemon-facing calls, traceparent, PID file, logging | core/libIBus-dbus.c |
| Transport core | D-Bus connections, message build and filter, dispatch threads, memory helpers | core/libIARM-dbus.c |
| Daemon logic | Member registry, resource ownership, change notifications | core/libIBusDaemon-dbus.c |
| Daemon entry | Signals, logger setup, readiness, heartbeat, PID file | core/IARMDaemonMain-dbus.c |
| Public headers | API, constants, parameter types, traceparent helpers | core/include/*.h |
| Service unit | Start ordering after the system D-Bus | conf/iarmbusd.service |
| Legacy native backend | Same client and daemon API on the non-D-Bus backend; not part of the current build (see Open Queries) | core/libIBus.c, core/libIARM.c, core/libIBusDaemon.c, core/IARMDaemonMain.c |
| Member template | Skeleton showing how a new member uses the API | template/barMgr.c, template/barMgrMain.c |

Design notes:
- Each process holds three D-Bus connections: one for inbound dispatch, one for outbound event signals, and one for outbound blocking RPC calls. Only the inbound connection has a dispatch thread started.
- A process-wide recursive mutex protects the registered-call list and the event-handler list.
- Member registry, ownership table, and change-handler list are held in memory only and start empty on every daemon start.

## External Interfaces

Result codes (`IARM_Result_t`): `IARM_RESULT_SUCCESS`, `IARM_RESULT_INVALID_PARAM`, `IARM_RESULT_INVALID_STATE`, `IARM_RESULT_IPCCORE_FAIL`, `IARM_RESULT_OOM`.

Constants: bus name `com.comcast.rdk.iarm.bus`; daemon member name `Daemon`; maximum name length 64 including the terminator; RPC timeout `IARM_METHOD_IPC_TIMEOUT_DEFAULT` (-1) and `IARM_METHOD_IPC_TIMEOUT_INFINITE` (0x7fffffff), in milliseconds when explicit.

Client API (`libIBus.h`):

| Function | Inputs | Outputs / errors |
| --- | --- | --- |
| `IARM_Bus_Init(name)` | member name | SUCCESS; INVALID_PARAM (over-length name); INVALID_STATE (already initialized); IPCCORE_FAIL (bus or name unavailable) |
| `IARM_Bus_Term()` | none | SUCCESS; INVALID_PARAM (not initialized) |
| `IARM_Bus_Connect()` / `IARM_Bus_Disconnect()` | none | SUCCESS; INVALID_STATE |
| `IARM_Bus_BroadcastEvent(owner, id, data, len)` | owner name, event id, payload | SUCCESS; INVALID_STATE; INVALID_PARAM |
| `IARM_Bus_RegisterEventHandler(owner, id, handler)` | owner, event id, callback | SUCCESS; INVALID_PARAM (NULL or duplicate handler); INVALID_STATE; IPCCORE_FAIL; OOM |
| `IARM_Bus_UnRegisterEventHandler(owner, id)` | owner, event id | SUCCESS; INVALID_PARAM; INVALID_STATE; IPCCORE_FAIL |
| `IARM_Bus_RemoveEventHandler(owner, id, handler)` | owner, event id, callback | SUCCESS; INVALID_PARAM; INVALID_STATE |
| `IARM_Bus_RegisterEvent(maxEventId)` | highest event id | SUCCESS; INVALID_STATE |
| `IARM_Bus_RegisterCall(method, handler)` | method name, callback | SUCCESS; INVALID_PARAM; INVALID_STATE; OOM |
| `IARM_Bus_Call(owner, method, arg, len)` | owner, method, in/out buffer | SUCCESS or the handler's result; INVALID_STATE; IPCCORE_FAIL; OOM |
| `IARM_Bus_Call_with_IPCTimeout(..., timeout)` | as Call plus timeout in ms | as Call |
| `IARM_Bus_IsConnected(member, &flag)` | member name, result flag | SUCCESS with flag 1; failure with flag 0; INVALID_PARAM; INVALID_STATE |
| `IARM_Bus_SetTraceparent(tp)` / `IARM_Bus_GetTraceparent()` | W3C traceparent string / none | no-op and NULL when built without trace support |
| `IARM_Bus_RegisterForLog(cb)` | log callback | none |
| `IARM_Bus_WritePIDFile(path)` | file path | none (errors logged) |

Daemon API (`libIBusDaemon.h`): `IARM_BusDaemon_RequestOwnership(resource)`, `IARM_BusDaemon_ReleaseOwnership(resource)`, `IARM_BusDaemon_PowerPrechange(param)`, `IARM_BusDaemon_DeepSleepWakeup(param)`, `IARM_BusDaemon_ResolutionPrechange(param)`, `IARM_BusDaemon_ResolutionPostchange(param)`; each returns a result code and requires a connected member.

Data types:

| Type | Values / fields |
| --- | --- |
| `IARM_Bus_ResrcType_t` | FOCUS, DECODER_0, DECODER_1, PLANE_0, PLANE_1, POWER, RESOLUTION (values at or above RESOURCE_MAX are invalid) |
| `IARM_Bus_PowerState_t` | OFF, STANDBY, ON, STANDBY_LIGHT_SLEEP, STANDBY_DEEP_SLEEP |
| `IARM_Bus_Daemon_SysMode_t` | NORMAL, EAS, WAREHOUSE |
| `IARM_Bus_CommonAPI_PowerPreChange_Param_t` | newState, curState |
| `IARM_Bus_CommonAPI_ResChange_Param_t` | width, height |
| `IARM_Bus_CommonAPI_SysModeChange_Param_t` | oldMode, newMode |
| `IARM_Bus_CommonAPI_ReleaseOwnership_Param_t` | resrcType |
| Daemon events | `IARM_BUS_EVENT_RESOURCEAVAILABLE` (carries a resource type), `IARM_BUS_EVENT_RESOLUTIONCHANGE` (carries width and height), `IARM_BUS_SIGNAL_MAX` |
| Handler signatures | `IARM_BusCall_t(void *arg)` returning a result code; `IARM_EventHandler_t(owner, eventId, data, len)` |

Member-implemented method names: `ReleaseOwnership`, `PowerPreChange`, `DeepSleepWakeup`, `ResolutionPreChange`, `ResolutionPostChange`, `SysModeChange`.

Usage example:

```c
IARM_Bus_Init("MyMember");
IARM_Bus_Connect();
IARM_Bus_RegisterEventHandler("Daemon", IARM_BUS_EVENT_RESOURCEAVAILABLE, OnResourceAvailable);
IARM_Bus_RegisterCall("MyMethod", MyMethodHandler);

if (IARM_Bus_Call("OtherMember", "TheirMethod", &param, sizeof(param)) != IARM_RESULT_SUCCESS) {
    /* handle error; on success, outputs are in param */
}

IARM_Bus_Disconnect();
IARM_Bus_Term();
```

Wire contract: RPC arguments and event payloads travel as byte arrays with a declared size; method calls and event signals use the `iarm.method.Type` and `iarm.signal.Type` interfaces. Further usage examples: `test/sampleApp.c`, `test/test_event_client.c`, `test/test_event_daemon.c`, `template/barMgr.c`.

## Performance

No latency or throughput targets are defined for this component. The timing and resource characteristics that the implementation fixes are:

| Characteristic | Value |
| --- | --- |
| Event publication | Returns after the signal is sent; subscribers run on their own dispatch threads |
| RPC reply wait | Default or infinite timeout, or an explicit value in milliseconds |
| Inbound dispatch loop | Wakes at least every 500 ms to check for shutdown |
| Daemon heartbeat | One log line every 300 seconds |
| Name length | 64 bytes including terminator |
| Per-process dispatch threads | One named dispatch thread per connected member |
| Daemon state | In memory only, rebuilt from member reconnects |

Performance test coverage: none. L1 tests check timeout handling (`CallWithExplicitTimeouts`) but not durations.

## Security

Trust boundary: any process able to connect to the D-Bus system bus under the configured bus policy can become a member and call daemon methods. The bus policy itself is deployment configuration outside this repository.

Threat analysis:

| Threat | Mitigation in the code | Verification |
| --- | --- | --- |
| Member name squatting or takeover | Names are requested without replacement; Init fails if a name is held | `ServiceNamesCannotBeReplaced`, `BusNameHeldByAnotherConnection` |
| Oversized or undersized daemon arguments | Exact size check before the handler runs | `DaemonRejectsOversizedKnownArgument`, `DaemonRejectsUndersizedRequestsBeforeDispatch`, `test_rpc_length_contract.sh` |
| Unterminated or empty names | Names validated within 64 bytes before use | `UnterminatedFixedWidthNamesAreRejected`, `FixedWidthNamesTerminatedAtLastByteAreAccepted`, `test_member_name_validation.sh` |
| NULL parameters | Daemon handlers reject NULL input | `test_member_name_validation.sh` |
| Malformed or mismatched replies overrunning the caller's buffer | Reply size checked before copy | `MalformedRepliesAreRejected`, `MalformedTransportRepliesDoNotMutateOutputs`, `test_reply_wiring.sh` |
| Malformed inbound messages and handler faults | Ignored or contained in the dispatch path | `IARMDbusCallHandler.*` tests |
| Format-string injection through log text | Messages are logged verbatim | `test_format_string.sh` |
| Unsafe string and memory copies | Bounded copy wrappers (safe C) in use; dummy safe-C APIs must not be forced | `test_safec_configuration.sh` |
| Invalid resource ids | Range-checked before use | `DaemonRejectsInvalidResourceInRawRequest` |

Residual risks, not specified or tested:
- Daemon handlers identify the requester by the member name carried in the request; no check of the D-Bus sender is visible in the handlers.
- No authorization model separates which members may call which daemon methods or change notifications.
- No requirements cover D-Bus policy files, which are not part of this repository.

Security-relevant requirements: "Name length limit", "Unique bus names per member", "Member name validation in daemon", "Daemon RPC argument size enforcement", "Malformed message tolerance", "RPC reply validation", "Diagnostic logging".

## Versioning & Compatibility

- Versioning scheme: releases are tagged `X.Y.Z` and recorded in CHANGELOG.md (generated by auto-changelog); the latest recorded release is 1.1.1.
- `configure.ac` declares package version 1.0, which does not match the release tags.
- Wire compatibility: client and daemon must agree on the bus name, the three derived D-Bus names, the `iarm.method.Type` and `iarm.signal.Type` interfaces, the method names, and the byte layout of each daemon parameter structure, since the daemon rejects any argument whose size differs from its structure.
- Trace context is carried as extra payload bytes only when the sender is built with trace support and a traceparent was set; otherwise payloads are unchanged.
- Result code values and resource, power, and system-mode enumerations are part of the interface and must keep their meaning across releases.
- Migration and upgrade path: none is specified. Members and daemon are expected to be deployed together.

## Conformance Testing & Validation

How to run:
- L1 tests: `cmake -S unit_tests/L1Tests -B build/l1 -DCMAKE_BUILD_TYPE=Debug`, `cmake --build build/l1 --parallel`, then `ctest --test-dir build/l1 --output-on-failure`. The dbus-backed tests start a private bus and the instrumented daemon, so no system bus is needed. A passing run reports every test as passed; any failure prints its output.
- Shell checks: run `make check` in `test/`, or run each `test/test_*.sh` with `srcdir` set; exit status 0 means pass.
- Coverage: configure with `-DENABLE_COVERAGE=ON` and collect with lcov, as the CI job does.

Automation and results:
- `.github/workflows/L1-tests.yml` builds and runs the L1 tests on push and pull request to main and develop, and uploads `L1TestResults.xml` and an lcov HTML report as artifacts.
- Last local run (2026-12-25): the five shell checks passed. The L1 suite was not run locally because cmake is not installed on this machine; its results are in the CI artifacts.

Requirement-to-test traceability:

| Requirement | Tests |
| --- | --- |
| Member lifecycle ordering | `IarmBusLifecycle.OperationsBeforeInitAreRejected`, `IARMBusLifecycle.InitializationFailureCanBeRetried`, `IarmBusClientTest.InitAndConnectTwiceAreRejected`, `IARMBusLifecycle.TerminationPassesThroughCoreFailure`, `IarmBusEventTest.TermReleasesHandlersLeftRegistered` |
| Operations require a connected member | `IarmBusLifecycle.OperationsBeforeConnectAreRejected`, `IARMBusLifecycle.DisconnectedOperationsReturnInvalidState`, `IARMCoreState.UninitializedCallsRejectRegistrationAndRpc` |
| Name length limit | `IarmBusLifecycle.InitRejectsOverlongName`, `IarmBusClientTest.RegisterCallRejectsInvalidNames`, `IarmBusClientTest.IsConnectedValidatesInputBoundaries` |
| Daemon member registration on connect | `IarmBusDaemonTest.MemberRegistrationLifecycle`, `IarmBusDaemonTest.DisconnectAfterDaemonForgotMember` |
| Registration status query | `IarmBusClientTest.IsConnectedReflectsDaemonRegistration`, `IarmBusClientTest.IsConnectedValidatesInputBoundaries` |
| Event publication | `IarmBusEventTest.BroadcastIsDeliveredToAllHandlers`, `IarmBusEventTest.HandlersOnlyReceiveMatchingEvents`, `IarmBusEventTest.InvalidArgumentsAreRejected` |
| Event subscription management | `IarmBusEventTest.RemovingOneHandlerKeepsTheOther`, `IarmBusEventTest.RemoveReportsMissingCoreListener`, `IarmBusEventTest.InvalidArgumentsAreRejected` |
| Event handler dispatch context | `IARMDbusCallHandler.WellFormedSignalReachesListener`, `IARMDbusCallHandler.WellFormedMethodCallReachesHandler` |
| RPC method registration | `IarmBusClientTest.RegisterCallRejectsInvalidNames`, `IarmBusClientTest.CallRoundTripUpdatesArgument` |
| RPC invocation | `IarmBusClientTest.CallRoundTripUpdatesArgument`, `IarmBusClientTest.ProviderErrorIsReturnedToCaller`, `IarmBusClientTest.CallWithoutArgumentReachesProvider`, `IarmBusClientTest.CallToUnknownMemberFails` |
| RPC timeout control | `IarmBusClientTest.CallWithExplicitTimeouts` |
| By-value argument transfer | `IarmBusClientTest.CallRoundTripUpdatesArgument` |
| Daemon RPC argument size enforcement | `IarmBusDaemonTest.DaemonRejectsOversizedKnownArgument`, `IarmBusDaemonTest.DaemonRejectsUndersizedRequestsBeforeDispatch`, `test_rpc_length_contract.sh` |
| Member name validation in daemon | `IarmBusDaemonTest.UnterminatedFixedWidthNamesAreRejected`, `IarmBusDaemonTest.FixedWidthNamesTerminatedAtLastByteAreAccepted`, `test_member_name_validation.sh` |
| Resource ownership grant | `IarmBusDaemonTest.OwnershipCanBeRequestedAndReleased`, `IarmBusDaemonTest.DaemonRejectsInvalidResourceInRawRequest`, `IarmBusDaemonTest.UnregisteredMemberCannotRequestOrReleaseOwnership` |
| Resource ownership transfer | `IarmBusDaemonTest.ContestedOwnershipAndForcedRelease`, `IarmBusClientTest.OwnerThatReleasesHandsResourceOver` |
| Resource release and availability event | `IarmBusDaemonTest.OwnershipCanBeRequestedAndReleased` |
| Ownership cleanup on unregister | `IarmBusDaemonTest.ContestedOwnershipAndForcedRelease` |
| Coordinated change notifications | `IarmBusDaemonTest.PreChangeNotificationsReachRegisteredMember`, `IarmBusDaemonTest.PreChangeToUnreachableMemberDoesNotFail` |
| Change handler declaration | `IarmBusDaemonTest.PreChangeNotificationsReachRegisteredMember` |
| Daemon service lifecycle | `IARMBusDaemon.StartsAndStopsWithRegisteredMethods`, `IarmBusDaemonProcess.HandlesTrailingDebugConfigAndSigint`, `IarmBusDaemonProcess.LegacyMainServesClients` |
| Well-known bus identity | `IarmBusClientTest.CallRoundTripUpdatesArgument`, `IarmBusEventTest.BroadcastIsDeliveredToAllHandlers` |
| Optional trace context propagation | `IarmBusEventTest.TraceparentTravelsWithEvent`, `IarmBusClientTest.TraceparentIsDeliveredToProviderOnce`, `IARMBusTraceparent.InvalidInputClearsPendingValue`, `IARMBusTraceparent.ValidatesEnvelopeFormat` |
| Process-local memory allocation | `IARMCoreMemory.ProcessLocalAllocationAndFree`, `IARMCoreMemory.ThreadLocalAllocationAndNullFree` |
| Unique bus names per member | `IarmBusInitFailures.BusNameHeldByAnotherConnection`, `IarmBusInitFailures.BusUnreachable`, `IarmBusClientTest.ServiceNamesCannotBeReplaced` |
| Event signal name validity | `IarmBusInitFailures.InvalidMemberNameBreaksBroadcast` |
| Daemon unavailability | `IarmBusDaemonUnavailable.ClientCallsReportDaemonFailures` |
| Malformed message tolerance | `IARMDbusCallHandler.*` (13 tests) |
| RPC reply validation | `IarmBusClientTest.MalformedRepliesAreRejected`, `IarmBusClientTest.MalformedTransportRepliesDoNotMutateOutputs`, `test_reply_wiring.sh` |
| Diagnostic logging | `IarmBusLifecycle.LogCallbackReceivesLibraryMessages`, `test_format_string.sh` |
| Dispatch thread naming | _No test._ |
| Library context access | `IarmCoreLifecycle.DirectCoreCallsValidateState` |
| PID file writing | `IarmBusLifecycle.WritePIDFileRecordsCurrentProcess` |
| Daemon heartbeat and command line | `IarmBusDaemonProcess.HandlesTrailingDebugConfigAndSigint` |

Other conformance checks: `test_safec_configuration.sh` (safe-C wrappers are not forced to dummy implementations); `test_bus_daemon.c`, `test_event_client.c`, `test_event_daemon.c`, and `sampleApp.c` are manual test programs.

## Covered Code
- core/libIBus-dbus.c:
    - Register
    - UnRegister
    - RegisterPreChange
    - IARM_Bus_Call
    - IARM_Bus_BroadcastEvent
    - IARM_Bus_SetIncomingPayloadSize
    - IARM_Bus_SetTraceparent
    - IARM_Bus_GetTraceparent
    - iarm_tp_take_outgoing
    - iarm_tp_set_incoming
    - iarm_tp_clear_incoming
    - _BusCall_FuncWrapper
    - IARM_Bus_RegisterForLog
    - log
    - IARM_Bus_Init
    - IARM_Bus_Term
    - IARM_Bus_Connect
    - IARM_Bus_Disconnect
    - _Is_Context_Handler_Matching
    - _Is_Context_Matching
    - IARM_Bus_RegisterEventHandler
    - IARM_Bus_UnRegisterEventHandler
    - IARM_Bus_RemoveEventHandler
    - IARM_Bus_IsConnected
    - _ExpectedDaemonArgumentSize
    - IARM_Bus_RegisterCall
    - IARM_Bus_Call_with_IPCTimeout
    - IARM_Bus_RegisterEvent
    - IARM_BusDaemon_RequestOwnership
    - IARM_BusDaemon_ReleaseOwnership
    - IARM_BusDaemon_PowerPrechange
    - IARM_BusDaemon_DeepSleepWakeup
    - IARM_BusDaemon_ResolutionPrechange
    - IARM_BusDaemon_ResolutionPostchange
    - IARM_Bus_WritePIDFile
    - _EventHandler_FuncWrapper
- core/libIARM-dbus.c:
    - DumpRegisteredComponents
    - DumpMemStat
    - IARM_GetContext
    - IARM_Malloc
    - IARM_Free
    - dbusCallHandler
    - IARM_RegisterCall
    - IARM_Term
    - IARM_Call
    - IARM_CallWithTimeout
    - IARM_CallReturn
    - IARM_RegisterEvent
    - IARM_NotifyEvent
    - IARM_RegisterListner
    - _Is_Context_Matching
    - IARM_UnRegisterListner
    - dispatchThread
    - dispatchThreadMethodCall
    - IARM_Init
    - IARM_IsCallRegistered
- core/libIBusDaemon-dbus.c:
    - _dumpRegisteredMembers
    - _IsRegistered
    - IsPreChangeRegistered
    - _dumpPrechangeList
    - IARM_Bus_DaemonStart
    - IARM_Bus_DaemonStop
    - _IsValidFixedName
    - _findRegisteredMember
    - _RegisterMember
    - _UnRegisterMember
    - _CheckRegistration
    - _RequestOwnership
    - _ReleaseOwnership
    - _PowerPreChange
    - _DeepSleepWakeup
    - _ResolutionPreChange
    - _ResolutionPostChange
    - _SysModeChange
    - _RegisterPreChange
- core/IARMDaemonMain-dbus.c:
    - signals_register
    - signal_handler
    - logCallback
    - main
- core/libIBus.c:
    - Register
    - UnRegister
    - _BusCall_FuncWrapper
    - IARM_Bus_RegisterForLog
    - log
    - IARM_Bus_Init
    - IARM_Bus_Term
    - IARM_Bus_Connect
    - IARM_Bus_Disconnect
    - IARM_Bus_BroadcastEvent
    - IARM_Bus_RegisterEventHandler
    - IARM_Bus_UnRegisterEventHandler
    - IARM_Bus_IsConnected
    - IARM_Bus_Call
    - IARM_Bus_RegisterCall
    - IARM_Bus_RegisterEvent
    - IARM_BusDaemon_RequestOwnership
    - IARM_BusDaemon_ReleaseOwnership
    - IARM_BusDaemon_PowerPrechange
    - IARM_BusDaemon_DeepSleepWakeup
    - IARM_BusDaemon_ResolutionPrechange
    - IARM_BusDaemon_ResolutionPostchange
    - _EventHandler_FuncWrapper
- core/libIARM.c:
    - _ListenersDone
    - DumpRegisteredComponents
    - DumpMemStat
    - _EventComponentStubCall
    - IARM_GetContext
    - IARM_Malloc
    - IARM_Free
    - IARM_RegisterCall
    - IARM_Call
    - IARM_CallReturn
    - IARM_RegisterEvent
    - IARM_NotifyEvent
    - IARM_RegisterListner
    - IARM_UnRegisterListner
    - IARM_Init
    - IARM_IsCallRegistered
    - IARM_Term
- core/libIBusDaemon.c:
    - _dumpRegisteredMembers
    - IARM_Bus_DaemonStart
    - IARM_Bus_DaemonStop
    - _RegisterMember
    - _UnRegisterMember
    - _CheckRegistration
    - _RequestOwnership
    - _ReleaseOwnership
    - _PowerPreChange
    - _ResolutionPreChange
    - _SysModeChange
- core/IARMDaemonMain.c:
    - signals_register
    - signal_handler
    - logCallback
    - main
- template/barMgr.c:
    - IARM_BarMgr_Start
    - IARM_BarMgr_Loop
    - IARM_BarMgr_Stop
    - _dummyAPI0
    - _dummyAPI1
- template/barMgrMain.c:
    - main
- core/include/libIARM.h:
    - IARM_BUS_NAME
    - IARM_MAX_NAME_LEN
    - IARM_Result_t
    - IARM_METHOD_IPC_TIMEOUT_DEFAULT
    - IARM_METHOD_IPC_TIMEOUT_INFINITE
- core/include/libIBus.h:
    - IARM_BusCall_t
    - IARM_EventHandler_t
- core/include/libIBusDaemon.h:
    - IARM_BUS_DAEMON_NAME
    - IARM_Bus_ResrcType_t
    - IARM_Bus_PowerState_t
    - IARM_Bus_Daemon_SysMode_t
- core/include/iarm_tp.h:
    - iarm_tp_valid
- conf/iarmbusd.service

---

## Open Queries
- The legacy native backend (`core/libIBus.c`, `core/libIARM.c`, `core/libIBusDaemon.c`, `core/IARMDaemonMain.c`) is listed under Covered Code as an implementation of the same API, but it is not built by `core/Makefile.am` and the requirements are verified only against the D-Bus backend. Should it be retired, or specified separately?
- `template/barMgr.c` and `template/barMgrMain.c` are a member skeleton, not production behavior. Confirm they should stay mapped to this spec.
- `IARM_Bus_GetContext` is declared in `libIBus.h` but has no definition in the D-Bus backend. Remove the declaration, or implement it?
- Performance targets (RPC round-trip latency, event delivery latency, per-member memory) are not defined by the project and are needed to complete the Performance section.
- The daemon handlers identify requesters by a name inside the request. Is sender verification expected, and which members may call which daemon methods?
- The tests do not cover dispatch thread naming (no test).
- `IARM_BUS_EVENT_RESOLUTIONCHANGE` is defined in the header and covered by the registered event range, but no code publishes it. Is it still in use?
- `libIBus.h` documents `IARM_Bus_Init` returning an invalid-parameter result when already initialized, while the code returns an invalid-state result. Which is intended?
- `dispatchThreadMethodCall` is defined but its `pthread_create` call is commented out, and the README describes two dispatch threads per process. Is the method-call dispatch thread intentionally disabled?
- `configure.ac` declares version 1.0 while releases are at 1.1.1. Which is authoritative, and what is the compatibility policy between releases?
- The timeout scenarios (reply within and beyond the timeout) were derived from the API documentation; the L1 test only checks that explicit timeouts are accepted.

## References
- README.md
- CHANGELOG.md
- core/include/libIBus.h
- core/include/libIBusDaemon.h
- core/include/libIARM.h
- conf/iarmbusd.service
- unit_tests/L1Tests
- test/
- .github/workflows/L1-tests.yml

## Change History
- [2026-12-25] - openspec-templater - Restructured to match spec template.
- [2026-12-25] - openspec-coverage - Added requirements for orphaned behavior; added architecture, interface tables, security analysis, versioning notes, test traceability; extended Covered Code to all scanned methods.
