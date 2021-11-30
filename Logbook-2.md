# ASP.Net Web Applications

## Task 1 Razor Pages Movies (8 Marks)

Complete Step 1-3 of the ASP.NET Core Razor Pages Movies tutorial here:

[ASP.NET Core 5.0 Razor Pages Movies Tutorial](https://docs.microsoft.com/en-gb/aspnet/core/tutorials/razor-pages/?view=aspnetcore-5.0)     
[GitHub Classroom Repository Link](https://classroom.github.com/a/Q4VLQ4bn)

Provide suitable evidence in the form of screenshots that you have:

1. Successfully created a Razor Pages App
2. Added a model
3. Scaffolded the model 
4. Added your 3 favourite movies

![Razor Pages](https://github.com/BNU-550/asp-razor-movies-hakeel-khan/blob/master/Images/Movies%20images.jpg)

![Model](https://github.com/BNU-550/asp-razor-movies-hakeel-khan/blob/master/Images/Model-Scaffolded.jpg)

![Scaffolding](https://github.com/BNU-550/asp-razor-movies-hakeel-khan/blob/master/Images/Scaffolded%20Folders%202.jpg)

https://github.com/BNU-550/asp-razor-movies-hakeel-khan


## Task 2 MVC Movies (8 Marks)

Complete Step 1-2 of the ASP.NET Core MVC Movies tutorial here:

[ASP.NET Core 5.0 MVC Movies Tutorial](https://docs.microsoft.com/en-gb/aspnet/core/tutorials/first-mvc-app/start-mvc?view=aspnetcore-5.0&tabs=visual-studio)     
[GitHub Classroom Repository Link](https://classroom.github.com/a/XsXjq5mZ)

Provide suitable evidence in the form of screenshots that you have:
1. Created an MVC App
2. Added and model
3. Scaffolded a model
4. Added your three favourite movies

![MVC Pages](https://github.com/BNU-550/asp-mvc-movies-hakeel-khan/blob/master/Images/Created%20an%20MVC%20app.jpg)

![Model](https://github.com/BNU-550/asp-mvc-movies-hakeel-khan/blob/master/Images/Models.jpg)

![Scaffolding](https://github.com/BNU-550/asp-mvc-movies-hakeel-khan/blob/master/Images/Scaffolding.jpg)

![MVC 3 Pages](https://github.com/BNU-550/asp-mvc-movies-hakeel-khan/blob/master/Images/3%20movies%20including%20name.jpg)

https://github.com/BNU-550/asp-mvc-movies-hakeel-khan

## Task 3 Razor Pages Contoso (10 marks)

Complete Step 1 of the ASP.NET Core Razor Pages tutorial here:

ASP.NET Core 5.0 Razor Pages Contoso Tutorial 

Provide suitable evidence in the form of screenshots that you have:
5. Successfully setup the ASP.NET core web app
6. Configured a model
7. Scaffolded the model 
8. Initialised a database and seeded the database

![Razor Pages](https://github.com/BNU-550/asp-razor-contoso-hakeel-khan/blob/master/Images/MainPage.jpg)

![Razor Pages](https://github.com/BNU-550/asp-razor-contoso-hakeel-khan/blob/master/Images/Index%20page.jpg)

![Model](https://github.com/BNU-550/asp-razor-contoso-hakeel-khan/blob/master/Images/Model.jpg)

![Scaffolding](https://github.com/BNU-550/asp-razor-contoso-hakeel-khan/blob/master/Images/Scaffolding.jpg)

![Razor 3 Pages](https://github.com/BNU-550/asp-razor-contoso-hakeel-khan/blob/master/Images/Names%20.jpg)

![Razor Migrations](https://github.com/BNU-550/asp-razor-contoso-hakeel-khan/blob/master/Images/Migrations%20DB.jpg)

https://github.com/BNU-550/asp-razor-contoso-hakeel-khan

## Task 4 MVC Contoso (10 marks)

Complete Step 1 of the ASP.NET Core MVC Contoso tutorial here:

ASP.NET Core 5.0 MVC Contoso Tutorial 

Provide suitable evidence in the form of screenshots that you have:
5. Successfully setup the ASP.NET core web app
6. Configured a model
7. Scaffolded the model 
8. Initialised a database and seeded the database 

Use test data where the first five student names are people you know.

![MVC Pages](https://github.com/BNU-550/asp-mvc-contoso-hakeel-khan/blob/master/Images/Main%20Page.jpg)

![MVC Pages](https://github.com/BNU-550/asp-mvc-contoso-hakeel-khan/blob/master/Images/Index%20Page.jpg)

![Model](https://github.com/BNU-550/asp-mvc-contoso-hakeel-khan/blob/master/Images/Model.jpg)

![Scaffolding](https://github.com/BNU-550/asp-mvc-contoso-hakeel-khan/blob/master/Images/Scaffolding.jpg)

![MVC 3 Pages](https://github.com/BNU-550/asp-mvc-contoso-hakeel-khan/blob/master/Images/Adding%20names.jpg)

![MVC Migrations](https://github.com/BNU-550/asp-mvc-contoso-hakeel-khan/blob/master/Images/Db%20initialiser%20.jpg)

https://github.com/BNU-550/asp-mvc-contoso-hakeel-khan


## Question 5 (1 mark)

Explain one benefit of using the Entity Framework (EF) approach instead of direct database querying?

The benefits of the EF is much easier to use as the code is auto generated so it saves a lot of time for the programmer to add code, compared to direct database querying the modelling for that is limited and it only has a single data source.

## Question 6 (6 marks)

Research the following concepts and explain in your own words what they are and how they differ from each other 
- Database First
With a database the EF makes the data model which has properties and classes and with this it links to the database objects for example, the columns and tables. With this the information is stored in a .edmx file which is a XML file. So its different from model first and model first as it gives a alternative approach towards the Entity Data Model. It is suitable for large applications. 

- Model First
With the model first its almost as a reverse for database first as if you don't have a database you can make a  model in a .edmx file with EF, once the model is finished the EF can create a data definition language statements to create a database. So it allows you to create entities etc, and create a database from your model. 

- Code First
With the code first it can work either way so you can have a database or not, same goes with the Entity Framework you don't have to use the .edmx file or the designer. Without the database you can still code your classes and properties which links to the table and columns but if you do have a database the EF does the job for you. With the code first it is suitable for small programs. 

(Reference: https://msdn.microsoft.com/en-us/library/ms178359.aspx#dbfmfcf)

## Question 7 (2 mark): 

Which of the approaches in question 3 are we using in the ASP.NET Razor Pages tutorial (from Task 1)?

Adding a model also scaffolding a folder. 