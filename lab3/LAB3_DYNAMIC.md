
# LAB 3 – Runtime and Dynamic Behavior

## C&C View

```plantuml
@startuml
left to right direction
component "Webclient (Browser)" as Web
component "API Gateway (Reverse Proxy)" as Gateway
queue "MessageQueue (RabbitMQ)" as MQ
component "TranscriptionWorker (Python)" as Worker
database "Database (PostgreSQL)" as DB
Web --> Gateway : HTTPS / HTTP-REST
Gateway --> MQ : AMQP publish
MQ --> Worker : AMQP consume
Worker --> DB : SQL / PostgreSQL protocol
@enduml
```

## Sequence Diagram

```plantuml
@startuml
autonumber
actor Doctor as Doc
boundary "API Gateway" as Gateway
queue "Audio Queue" as MQ
control "STT Worker" as Worker
database "Database" as DB
Doc -> Gateway : POST /audio/upload (file.wav)
activate Gateway
Gateway -> MQ : Publish audio_uploaded
activate MQ
MQ --> Gateway : Acknowledge
deactivate MQ
Gateway --> Doc : 202 Accepted (Processing)
deactivate Gateway
MQ -> Worker : Dequeue audio task
activate Worker
Worker -> Worker : Whisper STT inference
Worker -> DB : Save transcription
activate DB
DB --> Worker : Success
deactivate DB
deactivate Worker
@enduml
```

## Performance Analysis

Synchronous REST can hold the request thread during STT inference.

With an asynchronous queue, Gateway publishes the task, waits for broker acknowledgement and returns HTTP 202; the worker processes STT independently.

This reduces upload response time and blocked request threads, but does not automatically reduce total transcription time.

Monitor upload response time, queue latency, end-to-end time, queue depth and worker throughput.
