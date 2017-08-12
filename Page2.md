Briefly, what is .Net core?

But essentially it’s the .net platform rebuilt to run on Linux, Mac and Windows machines. At the same time Microsoft has taken the opportunity to “rebuild” certain things within the ASP.net framework (Since it’s new, you can afford to break a few eggs and get things right first time).

If you’ve used the .net framework before to build an ASP.net site, then asp.net core is just a way to build that same site using many of the existing patterns you know, but have it run on Linux machines (Which when you are running on say Azure websites, is half the price of a Windows machine). There is a small learning curve with some new paradigms introduced (Middleware, ServiceCollection, Kestrel, .net CLI/SDK), but for the most part if you know ASP.net, it should only take a day or so to get up to speed. 

Understanding .NET Core, NETStandard, .NET Core applications and ASP.NET Core

https://andrewlock.net/understanding-net-core-netstandard-and-asp-net-core/ 

Introducing .NET Standard

https://blogs.msdn.microsoft.com/dotnet/2016/09/26/introducing-net-standard/