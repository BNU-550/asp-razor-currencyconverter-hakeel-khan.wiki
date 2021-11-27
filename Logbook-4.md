# ASP.Net Software Tools

## Question 1 (12 marks) – Explain Git
1. What is it?

Its a system which allows you to manage your code history and store it as it is known as a version control system. 

2. What is commit, push and pull

Push is where the user is thinks his files/code is ready and it pushes it to the repository so it is saved on your desktop and your repository so you can keep track of it. Pull is where you can pull any file you want and change whatever. Commit command it saves a snapshot of the the current stage of your project. 

3. What is clone

Clone us where you clone a existing repo/file and you take a copy of it and you put it in a new location but the original repo is still there but when you make changes your repo gets changed not the original one.

4. What is branching

Branching is a the set of code which is being pushed and the changes of the code has a unique name, with branching in one repository you can have one or more branches. 1

5. What is a pull request

A pull request allows you to tell others about the changes which you have pushed to a branch in a github repo. So it allows other people who you wish to see your repo and they can see the latest code which you have pushed. 

6. What is an Issue

This is a tracking tool which is with your github repository. So it allows you to focus on more on the important tasks so it keeps you more organised. 

## Question 2 (2 marks) – Explain what code “minification” is and why it is useful. 

Minification is useful to the programmer as it allows to minimize the code so it saves a lot of time and bandwidth. So for example removing unused code which makes it easier for the programmer to understand the code. 

## Question 3 (4 marks) – Explain what Bootstrap is 
Why it is useful for building web interface layouts. How many columns is the bootstrap grid system based on?

Bootstrap is free and is a front-end development framework for websites and web-apps and it allows the user to use the framework and make their website or web apps much more professional and clean. 
If I have a website which sells products for example perfumes, if my website doesn't have a good web interface layout customers would have doubts like it may be a scam or something along them lines, so a good interface attracts for customers and make more of them as buyers, so it is very important but with the web interface layout doesn't focus on the way it looks it also focuses on the performance ensuring its fast and secure. The bootstrap grid system has 12 columns they can be used by its own or grouped together. 

## Question 4 (2 mark) – User Sign Up and Login
Explain why it would not be advantageous to build your own user registration and login system from scratch within ASP.net. What system already exists for this type of functionality?

Personally it would be useful as the programmer would know the system properly and if anything does go wrong he doesn't have to rely on other parties to give documentation on the system for example the diagrams so he can get a better understanding, so it saves much more time and software is always developing the programmer can develop it to the way they want it, so it makes it much more easier to understand the system. ASP.NET Web Forms already has this functionality. 

## Question 5 (2 marks) – What does the question mark (?) in the following method declaration mean?

```java
{
    public ActionResult Details(int? id)
}
```

It is called as a ternary operator. 

## Question 6 (8 marks) – demonstrate your understanding of MVC

a) Explain the different roles of Models, Views, and Controllers in the MVC paradigm. 

Models: Model applies logic to the data. The objects of the model represents and manipulates data. It is also a shows the data being posted to the Controller these three roles are all linked together in some sort of way.

Views: Views is the way the model is being presented at. It also pulls the data from the model and displays it. 

Controllers: Controllers has the authority to control the flow of the application when it is executed. So it passes queries from the user to the model. 

b) Where should your business logic predominantly reside (Models, Views, or Controllers)?
it should reside in the model. 

c) Can you use C# code in your Views? (yes/no – and then explain)

Yes you can, you can go on the folder section and add a new item and from there you can add it. You can add  your c# code there and do all the editing. The c# is used to write for the server-side in the razor view.

d) Explain the MVVM design pattern used by Razor Pages

MVVM is a Ui pattern which is used in mobile apps and in some client-side frameworks. It is applied to applications where the model and the presentation share the same layer. 
