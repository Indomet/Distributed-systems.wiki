## Architectural Design

We decided to choose a microservices architectural style to emphasize scalability, and modifiability. The distributed system uses tactics to enhance performance, including parallel processing, API gateway for load distribution between clients and microservice instances, and a message broker for asynchronous inter-service communication using pub/sub with MQTT protocol.
![NwAAAABJRU5ErkJggg](uploads/b43bd73d41ecf3fe463a275d5ae086e2/NwAAAABJRU5ErkJggg.png)