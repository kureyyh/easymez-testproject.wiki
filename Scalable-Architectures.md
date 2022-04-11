4. Scalable Architectures

***
| ID  | Description | Type               | Level |
|-----|-------------|--------------------|-------|
| 1.0 | Sprint 0    | Group project      |Orienting       |
| 2.0 | Sprint 0    | Individual project |Orienting       |
| 1.1 | Sprint 1    | Group project      |       |
| 2.1 | Sprint 1    | Individual project |Beginning       |
| 1.2 | Sprint 2    | Group project      |       |
| 2.2 | Sprint 2    | Individual project |       |
| 1.3 | Sprint 3    | Group project      |       |
| 2.3 | Sprint 3    | Individual project |       |
| 1.4 | Sprint 4    | Group project      |       |
| 2.4 | Sprint 4    | Individual project |       |

## Substantiation
_**1.0 Sprint 0: Architecture & RabbitMQ**_\
During this sprint, we did create an architecture for the group project. Every service in this architecture is
divided into its service. For example, the authentication service. The comminution flow of the
architecture is RabbitMQ. We also researched RabbitMQ to understand what message brokers are and
which one to use.

_**2.0 Sprint 0: Architecture**_\
For the individual project, I have created an architecture, a service mesh. The problem is that I am not
sure if I want to use this architecture for my project. Making use of service mesh is a complicated topic. I
am still considering changing my architecture.

_**2.1 Sprint 1: Architecture**_ \
During this sprint, I completely changed my architecture. I went from a service mesh to traditional
architecture. In this architecture, I have specified all services that I need for the development, and it’s
mostly finished. It can now be used during the development.

## Reflection on progress

_**1.0 Sprint 0: Architecture & RabbitMQ**_\
As a group, we first made architecture, and we noticed that the architecture was not good enough.
Therefore, we received feedback from the stakeholder. After the feedback, we did make a second version
of the architecture. To better understand the communication flow, we researched RabbitMQ and used it
in the architecture.

_**2.0 Sprint 0: Architecture**_\
I am still considering changing my architecture to prevent the project's difficulties. This will happen soon
and make the architecture better with some explanation.

_**2.1 Sprint 1: Architecture**_ \
During this sprint, I changed the architecture due to the teachers' good and valuable feedback. The
services that belong to the architecture are finished, but the only problem that my architecture has is
scalability. For the next sprint, I will research this and how to scale up the Kubernetes cluster.
