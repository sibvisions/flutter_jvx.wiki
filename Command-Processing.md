The path of a command.

<pre>
COMMAND Service
  |-> COMMAND Processor
        |-> &lt;processor&gt;
              .
              .
              . . . . API Service
                        |
                      repository (online or offline)
                        |-> sendRequest
                              |
                            &lt;controller&gt;
                              |-> processResponse
</pre>