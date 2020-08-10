Android Kotlin course

Clean Architecture
- Main objective 
	- Maintainable code
	- Scalability
- One concern per component
- Structured in layers of dependency 
- Implementation layers depends on abstract layers
- It is not specific to mobile development 
- Main layers
	- Entities
	- Use cases
	- Controllers, Presentors, Gateways
	- Devices, web, UI
- It is a strict architecture
- Encapsulated business logic
- Enforcement of dependencies through encapsulation
- Allows parallel development
- Highly scalable
- Easy to understand and maintain

Entity layer
- Domain Objects
- Foundational business logic
- POJOs

Use cases 
- Actions that can be taken on entities
- Depend on entities
- Business logic, plain code
- No other dependencies
- A use case doesnt know how the result is going to be used

Controllers, Presenters and adapters
- Interfaces
- Retrieve data from various sources
- Present data in specific format (XML, JSON)
- Depend on lower level layers

Infrastructure
- How data is interpreted and presented
- Most volatile layer, likely to change
- UI Framework, devices etc
- Interact with interfaces to retrieve data

Solid Principles
- Single responsibility
	- Class should have only one job
	- One reason to change
- Open-closed
	- Open for extension, closed for modification
	- Abstract away stable functionality
	- Put volatile functionality in extention classes
- Liskov substitution
	- Low level classes can be substituted without affecting higher levels
	- Achieved using abstract classes and interfaces 
- Interface segregation
	- Use interface to advertise functinality
	- Many specific interfaces are better than one generic interface
	- An interface exposes functions which the dependent classes needs and not more
- Dependency inversion
	- Concrete class depends on abstract class  
	- Volatile functionality depends on stable functionality
	- Framework specific functionality depends on business logic

Project structure
- Layers
- Data - contains data that we are working with
- Use cases - Repository - use cases to have the operations on data. Repository will contain the data. 
- Framework - MVVM - It also contains Retrofit, Room database, Network communication etc. - This will provide us with the raw informarmation which we can store later in our data using use cases.
  - Clean architecture works well with MVVM. MVVM is distributed in model, viewmodel and view.
- Presentation - view (activity, fragments, adapters)

Android Project structure
- 2 Modules
	- App 
	- Core

	- App
		- Depends on core.
		- Framework and Presentation	
		- Framework 
			- Framework will have following
				- ViewModel
				- Dependency injection 
				- Room database
		- Presentation 
			- Activity
			- Fragment
			- Adapter

	- Core
		- Core has nothing related to Android
		- It will have data and repository
		- It will have usecases
	

- MVVM
- Model - View - ViewModel
- Model - Data
- View - Activity fragment adapter
- ViewModel - allows to make connection between view and model
- View calls actions on view model
- View model reads and writes data on model
- View model calls async callbacks to view
- Livedata provides async communication with the view

Core classes developed
- Data
	- Note

- Repository
	- NoteDataSource
	- NoteRepository

- Usecase
	- AddNote
	- RemoveNote
	- GetNote
	- GetAllNotes

Navigation
- Handles user journey
- Removes complexity for moving from one screen to another
- Handles some complex cases like
	- Bottom Tabbed navigation
	- App drawers
- Generated classes

Navigation benefits
- Handles fragment transections
- Handles back and up actions
- Manages the backstack
- Argument passing
- Transition animation
- Deep linking

Navigation components
- Navigation Graph 
	- It will allow us to make connections between all the screens we have 
- Nav host fragment
	- This will basically layout the component which will host the fragment
- Nav controller 
	- Class that will allow to perform the transition
	- This will be generated automatically