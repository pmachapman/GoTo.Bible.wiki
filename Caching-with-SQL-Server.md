The GoTo.Bible application supports caching of provider API calls using Microsoft SQL Server, (MySQL)[./Caching-with-MySQL], or In-Memory Caching.

## Table Structure
```sql
CREATE TABLE [dbo].[GoToBible](
	[Id] [nvarchar](449) NOT NULL,
	[Value] [varbinary](max) NOT NULL,
	[ExpiresAtTime] [datetimeoffset](7) NOT NULL,
	[SlidingExpirationInSeconds] [bigint] NULL,
	[AbsoluteExpiration] [datetimeoffset](7) NULL,
	PRIMARY KEY CLUSTERED ([Id]) ON [PRIMARY]
) ON [PRIMARY] TEXTIMAGE_ON [PRIMARY]
GO
```
## Example Connection String
The following connection string can be using with SQL LocalDB, assuming you have already created a database called GoToBible:

`Data Source=(localdb)\MSSQLLocalDB;Initial Catalog=GoToBible;Integrated Security=True;`