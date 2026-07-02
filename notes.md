# notes - kafka

## day 1 - setup + round trip

- listeners vs advertised listeners
  - KAFKA_LISTENERS = where kafka opens its doors inside the container (0.0.0.0 = all interfaces)
  - KAFKA_ADVERTISED_LISTENERS = the address kafka tells clients to call back on
  - client connects to 9092, kafka says "cool, talk to me at ___" <- advertised fills the blank
  - if clients get "broker not available", it's probably this

- log.dirs mismatch (found in startup logs)
  - my volume mounts at /var/lib/kafka/data but kafka writes to /tmp/kafka-logs
  - so the volume exists but kafka isn't using it..
  - restart keeps data (container filesystem survives) but down + up would wipe it
  - fix next session: KAFKA_LOG_DIRS: /var/lib/kafka/data
  - btw "log" here = message data, not text logs. kafka = a log

- auto create topics
  - my --create failed (typo: boostrap lol) but producing worked anyway (?)
  - auto.create.topics.enable = true -> producer touching a topic creates it
  - convenient locally, iffy in prod (typo a topic name = data goes to a ghost topic silently)

- terminal gotchas
  - hex prompt (de8fcce80d42) = inside container. MINGW64 = my laptop
  - ran the consumer on my laptop by accident -> "no such file or directory"
  - producer prompt = ">". consumer = silent + scrolling. had two producers running at once talking into the void lol 🎤

- persistence test
  - restarted container, consumed --from-beginning, all messages replayed
  - kafka = durable log, not fire-and-forget queue