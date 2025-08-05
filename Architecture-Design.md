## 1.1 Scope
The MVP of the project will consist of a web application that allows non-technical users to interact with a structured database (such as MySQL or Excel) through a chatbot capable of interpreting natural language questions. Its main goal is to demonstrate that it is possible to retrieve relevant information without needing to understand SQL or the internal structure of the database. To achieve this, the system will include a simple interface where users can ask questions, a backend that transforms those questions into structured queries (using basic rules or a language model like GPT), and a data connection layer that retrieves and formats the responses. The MVP will focus exclusively on data reading with simple queries (such as filters, counts, and listings), leaving out more complex features like multiple database support, record editing or writing, user authentication, advanced visualizations, or complex analytics. This initial version aims to validate the usefulness and technical feasibility of the approach, as well as gather real user feedback on the experience of querying data in a natural and intuitive way.

## 1.2 Dimensiones del sistema y Requisitos no funcionales
The system is designed for use in educational, academic, or business support environments, where users without technical knowledge need to access information stored in structured databases. In its MVP version, the system is expected to be used by a small number of concurrent users (between 5 and 20), with a moderate request volume estimated at approximately 1 to 2 queries per second during peak hours. In the future, the system could scale to support more demanding scenarios, but at this stage, simplicity and service stability are the top priorities.

In terms of performance, the system is expected to respond to each query in an average time of 1 to 3 seconds, including natural language processing, transformation into a structured query (SQL or logic over Excel), execution of that query, and presentation of the response. The backend will be designed to efficiently handle this workload and will be modular to allow for future enhancements or horizontal scaling if needed.

. From a non-functional requirements perspective, the following aspects will be taken into account:

- Usability: The interface will be simple, clear, and intuitive, allowing any user to interact with the system without prior training. Natural language usage and readable responses will be prioritized.

.x Accessibility: The system will be accessible through modern web browsers, both on desktop and mobile devices. Compatibility with assistive technologies will be considered in future versions.

- Security: Although the MVP will not handle sensitive data, basic measures will be implemented such as input validation, query sanitization, and protection against SQL injection. If the system is exposed over a network, HTTPS and basic access control will be considered.

. Maintainability and Scalability: The system’s architecture will be modular, allowing components like the NLP engine or the database to be replaced or  upgraded without affecting the rest of the system. The design will also support scaling the number of users or requests with minimal infrastructure adjustments.

- Availability and Reliability: Since this is an MVP, high-availability schemes will not be implemented, but an uptime of over 95% will be targeted during tests and demonstrations.

These dimensions and requirements define the operational scope of the system in its first version, focusing on delivering a functional, reliable, and accessible experience to validate the core concept of natural language interaction with structured data.## 1.3 Modelado del dominio
Enumerar y describir las principales entidades que componen el dominio del negocio y la solución planteada. Incluir algún diagrama que muestre cómo se relacionan estas entidades. Por ejemplo: diagrama de clases, diagrama entidad relación, diagrama de contextos acotados, etc.
## 1.4 Descripción de los componentes
Enumerar y describir los componentes y subsistemas de la arquitectura del proyecto. Especificar las tecnologías que se van a utilizar para implementar dicho componente. Un componente es una parte modular, que desempeña una función específica dentro de un sistema y puede interactuar con otros componentes a través de interfaces.
## 1.5 Diagrama de componentes del sistema
Diagrama que muestre la solución arquitectónica del sistema. Justifique el diseño propuesto, acorde al tipo de aplicación y los requisitos no funcionales prioritarios