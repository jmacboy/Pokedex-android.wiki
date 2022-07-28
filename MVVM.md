# Model View ViewModel (MVVM)

### What is MVVM?
MVVM its the acronym Model View ViewModel, is a design pattern that aims to separate the part of the user interface (V for View) from the part of the business logic (M for Model), thus achieving that the part visual is totally independent. The other component is the ViewModel, which is the part that will interact as a bridge between the View and the Model.

### How does it works?

* The part of the model (Model) --> in which we are going to see everything that would be the data, where we are going to have all the data logic.
* The view model (View Models) --> that will be in charge of interacting with both the model and the view.
* The view (Views) --> that will be the visual part.

![mvvm1](https://user-images.githubusercontent.com/106118394/181585796-22adba18-2501-4fcf-879a-363c137d1b96.PNG)


### Package and File Organization

![mvvm](https://user-images.githubusercontent.com/106118394/181586514-c66388aa-dacd-4ce5-89ed-08bbc6bfe3e7.PNG)

### Advantages
* The business logic is decoupled from the user interface.
* It is easier to maintain and test. You can unit test both the model and the view-model, without needing to reference the view.
* Components can be reused
* System maintenance is simplified.

### Disadvantages
* The learning curve for new developers is a bit higher than the other models that are simpler.
* The distribution of components forces us to create and maintain a greater number of files.
* You must adapt to a predefined structure and that increases the complexity of the system.

### Project Demo
* You can check the project demo here [Project_Demo](https://github.com/IrvingJVR-MX/mvvmAndriod)
