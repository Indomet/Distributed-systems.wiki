## Architectural Design

We decided to choose a microservices architectural style to emphasize scalability, and modifiability. The distributed system uses tactics to enhance performance, including parallel processing, API gateway for load distribution between clients and microservice instances, and a message broker for asynchronous inter-service communication using pub/sub with MQTT protocol.
### System architecture UML
![Ms3](uploads/5d2748e611631561d8d2036297bbaf6c/Ms3.png)![Screenshot_2024-01-08_185348](uploads/d9da64a79807c310b3ae75f71022e9db/Screenshot_2024-01-08_185348.png)