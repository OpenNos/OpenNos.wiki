## DAL - Data Access Layer

The Data Access Layer handles all communications to the Database, in our case the Data Source is **Entity Framework** used with **MSSQL**.

The benefit of this system is that you could switch to another Data-Source whenever you want to. This Layer should be completely replacable, then it's correctly implemented.

Another Feature would be unit testing thru the DAO-Factory, because the DAOFactory decides which implementation to use.

Thank to read the README.md for more details 