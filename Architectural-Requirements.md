## Architectural design strategy
Strategy: design based on quality requirements

Reason: Our strategy emphasizes the importance of the system's quality requirement. This strategy ensures that at the end of the project we will deliver a system that upholds our quality requirements thus guaranteeing that the system operates as expected. Based on the nature of our project delivering our requirements will ensure customer satisfaction and loyalty  which is how we describe a successful app. 

## Architectural styles
### Multitier
The multitier architecture will be implemented for the entire system. Multitier by nature implements low-coupling which serves our quality requirements. Low-coupling provides maintainability since each layer is encapsulated therefore any modification within one layer will not affect another. The architecture also upholds reusability since each layer is independent, a tier can be reused for the implementation of a another system or subsystem. The workload of the system distributed by the different layers of the system thus ensuring better performance. Lastly, because of low-coupling if one node is down within the architecture it will not another hence enforcing availability.

### Component-based

### Saga

## Architectural quality requirements
### Availability 
The system will be implemented with an uptime of 95%. The importance of this requirement is to ensure that the system will always be accessible for the user to use.

### Reliability
### Performance
### Maintainability 
### Reusability

## Architectural design & pattern
![Architecture Diagram](https://user-images.githubusercontent.com/100767058/172958603-d4f09500-c3f2-4c6b-b578-1e842d95e655.jpg)

## Architectural constraints
* Each part (frontend, backend, AI and database) that makes up the system must deployed separated. 

## Technology choices
### Ionic Angular
* Overview - ionic angular is an open source framework, created with the purpose of app developed across all platforms. The foundation framework is based on HTML, CSS and JS. It mainly focuses UI and UX interactions. Its primary properties are clean, simple, and functional design.
* Pros
  * The framework have pre-made component, ready of instantaneous usage thus saving development time.
  * After implementing a component it is can be reused in any other component.
  * After implementing a component only a single file needs to be modified in terms of updates of fixing bugs.
  * The framework was intentional designed to easy integrate with other frameworks.

* Cons
  * Debugging is tiresome since error messages are not clear.
  * The framework specializes in app development thus making it limited as it can not be used for other forms of development such as gaming.
  * The more complex an application becomes the slower it will perform.
  * Its performance is slightly less compare to native apps as it is hybrid.

* How  it fits in with our current architecture

* The reason we chose ionic angular compare to other versions (Vue and React)
### Flask

### PostgreSQL

### Firebase