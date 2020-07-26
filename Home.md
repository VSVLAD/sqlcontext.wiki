# First example (for v2.3 but work >= v3.0)

1) To run this example, Start Visual Studio and get the packages from NuGet Manager

![example_scr](https://user-images.githubusercontent.com/3996284/30698732-75702f22-9eeb-11e7-92a4-202c218fafe7.png)

2) After install the packages, add a new console project with your prefered .NET language. Create a new class, example: _DbUsers.cs_. This class will implement a busines logic for entity _User_. Add some public properties, which store a user's data.

![example_scr2](https://user-images.githubusercontent.com/3996284/30698734-759294b8-9eeb-11e7-9214-5311c0a1f50b.png)


3) Our class is not simple for mapping, because properties has a other case sensitive than in table database. We need mark properties with attributes for correct mapping. Also we add a _primary key_ attribute to property with name _Id_. It use for Update and Delete operation. For Select or Insert operation there is no need in it.

![example_scr3](https://user-images.githubusercontent.com/3996284/30698737-75ae38a8-9eeb-11e7-80e4-01822df399b2.png)


4) Add code for primary methods: _Add User_ and _Get Users_. The SQL Context has 4 public methods for CRUD operations. We need to pass a connection string (for MSSQL provider, by default) or connection object (for Any providers) and nothing more. SQL Context working with _DbConnection_ object independently through _IDbConnection_ interface for opening and closing. 

![example_scr4](https://user-images.githubusercontent.com/3996284/30698735-75a6a854-9eeb-11e7-8f12-2d9f271160e5.png)


5) It's work! On this step, you can run project in debugger and see that it is working.

![example_scr5](https://user-images.githubusercontent.com/3996284/30698736-75aa2218-9eeb-11e7-8c8b-1e14b5653a06.png)