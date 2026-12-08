---
"@effect-messaging/amqp": patch
---

Lift Node's listener limit on the connections and channels the library manages. Every consumer registers a `close` listener on its channel, so a channel consumed by 6 queues or more went past Node's default of 10 listeners and printed `MaxListenersExceededWarning: Possible EventEmitter memory leak detected` at startup and after every reconnect. The listener count is bounded by the number of consumers and nothing leaked.
