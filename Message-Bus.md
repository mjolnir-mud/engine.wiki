Mjolnir utilizes a message bus to communicate between components following the [Reactive](https://en.wikipedia.org/wiki/Reactive_programming)
paradigm. The bus itself utilizes [Redis Pub/Sub](https://redis.io/topics/pubsub) to reduce the number of 
dependencies, as Redis is already a dependency of Mjolnir's `ECS` plugin.

## Events

Events may be published to the bus by components. Components may subscribe to events by using the `engine.Subscribe` or 
the `engine.PSubscribe` methods. The events themselves are structs tha implement the [`Event`]() interface, which
requires two variadic methods, `Topic()` and `Payload()`.

### Topic

The topic is a string that is used to identify the event. Topics are case-sensitive and may contain any alphanumeric
characters. When the `engine.Publish` method is called, the arguments passed to the method are passed to the `Topic()`
method of the event. This enables the construction of complex topics. Here is an example:

```go
//...
func (e *Event) Topic(args ...interface{}) string {
    return fmt.Sprintf("session.%s.created", args[0])
}
//...
```

### Payload

The `Payload()` method is used to construct the payload of the event. The arguments passed to the `engine.Publish` will
also be passed to the `Payload()` method to construct the event payload. This methodology is a bit unusual, but it 
allows for publishing and subscribing to events operate in a more consistent way, as well be demonstrated later. It is
important to note that the `Payload()` function return a pointer, or a late panic will occur when the engine attempts
to decode the payload when the event is received. Another important note is the `Payload()` function must be able to
receive an empty argument list and return a valid payload. `Paload()` is called by the subscription handler when the
event is received, and the resultant struct is passed to the JSON decoder.

```go
//...
func (e *Event) Payload(args ...interface{}) interface{} {
	if len(args) == 0 {
        return &SessionCreatedEvent{}
    }
	
	return &SessionCreatedEvent{
        Id: args[0],
    }
}
//...
```

### A Few Examples

```go
package events

type SessionRegistryStartedEvent struct{}

func (e SessionRegistryStartedEvent) Topic(_ ...interface{}) string {
	return "session_manager.started"
}

func (e SessionRegistryStartedEvent) Payload(_ ...interface{}) interface{} {
	return &SessionRegistryStartedEvent{}

}
```

```go
package events

import "fmt"

type InputEvent struct {
	Line string
}

func (e InputEvent) Topic(args ...interface{}) string {
	return fmt.Sprintf("session.%s.input", args[0].(string))
}

func (e InputEvent) Payload(args ...interface{}) interface{} {
	if len(args) > 0 {
		return &InputEvent{
			Line: args[0].(string),
		}
	}

	return &InputEvent{}
}
```

## Subscribing to Events

Subscribing to events is done by using the `engine.Subscribe` or `engine.PSubscribe` methods. The first argument to the
method is the event that implements the [`Event`]() interface, and the last argument must be the callback function that
handles the event. The rest of the arguments are passed to the `Topic()`, `Payload()` however will be called without
arguments to construct a raw event, which will then be passed to the JSON decoder.

In order to effect game stability, the subscription handler should follow best error handling practices to avoid
potential panics, crashing the game.

```go
engine.Subscribe(&InputEvent{}, session.id, func(e *SessionCreatedEvent) error {
    fmt.Printf("Session input received\n", e.Id)
	
	return nil
}
```

`PSubscribe` is similar to `Subscribe`, but instead of subscribing to a single event, it subscribes to all events that
match the pattern.

```go
engine.PSubscribe(&InputEvent{}, "*", func(e *SessionCreatedEvent) error {
    fmt.Printf("Session input received\n", e.Id)
    
    return nil
}
```

In this example, the subscription handler is called for all events that match `session.*.input`, pattern.

## Publishing Events

Publishing events is done by using the `engine.Publish` method. The first argument is the event that implements the
[`Event`]() interface, and the rest of the arguments are passed to the `Topic()`, `Payload()` methods.

```go
engine.Publish(&InputEvent{}, session.id, "Hello World")
```