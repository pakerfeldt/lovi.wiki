The configuration revolves around the available policies for which events can be triggered. Here's an example of such a configuration.
```yaml
policies:
  - id: alarm                      # The id of the first policy      
    ack: true                      # Does this policy require acknowledgement?
    ackTimeoutSeconds: 15          # Time until lovi will proceed to notify next receiver
    autoResolveAfterSeconds: 900   # Time until lovi will automatically resolve the event
    broadcast: false               # Should all receivers be notified simultanously?
    receivers:                     # Receivers of events for this policy
      - name: Ada's cellphone      # Human readable description of the receiver
        transport: 46elks-call     # The identifier of the transport, see available transports
        target: "+46700000001"     # The transport specific address in which to reach receiver
      - name: Bob's log
        transport: log
        target: Bob
  - id: information                # Another policy definition
    ack: false                     # Since ack is false, we can leave out ackTimeoutSeconds
    broadcast: true
    receivers:
      - name: Ada's cellphone
        transport: 46elks-sms
        target: "+46700000001"
      - name: Bob
        transport: log
        target: Bob
transports:                        # List of transports to enable
  - id: log                        # Identifier of the transport to enable
  - id: 46elks-sms
    configuration:                 # May contain transport specific configuration
      sender: "+46700000000"
      username: myUsername
      password: myPassword
  - id: 46elks-call
    configuration:
      sender: "+46700000000"
      username: myUsername
      password: myPassword
      ackSuffix: "Press 1 to acknowledge."
      baseUrlIncoming: "http://my-external-ip"
      textToSpeech: "http://text2speech-service.example.org/{base64}.mp3"
```