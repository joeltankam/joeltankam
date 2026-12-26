<h1 align="center">Joël Tankam</h1>
<p align="center">
  Software engineer &nbsp;·&nbsp; Distributed systems &amp; .NET<br>
  <a href="https://joeltankam.com/"><strong>joeltankam.com</strong></a> &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/joeltankam/">LinkedIn</a>
</p>

## Real-time market data at Société Générale CIB

I lead the rewrite of a real-time market data platform that spans multiple cloud providers. I help design the cloud architecture, build .NET microservices and ASP.NET Core APIs, and own the CI/CD pipelines that deploy our services to Kubernetes.

Previously, I led a cross-team migration to .NET Core, built tools to automate builds and deployments, and mentored engineers through the transition.

## Personal projects and open source

I’m passionate about the .NET ecosystem and runtime internals. My personal projects also give me room to explore distributed systems, concurrency, and software performance.

When I build developer tools, I pay particular attention to what the API promises, how the defaults behave under load, and how easily someone else can reproduce a failure. I also try to contribute to open source projects whenever I can.

## Featured project &nbsp; / &nbsp; [Cassy](https://github.com/joeltankam/Cassy)

Cassy records selected ASP.NET Core requests so you can replay them against an isolated test server, reproduce a bug, or compare HTTP status codes across builds.

> **What happens when requests arrive faster than storage can keep up?**
>
> By default, Cassy drops new recordings when its queue fills up. The request keeps moving. If a missing recording would make a bug harder to reproduce, you can give the queue a little time to free up space.

```csharp
options.Pipeline.FullMode = ChannelFullMode.Wait;
options.Pipeline.EnqueueTimeout = TimeSpan.FromMilliseconds(50);
```

[Run the example ↗](https://github.com/joeltankam/Cassy#quick-start) &nbsp; · &nbsp; [Explore the delivery pipeline ↗](https://github.com/joeltankam/Cassy/blob/master/docs/pipeline.md)

For new APIs, I built [dotnet-template](https://github.com/joeltankam/dotnet-template), a .NET 10 API starter with build-time analyzers, container publishing, and CI.
