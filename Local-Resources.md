Some providers, such as the Legacy Standard Bible, and Zefania can be hosted via a directory on the web server.

To utilise this feature, a directory must be created containing not only the files, but an `index.csv` file describing the files in the directory.

## User Secret Configuration
```
dotnet user-secrets set "Providers:LocalResource:Directory" "D:\your\directory\here"
```

## CSV File Format (index.csv)
```
Code,Name,Year,Language,Dialect,Author,Filename,CanBeExported,Commentary,Provider,Copyright
ZEF-CVB,Coverdale Bible,1535,English,,Miles Coverdale,Bible_English_CVB.zip,TRUE,FALSE,Zefania,Public Domain
```