The path or a command.

`
COMMAND Service
  |-> COMMAND Processor
        |-> <processor>
              .
              .
              . . . . API Service
                        |
                      repository (online or offline)
                        |-> sendRequest
                              |
                            <controller>
                              |-> processResponse
`