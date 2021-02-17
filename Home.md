Welcome to the Sample webApi with serilog wiki!

## Assumptions:
Logging destination : Splunk Cloud
Output : Console, WebApp logging system will read console logs and forwards to Splunk.

## Guide For configuration:

1. Provide logging configuration through file (appsettings.json) for different application if required -- for MVP
2. Need to create Standard Logging library to abstract logging standards -- Create and add this package to nuget package manager (Probably Azure Artifacts) -- Card in backlog


## Guide for development: 
1. Install the Standard logging library.
2. Application should not fail if the logger fails and it should write the event to debug console.
3. Write log information 
Ex: `_logger.LogInformation("called claim {CliamId}", CliamId);`
4. Use ForContext() method returns an ILogger that attaches a specified property to all of the events logged through it.
Ex: 
```
_logger
        .ForContext("ClaimId", claimId)
        .LogInformation("called claim) 
        .LogInformation("Storing claim state in DB");`
```
5. Logging configuration and output.
Using output Template:
```
.WriteTo.Console(
                                    outputTemplate: "[{Timestamp:HH:mm:ss} {CorrelationId} {Level:u3}] {Message:lj} {Properties:j}{NewLine}{Exception}")
```                                    
Log Output:
```
[13:36:13  INF] Request starting HTTP/1.1 GET http://localhost:5000/weatherforecast   {"Protocol": "HTTP/1.1", "Method": "GET", "ContentType": null, "ContentLength": null, "Scheme": "http", "Host": "localhost:5000", "PathBase": "", "Path": "/weatherforecast", "QueryString": "", "EventId": {"Id": 1}, "SourceContext": "Microsoft.AspNetCore.Hosting.Diagnostics", "RequestId": "0HM6J3BI3Q8R6:00000001", "RequestPath": "/weatherforecast", "SpanId": "|bb250333-44973bf0a0de9702.", "TraceId": "bb250333-44973bf0a0de9702", "ParentId": "", "ConnectionId": "0HM6J3BI3Q8R6"}
[13:36:13  INF] Executing endpoint 'webApi.Controllers.WeatherForecastController.Get (webApi)' {"EventId": {"Name": "ExecutingEndpoint"}, "SourceContext": "Microsoft.AspNetCore.Routing.EndpointMiddleware", "RequestId": "0HM6J3BI3Q8R6:00000001", "RequestPath": "/weatherforecast", "SpanId": "|bb250333-44973bf0a0de9702.", "TraceId": "bb250333-44973bf0a0de9702", "ParentId": "", "ConnectionId": "0HM6J3BI3Q8R6"}
[13:36:13  INF] Route matched with {action = "Get", controller = "WeatherForecast"}. Executing controller action with signature System.Collections.Generic.IEnumerable`1[webApi.WeatherForecast] Get() on controller webApi.Controllers.WeatherForecastController (webApi). {"EventId": {"Id": 3, "Name": "ControllerActionExecuting"}, "SourceContext": "Microsoft.AspNetCore.Mvc.Infrastructure.ControllerActionInvoker", "ActionId": "818f6827-49de-414b-bdca-57c2d0b4b43c", "ActionName": "webApi.Controllers.WeatherForecastController.Get (webApi)", "RequestId": "0HM6J3BI3Q8R6:00000001", "RequestPath": "/weatherforecast", "SpanId": "|bb250333-44973bf0a0de9702.", "TraceId": "bb250333-44973bf0a0de9702", "ParentId": "", "ConnectionId": "0HM6J3BI3Q8R6"}
[13:36:13  INF] called claim az500 {"SourceContext": "webApi.Controllers.WeatherForecastController", "ActionId": "818f6827-49de-414b-bdca-57c2d0b4b43c", "ActionName": "webApi.Controllers.WeatherForecastController.Get (webApi)", "RequestId": "0HM6J3BI3Q8R6:00000001", "RequestPath": "/weatherforecast", "SpanId": "|bb250333-44973bf0a0de9702.", "TraceId": "bb250333-44973bf0a0de9702", "ParentId": "", "ConnectionId": "0HM6J3BI3Q8R6"}
[13:36:13  INF] Executing ObjectResult, writing value of type 'webApi.WeatherForecast[]'. {"EventId": {"Id": 1, "Name": "ObjectResultExecuting"}, "SourceContext": "Microsoft.AspNetCore.Mvc.Infrastructure.ObjectResultExecutor", "ActionId": "818f6827-49de-414b-bdca-57c2d0b4b43c", "ActionName": "webApi.Controllers.WeatherForecastController.Get (webApi)", "RequestId": "0HM6J3BI3Q8R6:00000001", "RequestPath": "/weatherforecast", "SpanId": "|bb250333-44973bf0a0de9702.", "TraceId": "bb250333-44973bf0a0de9702", "ParentId": "", "ConnectionId": "0HM6J3BI3Q8R6"}
[13:36:13  INF] Executed action webApi.Controllers.WeatherForecastController.Get (webApi) in 2.3038ms {"EventId": {"Id": 2, "Name": "ActionExecuted"}, "SourceContext": "Microsoft.AspNetCore.Mvc.Infrastructure.ControllerActionInvoker", "ActionId": "818f6827-49de-414b-bdca-57c2d0b4b43c", "RequestId": "0HM6J3BI3Q8R6:00000001", "RequestPath": "/weatherforecast", "SpanId": "|bb250333-44973bf0a0de9702.", "TraceId": "bb250333-44973bf0a0de9702", "ParentId": "", "ConnectionId": "0HM6J3BI3Q8R6"}
[13:36:13  INF] Executed endpoint 'webApi.Controllers.WeatherForecastController.Get (webApi)' {"EventId": {"Id": 1, "Name": "ExecutedEndpoint"}, "SourceContext": "Microsoft.AspNetCore.Routing.EndpointMiddleware", "RequestId": "0HM6J3BI3Q8R6:00000001", "RequestPath": "/weatherforecast", "SpanId": "|bb250333-44973bf0a0de9702.", "TraceId": "bb250333-44973bf0a0de9702", "ParentId": "", "ConnectionId": "0HM6J3BI3Q8R6"}
[13:36:13  INF] Request finished in 4.5189ms 200 application/json; charset=utf-8 {"ElapsedMilliseconds": 4.5189, "StatusCode": 200, "ContentType": "application/json; charset=utf-8", "EventId": {"Id": 2}, "SourceContext": "Microsoft.AspNetCore.Hosting.Diagnostics", "RequestId": "0HM6J3BI3Q8R6:00000001", "RequestPath": "/weatherforecast", "SpanId": "|bb250333-44973bf0a0de9702.", "TraceId": "bb250333-44973bf0a0de9702", "ParentId": "", "ConnectionId": "0HM6J3BI3Q8R6"}
```
Splunk Output:

## Ref:
1. Best Practices : https://benfoster.io/blog/serilog-best-practices/
2. Serilog.AspNetCore: This package routes ASP.NET Core log messages through Serilog- https://github.com/serilog/serilog-aspnetcore

## Questions:

 1. Have different HEC token for different environment/Application/Agency -- its going to be stdout