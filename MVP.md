# Model View Presenter (MVP)

### What is MVP?
* Is one of the most popular architecture patterns and is valid in organizing the Project.
* MVP comes as an alternative to the traditional MVC architecture.
* The reason why MVP is widely accepted is that provides modularity, testability, and a more clean and maintainable codebase.
* It is composed by three components: Model, View, Presenter.

### How does it works?
* Model: It is responsible for handling the domain logic and communication with the database and network layers.
* View: It provides the visualization of the data and keep a track of the user’s action in order to notify the presenter.
* Presenter: Fetch the data from the model and applies the UI Logic to decide what to display. It manages the state of the view and takes actions according to the user’s input notification from the view.
* Communication between View-Presenter and Presenter-Model happens via an interface(also called Contract).

![image](https://user-images.githubusercontent.com/107278558/179859040-183998bb-b9f6-40c7-ba55-98f728543f1a.png)

### Package and File Organization

![image](https://user-images.githubusercontent.com/107278558/179859304-cfdf154a-345d-4352-a1b1-85ff4e2a8289.png) 
![image](https://user-images.githubusercontent.com/107278558/179859331-0f02b03d-326a-4cf0-84a3-904a28bae0a3.png)

### Advantages
* Easy code maintenance and testing as the application’s model, view, and presenter layer are separated.
* Easier to detect errors.
* Reusable views and presenters.

### Disadvantages
* A presenter that has dependencies with N services Will complicates the testing.
* If the developer does not follow the single responsibility principle to break the code then the presenter layer tends to expand to a huge class.

### Project Demon
* You can check the project demo here [Project_Demo](https://github.com/Rodrigo-Schar/mvp_architecture_kotlin)



