### Library

While the bulk of the documentation refers to using SiteWarmer as a [console application](https://github.com/baynezy/SiteWarmer/wiki/Console-Application) it is also designed to be usable as a class library in other projects.

#### Architecture

[![Class Diagram](images/ClassDiagram.png)](images/ClassDiagram.png)

##### SiteWarmer.Core.Config.Check

This is the basic unit of SiteWarmer; these represent each individual URL that you wish to hit and what the expected content is on the resultant response.

##### SiteWarmer.Core.Config.IConfig

By implementing this interface you are creating a way to get the collection of `Check`s that will be required for the test run or Warming.

###### SiteWarmer.Core.Config.FileConfig

This is a concrete implementation of `IConfig` this takes a [text config file](https://github.com/baynezy/SiteWarmer/wiki/Config-File) of URLs and turns each into a `Check`. **NB** - this does not support Positive or Negative Content Matches.

###### SiteWarmer.Core.Config.XmlConfig

This is a concrete implementation of `IConfig` this takes an [xml config file](https://github.com/baynezy/SiteWarmer/wiki/Config-File) of URLs and content matches and turns each into a `Check`.

#### SiteWarmer.Core.Comms.IRequester

By implementing this interface you are creating a way to request a `Check` and retrieve its status and HTML source.

##### SiteWarmer.Core.Comms.Requester

This is a concrete implementation of `IRequester` this will take a `Check` in and hit it over HTTP and record the HTTP Status Code and the HTML Source returned.

#### SiteWarmer.Core.Logging.ILogger

By implementing this interface you are creating a way to log the outcome of requesting a `Check`.

##### SiteWarmer.Core.Logging.ConsoleLogger

This is a concrete implementation of `ILogger` this will take a `Check` and log it's result to the `Console`.

##### SiteWarmer.Core.Logging.FileLogger

This is a concrete implementation of `ILogger` this will take a `Check` and only log URLs that failed to pass to a file called error.log.

##### SiteWarmer.Core.Logging.LoggerCollection

This is a concrete implementation of `ILogger` it allows you to use multiple `ILogger`s at the same time by utilising its `Add` method.

#### SiteWarmer.Core.Warmer

This class is the boss of all the others. It takes your implementation of `IConfig`, `IRequester` and `ILogger` and Warms all the URLs and logs the results.

#### SiteWarmer.Core.RepeatWarmer

This class sub-classes `Warmer` and allows you to indicate how many times a `Check` that doesn't pass should be repeated.