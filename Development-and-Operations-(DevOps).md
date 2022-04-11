5. Development and Operations (DevOps)

***
| ID  | Description | Type               | Level |
|-----|-------------|--------------------|-------|
| 1.0 | Sprint 0    | Group project      |       |
| 2.0 | Sprint 0 Kubernetes and message-broker| Individual project |Orienting|
| 1.1 | Sprint 1    | Group project      |       |
| 2.1 | Sprint 1 Kubernetes, message-broker and CI/CD|Individual project |Beginning|
| 1.2 | Sprint 2 Message Broker (Rabbitmq)     |Group project|Beginning|
| 2.2 | Sprint 2    | Individual project |       |
| 1.3 | Sprint 3    | Group project      |       |
| 2.3 | Sprint 3    | Individual project |       |
| 1.4 | Sprint 4    | Group project      |       |
| 2.4 | Sprint 4    | Individual project |       |


## Substantiation
_**2.0 Sprint 0: Kubernetes and message-broker**_\
While working on my project, I created a Kubernetes cluster with four a five services. Those services
communicate with each other with NATS-streaming, a message broker. By using this message broker I
have learned various new things. For example, how to set it up and the downside of using a plain
message broker without adding functionalities. I have learned to add a version attribute to a model
because it will be quite easy to mess it up when a message is sent to the other service. After all, the
order of those messages will be mixed up. If the latest message will be processed before the first one, it
will be a big issue. Therefore using a version attribute is a fix for this issue.
I also worked for the first time with Typescript in NodeJS. I have applied the OOP pattern, which is a huge
step up.

_**1.2 Sprint 2: Message Broker (Rabbitmq)**_\
Joep and I worked on the message broker. The message broker is not included in the project, but we
have created it as a side project. The message broker can send and retrieve messages between different
services.

_**2.1 Sprint 1: Kubernetes, message-broker and CI/CD**_ \
I extended the demo application from 4 services to 10 services. These services work together with a
message broker and these services listen and publish the corresponding messages.

The next part was to create the services defined in the architecture. The benefit of the demo application
is that the message broker is already created and the message broker can be reused. The only thing left
is to develop the services, for example, the Facebook service. The development of those services will be
present in the following sprint. But to do so, first, I have created a developer's Facebook account for
creating a webhook and a refresh token, which I need to send messages to clients.

## Reflection on progress

_**2.0 Sprint 0: Kubernetes and message-broker**_\
During this sprint, I have mainly focused on the development part. I have learned multiple new things
about Kubernetes and the data flow between the services. There are parts that I want to change in the
application, for example, applying my business requirements rather than dummy services. For the rest, I
am happy with the results.

_**1.2 Sprint 2: Message Broker (Rabbitmq)**_\
In the beginning, we experienced some difficulties while creating the message broker. We have asked
Dylan for little help. We discussed which services are talking with each other and the flow of the
messages. We have developed the message broker between 2 dummy services. The next part is to
implement this in the actual service. We still need to do one thing, transform the messages from plain
text to JSON format.

_**2.1 Sprint 1: Kubernetes and message-broker**_ \
During this sprint, I have learned a lot about the message broker, how to use it, and its benefit. I have
made the message broker in interfaces for the reusability. I have created a developer's account to
manage messaging between the employee and clients.


