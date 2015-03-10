
```
APDU -> request response

request -> request-header [request-body]

request-header -> CLA INS P1 P2

CLA ->
  command-chaining-control secure-messaging-indication logical-channel-number

request-body ->
  command-body Le
  command-body
  Le
  empty

command-body ->
  Lc DATA[Lc]
  empty

command-data -> command-specific

response -> DATA[Nr, Nr <= Le] response-status

response-status -> SW1 SW2
```
