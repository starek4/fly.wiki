## Requirments
* linux machine with installed ASP .NET Core
* MySQL server and empty MySQL database
* enviroment for building ASP .NET Core, .NET Framework, .NET Core and Xamarin apps (iOS, Android)

## Instructions
### Get the source code
Download actual source code from the master branch or fork this repo and get it locally on your build device.
### Code changes
1. Change property **ConnectionString** in class **fly/web/DatabaseController/DbConnectionString.cs** to target your MySQL server.
2. Change property **Path** in class **fly/client/FlyClientApi/BaseUrl.cs** to string: **[ip_or_hostname_of_your_linux_machine]/api/**.
3. Change property **TimeBetweenQuery** in class **fly/client/FlyClientApi/QueryTimer.cs** to reduce load for your server. This property means how often are clients sending their queries. Recommend value is 5 < value < 60.
4. 

### Build and deploy
1. Build release version of **FlyWeb** project and deploy it to your Linux machine. Use your favourite web server app and redirect it to fly app (for webserver Caddy you can use following tutorial: https://jerrybian.github.io/2017/04/aspnet-core-caddy-mysql-ubuntu.html).
2. Build release version of fly actionable clients for platforms which you want to support.
    * If you want to create an installer for Windows client, just press Publish in Visual Studio and publish it locally.
    * If you want to create an installer for Linux/Mac client, just use **make** in FlyUnix folder.

### When and how I need to create database schema?
Entity framework should do this work for you if you set connection string to empty database.