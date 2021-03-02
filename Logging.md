Since v6.0.0, Colore uses [LibLog][] for its logging, which adapts to whatever logging library your application or game uses.

As [LibLog has since been deprecated][liblog-deprecated], future versions of Colore (probably starting in v6.1) will migrate to using [Microsoft.Extensions.Logging.Abstractions][ms-ext-logging].

[liblog]: https://github.com/damianh/LibLog
[liblog-deprecated]: https://github.com/damianh/LibLog/issues/270
[ms-ext-logging]: https://docs.microsoft.com/en-us/aspnet/core/fundamentals/logging/?view=aspnetcore-5.0