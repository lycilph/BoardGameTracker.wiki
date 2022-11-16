# Welcome to the BoardGameTrackerApp wiki!

[Development](https://github.com/lycilph/BoardGameTracker/wiki/Development)

## General Architecture stuff
* https://github.com/jasontaylordev/CleanArchitecture and **https://github.com/jasontaylordev/RapidBlazor**
* https://github.com/ardalis/CleanArchitecture
* https://github.com/neozhu/CleanArchitectureWithBlazorServer
* https://github.com/ShawnShiSS/clean-architecture-azure-cosmos-db

## Document DB modelling stuff
* https://learn.microsoft.com/en-us/azure/cosmos-db/nosql/how-to-model-partition-example
* https://microsoftlearning.github.io/dp-420-cosmos-db-dev/instructions/17-denormalize.html#complete-the-code-to-implement-transactional-batch
* https://medium.com/@thomasweiss_io/denormalizing-your-data-with-azure-functions-and-cosmos-dbs-change-feed-c4a8687cda88

## General razor info
* https://www.learnrazorpages.com/

## General blazor info
* https://blazor-university.com/overview/

## UI stuff
* https://www.w3schools.com/ (General CSS info)
* https://getbootstrap.com/docs/5.0/getting-started/introduction/ (General bootstrap info)
* https://mudblazor.com/ (MudBlazor info)
* https://favicon.io/ (Icon generator)
* https://freefrontend.com/css-animated-backgrounds/ (html splash screen animations)
* https://howtostartanllc.com/logo-maker
* https://www.freelogo.me/
* https://boxy-svg.com/ (SVG editor)
* https://www.iconpacks.net/

## ASP.net Info:
* http://www.binaryintellect.net/articles/55355722-96b6-4bbc-a110-999e5e61235e.aspx (Use MVC, Razor Pages, Blazor, API Controllers, And Minimal APIs In A Single ASP.NET Core Application)
* https://learn.microsoft.com/en-us/dotnet/api/system.data.entity.dbset-1?view=entity-framework-6.2.0 (Hot to use DbSet)
* ### Identity
    * **https://code-maze.com/blazor-webassembly-series/**
    * https://github.com/mguinness/IdentityManagerUI
    * https://codewithmukesh.com/blog/user-management-in-aspnet-core-mvc/
* ### IOptions pattern
    * https://thecodeblogger.com/2021/04/21/options-pattern-in-net-ioptions-ioptionssnapshot-ioptionsmonitor/
    * https://weblog.west-wind.com/posts/2016/may/23/strongly-typed-configuration-settings-in-aspnet-core
* ### Automapper
    * https://docs.automapper.org/en/stable/Getting-started.html
    * https://stackoverflow.com/questions/71216149/how-to-setup-automapper-in-asp-net-core-6
    * https://docs.automapper.org/en/stable/Configuration.html#profile-instances (configuring profile scanning)

## Tools:
* Email (for accounts etc. see secrets.json):
    * https://ethereal.email/ (Ethereal is a fake SMTP service, mostly aimed at [Nodemailer](https://nodemailer.com/) and [EmailEngine](https://emailengine.app/?utm_source=ethereal&utm_campaign=ethereal&utm_medium=text) users (but not limited to). It's a completely free anti-transactional email service where messages never get delivered)
    * Papercut SMTP - desktop SMTP server + mail client (https://github.com/ChangemakerStudios/Papercut-SMTP)
    * GMail
* Hosting + Database
    * Azure (app service + cosmos db)
    * Configuration in Azure (https://github.com/AquilaSands/json-to-azure-app-settings) 
    * https://learn.microsoft.com/en-us/azure/cosmos-db/introduction
    * https://github.com/IEvangelist/azure-cosmos-dotnet-repository/blob/main/src/Microsoft.Azure.CosmosRepository/Processors/DefaultCosmosQueryableProcessor.cs
* Refit automatic APIs (https://github.com/reactiveui/refit)
* BoardGameGeek
    * https://boardgamegeek.com/wiki/page/BGG_XML_API2