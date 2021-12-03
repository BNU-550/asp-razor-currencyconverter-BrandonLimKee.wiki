# ASP.NET Web Applications
Logbook 1 (Unit 2)


## Task 1 (4 marks)

Create a simple Razor Pages script which lets a user enter their name and email address into input fields, press a button, and then a message which displays their name should appear. See Unit 2 slides for the relevant walkthrough. 

Make sure that your form can only accept a valid email address, and displays a suitable error message if no name
is entered. 

https://github.com/BNU-550/asp-razor-currencyconverter-BrandonLimKee/blob/master/Pages/Index.cshtml.cs  

![](https://github.com/BNU-550/asp-razor-currencyconverter-BrandonLimKee/blob/main/Photos/NameRegisterd1.PNG)

![](https://github.com/BNU-550/asp-razor-currencyconverter-BrandonLimKee/blob/main/Photos/NameRequired1.PNG)

![](https://github.com/BNU-550/asp-razor-currencyconverter-BrandonLimKee/blob/main/Photos/Need%40.PNG)
@ is missing


## Task 2 (4 marks)

Implement a simple currency convertor script using Razor Pages.  You may hard-code the exchange rate into the script. 

https://github.com/BNU-550/asp-razor-currencyconverter-BrandonLimKee/blob/master/Pages/CurrencyConverter.cshtml.cs

![INSERT SCREENSHOTS HERE WHICH INCLUDE YOUR NAME](https://github.com/BNU-550/asp-razor-currencyconverter-BrandonLimKee/blob/main/Photos/CurrecnyConverter1.PNG)

## Question 3 (2 markS)

Explain the difference between client-side code and server-side code.

In terms of the razor pages, we are working on the server-side code would be referring to the code that carries out the task and logic so, the C# part of our website. Whereas the client-side code is the visual aspect of the website such as the layout. An example to help would be with a calculator website the math's behind the calculator would be done by the server-side code and the buttons and boxes the user puts numbers into would be the client-side. 

## Question 4 (2 marks)
What is the purpose of a database in a web application?

The purpose of a database in a web application is to hold data that the websites can receive and use. They also allow the website to send data to the database. An example is that user login passwords are in a database and when you enter a password to login the website checks the database to see if the password you just typed matches what is stored in the database. 

## Question 5 (4 marks)
Discuss the differences and similarities between ASP.NET Web Forms and ASP.NET Core Razor pages and explain why Razor Pages is more appropriate for modern web application development compared to Web Forms (Include at least 2 references and write at least 200 words)

ASP.Net Web Forms is a framework that has become less and less used due to it not being as agile and lightweight. The framework was created to simulate a drag and drop experience. In addition, the framework has not been updated in a while. Furthermore, it's quite limited in terms of usability due to it only working on Windows.

Razor pages were launched in 2016 and were a lighter-weight framework that was not confined to being used only on Windows. Meaning it had more availably as it could be used on other platforms. Unlike the Web Forms it is much easier to adapt to extensibility. where web forms weren't able to easily swap the HTML generation system with anything else. The Razor templating syntax is very easy to use as you don't have to have much knowledge of MVC.

I would say Razor pages are much better to be used in the modern-day as Webforms is now more a legacy and the benefits of razor pages over the web forms are: it's available on more operating systems. It's easier to understand than webforms and it is not as retricitvie, its much more flexible. In my opinion its quite clear that razor pages are a better choice.

References:
https://www.telerik.com/blogs/razor-pages-the-natural-successor-to-web-forms

https://blog.inedo.com/dotnet/net5-web-forms


