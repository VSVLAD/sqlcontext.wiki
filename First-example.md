# First example

1) To run this example, Start Visual Studio and get the packages from NuGet Manager

![](Documentation_example_scr.png)


2) After install the packages, add a new console project with your prefered .NET language. Create a new class, example: _DbUsers.cs_. This class will implement a busines logic for entity _User_. Add some public properties, which store a user's data.

![](Documentation_example_scr2.png)


3) Our class is not simple for mapping, because properties has a other case sensitive than in table database. We need mark properties with attributes for correct mapping. Also we add a _primary key_ attribute to property with name _Id_. It use for Update and Delete operation. For Select or Insert operation there is no need in it.

![](Documentation_example_scr3.png)


4) Add code for primary methods: _Add User_ and _Get Users_. The SQL Context has 4 public methods for CRUD operations. We need to pass a connection string (for MSSQL provider, by default) or connection object (for Any providers) and nothing more. SQL Context working with _DbConnection_ object independently through _IDbConnection_ interface for opening and closing. 

![](Documentation_example_scr4.png)


5) It's work! On this step, you can run project in debugger and see that it is working.

![](Documentation_example_scr5.png)