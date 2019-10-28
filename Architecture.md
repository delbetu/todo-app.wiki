# Backend Architecture

Inspired by this Robert.C Martin talk:
### Architecture the Lost Years
[![Architecture the Lost Years by Robert Martin](https://img.youtube.com/vi/WpkDN78P884/0.jpg)](https://www.youtube.com/watch?v=WpkDN78P884 "Architecture the Lost Years")

Principles:
* Architecture is not a bunch of tools
* Architecture is about INTENT
* The web is a delivery mechanism (I/O device)
* Business-rules based architecture
> * Our architecture main concern is to keep business rules isolated from the rest
> * It clarifies functionality by making the business rule the center of our architecture
<!--
* The web is a plugin to the business rules.
* Plugins are vulnerable to the thing they plug. But the thing the plug is immune to the plugins.
* Business rules shouldn't change for changes in the UI. We would like the UI to be a plugin to the business rules.
* UI changes more that Business Rules.
* If something changes a lot it should be a plugin. If something never changes should be pluggable.
-->
* Use Case Driven Approach
<!--
 Use Case: Describes input-data, primary course(set of steps), Exception Course, no talk about. -> Put that contract into an Interactor object.
 Interactor implements -> Application-specific business rules -> business rules that only have a place in a particular application. Eg. The process of pricing an order (sum element's prices) you may see that in an order entering system and you may also see it in an order processing system. -> so that is not a specific application business rule. In the other end -> the process for creating an order that is specific to the order-entry system.
* Interactors are only application-specific.
* Business rules that are not application-specific belongs to Entities.
* Application independent business rules.
* Boundary object -> Interfaces or Abstract classes
* Input Boundary
* Output Boundary
-->

## Data Flow

1. User submits a form
2. Delivery mechanism takes data and creates a structure called RequestModel
3. Interactor receives this request order model
4. use data to pass to the entities ( orchestrates entities)
5. gathers all the results data and creates a result model
6. it passes the result-model to the output boundary which is implemented by Delivery Mechanism and somehow is delivered to the user.

<!--
Advantages
* Interactors are easy to test. No need to have database running nor the webserver.
* Just talk right to the business rules.

* What we call MVC now has problems:
** There are no solid boundaries
** You end up with business rules in the view.
** You lose control if you cannot keep discipline.
-->

### Architecture for UI (Model View Presenter)

7. Once interactor returns a response model a presenter receives it.
> * Presenter's job is to take a response model and translate it into a view model.
> * The view model should be so stupid that we don't have to test it.
> * Presenters are testable.

### Architecture for database

* Databases are I/O devices with interesting features
* The database is a detail
* Make DB a plugin to the business rules.
* Interactors will talk to EntityGateway Interface 
* EntityGateway implements every possible access to the database
* And returns (or call??) entities.
* In the Interactor test you can stub your database.







 