# ASP.Net Web Applications
## Task 1 (4 marks) Scaffolding
 
Research and explain what ASP.NET Scaffolding is and why it is useful

Scaffolding is a framework that allows us to quickly carry out operations with data models. Such as with the Contoso app creating are student pages all at once. This allows us to save a lot of time as the scaffolding means we don't have to create the pages ourselves.

## Task 2 (8 marks) – Showing Related Data

[Part 2, Razor Pages Contoso](https://docs.microsoft.com/en-us/aspnet/core/data/ef-rp/crud?view=aspnetcore-5.0#overposting)     
[Part 2, MVC Contoso](https://docs.microsoft.com/en-us/aspnet/core/data/ef-mvc/crud?view=aspnetcore-5.0)

Modify the Student Details page so that it shows the student details together with
their enrolled course details on the one page/view

https://github.com/BNU-550/asp-mvc-contoso-BrandonLimKee/blob/master/Views/Students/Details.cshtml

https://github.com/BNU-550/asp-razor-contoso-BrandonLimKee/blob/master/Pages/Students/Details.cshtml.cs

![](https://github.com/BNU-550/asp-razor-currencyconverter-BrandonLimKee/blob/main/Photos/Logbook%203/MVCdetails.PNG)
![](https://github.com/BNU-550/asp-razor-currencyconverter-BrandonLimKee/blob/main/Photos/Logbook%203/RazorDetails.PNG)

## Task 3 (4 marks) Overposting

Explain what over posting is and how to protect against it.

Overposting is a type of web-site attack that involves changing values on a server that leads to negative results. One way to protect against this is using a bind attribute which means if sometimes to change values they won't be bound

Reference - https://andrewlock.net/preventing-mass-assignment-or-over-posting-in-asp-net-core/

## Task 4 (20 marks) – Sort, Filter, Paging and Group

Complete all the steps outlined on the ASP.NET Contoso tutorial third step here: (you can choose MVC or Razor Pages)

https://github.com/BNU-550/asp-razor-contoso-BrandonLimKee/blob/master/Pages/About.cshtml

https://github.com/BNU-550/asp-razor-contoso-BrandonLimKee/blob/master/Pages/Students/Index.cshtml

-	Sorting students
![](https://github.com/BNU-550/asp-razor-currencyconverter-BrandonLimKee/blob/main/Photos/Logbook%203/Sort.PNG)


-	Searching or filtering students
![](https://github.com/BNU-550/asp-razor-currencyconverter-BrandonLimKee/blob/main/Photos/Logbook%203/Search.PNG)


-	Paging the student results
![](https://github.com/BNU-550/asp-razor-currencyconverter-BrandonLimKee/blob/main/Photos/Logbook%203/Search.PNG)


-	Student statistics page
![](https://github.com/BNU-550/asp-razor-currencyconverter-BrandonLimKee/blob/main/Photos/Logbook%203/Statistics.PNG)


