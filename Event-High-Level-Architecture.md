![high-level-architecture](https://github.com/Kaveen-Madhusanka/SupplierOrderManagement/assets/56001178/8ecb33f9-2e58-4f86-8d41-7727cf9e22ba)


## Event Concept

* ⚡️ https://learn.microsoft.com/en-us/dotnet/architecture/microservices/architect-microservice-container-applications/communication-in-microservice-architecture
* ⚡️ https://learn.microsoft.com/en-us/dotnet/architecture/microservices/architect-microservice-container-applications/asynchronous-message-based-communication
* https://martinfowler.com/bliki/BoundedContext.html
* https://learn.microsoft.com/en-us/dotnet/architecture/microservices/architect-microservice-container-applications/identify-microservice-domain-model-boundaries


## Consumer Concept - Topic exchange

![image](https://github.com/Kaveen-Madhusanka/SupplierOrderManagement/assets/11901975/8d30963d-ca37-40f6-9c4d-e6a6a6c7db73)

### Exchange Types

https://binodmahto.medium.com/different-exchange-types-in-rabbitmq-cfd1c263e3c2


**Implementing Microservices Communication:** You are involved in setting up and managing communication between different microservices. This is crucial in a distributed system where services need to interact and exchange data efficiently.

**Using RabbitMQ for Event Handling:** You use RabbitMQ, a popular open-source message broker, to handle the messaging between services. RabbitMQ facilitates asynchronous communication, which is essential for decoupling microservices and ensuring they can operate independently.

**Managing Supplier and Product Services:** Specifically, you're handling events related to "Supplier Created" in the Supplier service and ensuring that these events are communicated to the Product service. This implies that when a new supplier is added in the system, the Supplier service publishes this event.

**Utilizing Topic Exchange in RabbitMQ:** You are using a Topic exchange in RabbitMQ. This choice indicates that you need a flexible routing mechanism based on certain patterns in the messages (routing keys), allowing the Product service to subscribe to specific types of messages (like those related to supplier creation).

**Ensuring Loose Coupling Between Services:** By using RabbitMQ and its Topic exchange, you are ensuring that the services are loosely coupled. This means they don't directly depend on each other's APIs but instead communicate through messages. This setup enhances the scalability and maintainability of your system.

**Handling Event-Driven Architecture:** Your work involves dealing with an event-driven architecture where services react to events (like the creation of a new supplier) and perform necessary actions, such as updating data, triggering processes, etc.

### Consumer and Procedures examples
*  ⚡️ https://medium.com/@giorgos.dyrrahitis/net-core-and-rabbitmq-5f3c76f39de6
* https://blog.devops.dev/robust-rabbitmq-implementation-for-asp-net-core-5672693544a2