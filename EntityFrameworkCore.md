NUGET  
Microsoft.EntityFrameworkCore  
Microsoft.EntityFrameworkCore.SqlServer  
...

[using-dbcontext-with-dependency-injection](https://docs.microsoft.com/en-us/ef/core/miscellaneous/configuring-dbcontext#using-dbcontext-with-dependency-injection)



PM> EntityFrameworkCore\Add-Migration -Name test -Project DAL -StartupProject ConsoleApp

PM> EntityFrameworkCore\Remove-Migration -Project DAL -StartupProject ConsoleApp

PM> ntityFrameworkCore\Scaffold-DbContext -Connection "connString" -Provider Microsoft.EntityFrameworkCore.SqlServer -OutputDir tempkuku -Context kuku -Project CoreDAL -StartupProject ConsoleApp


