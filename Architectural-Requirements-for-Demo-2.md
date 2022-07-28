## Architectural design strategy
Strategy: design based on quality requirements

Reason: Our strategy emphasizes the importance of the system's quality requirement. This strategy ensures that at the end of the project we will deliver a system that upholds our quality requirements thus guaranteeing that the system operates as expected. Based on the nature of our project delivering our requirements will ensure customer satisfaction and loyalty  which is how we describe a successful app. 

## Architectural styles
### Multitier
The multitier architecture will be implemented for the entire system. Multitier by nature implements low-coupling which serves our quality requirements. Low-coupling provides maintainability since each layer is encapsulated therefore any modification within one layer will not affect another. The workload of the system distributed by the different layers of the system thus ensuring better performance. Lastly, because of low-coupling if one node is down within the architecture it will not affect another hence enforcing availability.

### Component-based
The component based architecture was chosen for our presentation layer within the multi-tier architecture. With component based architecture, the system is divided into components which communicate with each other when sharing a service or any functionality. We divided our pages within our frontend into components for example, one of the components would be upload page, which encapsulates the uploading functionality of the system.
This architecture satisfies reusability because every component created in the system can be used again within another subsystem of our system if need be.
The architecture also satisfies maintainability in the sense that every component can be fixed or updated without affecting the system as a whole or any other component.

### Microservice
For the Business Logic layer we decided to implement the microservice architecture. The main driving reason behind this was because of the loose coupling of the services, maintainability, and the scalability of its structure which would work to improve our other quality requirements. The database implements a database per service pattern. Using this pattern as a result enforces the need for communication between services to maintain data consistency across them, this is overcome with the use of the saga pattern. The saga pattern employs a messaging system which would take in the current service which is to be executed and add it to the event bus, the event bus then executes on the related services and returns a response to the origin service which influences its process

## Architectural quality requirements
### Availability 
The system will be implemented with an uptime of 95%. The importance of this requirement is to ensure that the system will always be accessible for the user to use.

### Reliability
Our system is an education based system therefore our character recognition should have a high accuracy rate of 95% for each character the user uploads.
The feedback received from the AI on the character that is being practiced by the user should be accurate.

### Performance
Our system is built on  loose coupling  such that if the circumstances change the system is able to handle such and carry out what is required of us. 

### Maintainability
Our system's architecture is based on the n-tier architecture which encourages low coupling, this makes our system easy to maintain the system as a whole when there are issues. Within the presentation layer we use component-based architecture which makes it easy to update or fix a component without affecting any other component

### Scalability
Our system uses microservices for as our backend architecture thus allowing for higher scalability. Furthermore our front end also uses component base as an architecture thus further increasing our level of scalability. With how our system is structured we can easily add new features by adding a new microservice and component without disrupting the rest of the system. Thus, making it easy to increase our features in future. Our aim is for our system to be able to handle without failure 150 request at a time.

## Architectural design & pattern
![Architecture Diagram](https://user-images.githubusercontent.com/100767058/172958603-d4f09500-c3f2-4c6b-b578-1e842d95e655.jpg)

## Architectural constraints
* Each part (frontend, backend, AI and database) that makes up the system must deployed separately. 

## Technology choices
### Ionic Angular
* Overview - ionic angular is an open source framework, created with the purpose of app development across all platforms. The foundation framework is based on HTML, CSS and JS. It mainly focuses on UI and UX interactions. Its primary properties are clean, simple, and functional design.
* Pros
  * The framework has pre-made components, ready for instantaneous usage thus saving development time.
  * After implementing a component it can be reused in any other component.
  * After implementing a component only a single file needs to be modified in terms of updates or fixing bugs.
  * The framework was intentionally designed to ease integrate with other frameworks.

* Cons
  * Debugging is tiresome since error messages are not clear.
  * The framework specialises in app development thus making it limited as it can not be used for other forms of development such as gaming.
  * The more complex an application becomes the slower it will perform.
  * Its performance is slightly less compare to native apps as it is hybrid.

* How  it fits in with our current architecture     
AngualrJS uses components within itself, that are used for each page, this makes it easier to choose angularjs for frontend technology because it corresponds with the component-based architecture that we are using in the presentation layer of our system

* The reason we chose ionic angular compare to other versions (Vue and React)     
Angular uses two-way binding which ensures that data is always in sync within the system and also ensures data reliability. On the other hand React only uses one-way binding
Angular is a  fully-fledged framework therefore it will be easier to work with if our system becomes more complex

### Flask 
* Overview - Flask is an open source python lightweight  micro framework which was formed for a faster and easier use, and also has the ability to scale up to complex applications
* Pros
  * The learning curve is smaller 
  * There is lengthy  documentation to aid us as we grow the application and add functionality 
  * It is scalable and flexible 
  * It has integrated unit test support 
     
* Cons
  * Over time it does become costly with maintenance, it becomes difficult to support the technologies. 
* In conclusion we chose Flask because of the time constraint we had and the framework is easy to learn as we go. The scalability helps us as it is easy to build a web application quickly. Its simplicity of use and few dependencies enable it to run smoothly even as it scales up and up. 



### PostgreSQL
* Overview
    * PostgreSQL is an open-source relational; database management system which accompanies extensibility and SQL compliance.
* Pors:
    * Open_Source
    * Supportive Community
* Cons:
    * It is not suitable for storing image
### Firebase
Overview - Firebase is an app development platform which assists the developers in growing and building app which can also help in cross platform development. It includes an array of functionality from google cloud storage, databases and also built in functions that can be run from the service itself.

* Pros
  * Scalable cloud storage which improves scalability of our app
  * Fast development because of the pre-defined functionality
  * Stores images in a storage bucket unlike needing to store in base64 in a database
  * For the functionality we needed firebase provides free servicing
  * Extensive documentation easing development

* Cons
  * Database has limited querying functionality
  * Android centered with less support for IOS
  * Vendor lock-in which applies to most BaaS systems

The reason why we decided to use Firebase is because it works well with web apps, and for the functionality we needed it for it provides free service unlike its competitors. It's storage, which is the main functionality we are using it for, is scalable which also reflects on our app.