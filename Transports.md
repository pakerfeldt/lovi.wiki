# Follow this guide to add a new transport mechanism.

### 1. Decide on a unique, short identifier [id] for the transport

### 2. Add a new folder under `pkg` called `transport-[id]`.
This is where your source code goes.

### 3. Add a constructor method
For lovi to create the transport you need to provide a constructor method with the signature `func(*mux.Router, map[string]string, transports.Acknowledge)transports.Transport`. This method is typically called `CreateTransport`. The router parameter is used if the transport needs to listen to inbound traffic in which case you would call `HandleFunc`. Keep in mind that this router is shared across the application and the transport should only use the router to set up routes. The map contains any configuration specified in the yaml file. [See example](https://github.com/pakerfeldt/lovi/wiki/Configuration). Lastly, the `transports.Acknowledge` is a `func(string)` to call when the transport acknowledge an event.

### 4. Implement the `transports.Transport` interface
This interface defines two methods.
```go
type Transport interface {
	Id() string
	Send(id string, message string, target string, ack bool)
}
```
`Id` should return the transport identifier [id].
`Send` is called when lovi asks the transport to send an event. `id` contains the four character identifier of the event. `message` contains the event message. `target` is a string whose format is defined by the transport and used to identify the receiver. E.g. a phone number for an SMS transport. `ack` is true if lovi expects this event to be acknowledged by the receiver.

### 5. Binding the transport
Finally, you need to glue the pieces together. In `pkg/bindings/bindings.go` you add a new line to put the transport in the `factories` map. Looking at the existing transports, this should be trivial.

### 6. Contribute your transport by creating a PR