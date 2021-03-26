## Set up the secrets

Add Provider API keys:

`dotnet user-secrets set "Providers:BibleApiKey" "your-key-here"`

`dotnet user-secrets set "Providers:BibliaApiKey" "your-key-here"`

`dotnet user-secrets set "Providers:DigitalBiblePlatformApiKey" "your-key-here"`

`dotnet user-secrets set "Providers:EsvApiKey" "your-key-here"`

`dotnet user-secrets set "Providers:NltApiKey" "your-key-here"`

Add the caching database connection string:

`dotnet user-secrets set "ConnectionStrings:SqlCaching" "your-connection-string"`
