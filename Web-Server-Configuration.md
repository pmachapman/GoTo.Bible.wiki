## Set up the secrets

Add Provider API keys:

`dotnet user-secrets set "Providers:BibleApi:ApiKey" "your-key-here"`

`dotnet user-secrets set "Providers:BibliaApi:ApiKey" "your-key-here"`

`dotnet user-secrets set "Providers:EsvBible:ApiKey" "your-key-here"`

`dotnet user-secrets set "Providers:NltBible:ApiKey" "your-key-here"`

Add the caching database connection string:

`dotnet user-secrets set "Providers:Cache:DatabaseProvider" "server-type"` This may be `mysql` or `mssql` or `memory`.

`dotnet user-secrets set "ConnectionStrings:Cache" "your-connection-string"` Not required for in-memory caching.
