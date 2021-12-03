# ASP.Net Software Tools

## Question 1 (12 marks) – Explain Git
1. What is it?
2. What is commit, push and pull
3. What is clone
4. What is branching
5. What is a pull request
6. What is an Issue

1. Git is a version control system that keeps track of any changes that are made to programs/files. It also allows for multiple people to work on a project, as the source code can be shared.

2. A commit is when you make a change, a push is when you update your code with the commit and a pull lets you get content from a remote repo.

3. A clone is when you take a remote repo and clone its contents onto your own Computer.

4. Branching allows you to work on your code without affecting code that is already in the repo. So you could use it to experiment if you are worried you might cause problems with the actual code. It sections of your work from the main branch.

5. A pull request is when you request people to pull from your own repo

6. An Issue allows for you to track things such as, tasks and bugs. It can be used to show people bugs in their code and the task you intend to work on.

## Question 2 (2 marks) – Explain what code “minification” is and why it is useful. 

Code modification is when all the characters that aren't needed in the source code are removed without breaking how the code works.

## Question 3 (4 marks) – Explain what Bootstrap is 
Why it is useful for building web interface layouts. How many columns is the bootstrap grid system based on?

Bootstrap is a CSS front end framework. It is very useful for building interface layouts as it contains many templates that user can take and work from without having to make something themselves from scratch. Bootstrap uses a twelve collum system.

## Question 4 (2 mark) – User Sign Up and Login
Explain why it would not be advantageous to build your own user registration and login system from scratch within ASP.net. What system already exists for this type of functionality?

ASP.net already creates a login system for you, so it would be a waste of time to create your own. This is done by the ASP.net core identity.

## Question 5 (2 marks) – What does the question mark (?) in the following method declaration mean?

```java
{
    public ActionResult Details(int? id)
}
```

This means id is nullable so it can be set as null.

## Question 6 (8 marks) – demonstrate your understanding of MVC

a) Explain the different roles of Models, Views, and Controllers in the MVC paradigm. 
b) Where should your business logic predominantly reside (Models, Views, or Controllers)?
c) Can you use C# code in your Views? (yes/no – and then explain)
d) Explain the MVVM design pattern used by Razor Pages

a) The model is used for all the logic, the view is used for the UI and the controller communicates between the both of them to work together to create the website.

b) The business logic should be kept in a model as it will be drawn from the model to help create the database.

c) c# can be used in the views to write scripts if you are using HTML to create the UI

d) The MVVM separates the logic from the UI, the UI is in the view and the logic is in the model. The view model is there to operate the model and events in the view.

Reference: https://www.guru99.com/mvc-vs-mvvm.html