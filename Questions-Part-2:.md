There were another set of questions to answer when I added a controller and modified some code, the questions will be answered below.

Q1: Explain the Default route in an MVC application (controller, action, id). Give an example controller name, action name, and a parameter.

A: The Default route in an MVC application is where the application goes if you run it without any url segments.

Q2: What are the default Controller and Action?

A: The default controller is the "Home" controller, and the default action is the "Index" action.

Q3: What are two different ways to reach action methods with two or more parameters? Describe how you would use each. 

A: The first way to reach an action method with two or more parameters is by using a query string like so "ExampleController/ExampleAction/?nameVariable=Travis&numberVariable=4". This method is useful in situations where variables are hidden and the route is not, or if you want to see which value is assigned where.
The second way to reach an action method with two or more parameters is by using route data like so "ExampleController/ExampleAction/Travis/4". This method is useful when you don't want to clutter the url, and you want to keep the variable names hidden.