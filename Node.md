## Creating an instance

> Creating an instance of the LavalinkNode class

```csharp
var audioService = new LavalinkNode(new LavalinkNodeOptions
{
    RestUri = "http://localhost:8080/",
    WebSocketUri = "ws://localhost:8080/",
    Password = "youshallnotpass"
}, new DiscordClientWrapper(client));
```

To start a new connection to a Lavalink node. You have to create an instance of the [LavalinkNode](https://github.com/angelobreuer/Lavalink4NET/blob/master/src/Lavalink4NET/LavalinkNode.cs) class.

See right for an example.

The [LavalinkNode](https://github.com/angelobreuer/Lavalink4NET/blob/master/src/Lavalink4NET/LavalinkNode.cs) constructor requires [options](https://github.com/angelobreuer/Lavalink4NET/blob/master/src/Lavalink4NET/LavalinkNodeOptions.cs) and a [discord client wrapper](https://github.com/angelobreuer/Lavalink4NET/blob/master/src/Lavalink4NET/IDiscordClientWrapper.cs) (, optional a [cache](https://github.com/angelobreuer/Lavalink4NET/blob/master/src/Lavalink4NET/ILavalinkCache.cs) and a [logger implementation](https://github.com/angelobreuer/Lavalink4NET/blob/master/src/Lavalink4NET/Util/ILogger.cs)).

<kbd>LavalinkNode(LavalinkNodeOptions options, IDiscordClientWrapper client, ILogger logger = null, ILavalinkCache cache = null)`</kbd>

<aside class="notice">
There is no implementation of an IDiscordClientWrapper in Lavalink4NET. You have to install <a href="https://www.nuget.org/packages/Lavalink4NET.Discord.NET/">Lavalink4NET.Discord_NET</a> or <a href="https://www.nuget.org/packages/Lavalink4NET.DSharpPlus/">Lavalink4NET.DSharpPlus</a> or you have to implement your own Discord Client.
</aside>

### Constructor Parameters

> Usage with Dependency Injection (Microsoft.Extensions.DependencyInjection)

```csharp
using Microsoft.Extensions.DependencyInjection; // NuGet: Microsoft.Extensions.DependencyInjection
using Lavalink4NET;                             // NuGet: Lavalink4NET
using Lavalink4NET.Discord_NET;                 // NuGet: Lavalink4NET.Discord_NET
using Discord;                                  // NuGet: Discord.Net

var serviceProvider = new ServiceCollection()
    // [ Other services ]
    .AddSingleton<DiscordSocketClient>()
    .AddSingleton<IDiscordClientWrapper, DiscordClientWrapper>()
    .AddSingleton<IAudioService, LavalinkNode>()

    .AddSingleton(new LavalinkNodeOptions // consider using a configuration
    {
        RestUri = "http://localhost:8080/",
        WebSocketUri = "ws://localhost:8080/",
        Password = "youshallnotpass"
    })
    // [ Other services ]
    .BuildServiceProvider();

var audioService = serviceProvider.GetRequiredService<IAudioService>();
// do something .. don't forget disposing serviceProvider!
```

Name    | Description
------- | ----------------------------------------------------------------
options | The options for the node. More description below.
client  | The discord client wrapper for interacting with the Discord API.
logger  | An optional logger callback interface.
cache   | An optional cache (to cache track searches / loads)
CacheTime | The time how long the request should be cached. Only takes effect when a cache is specified in the constructor.|5 minutes
Decompression|A value indicating whether the HTTP client should accept compressed HTTP payloads.|true|
UserAgent|The user agent header value; or null to disable the addition of the header.|`Lavalink4NET`
### Options

> Example Options

```csharp
var options = new LavalinkNodeOptions
{
    RestUri = "http://localhost:8080/",
    WebSocketUri = "ws://localhost:8080/",
    Password = "youshallnotpass",
    AllowResuming = true,
    BufferSize = 1024 * 1024 // 1 MiB
    DisconnectOnStop = false,
    ReconnectStrategy = ReconnectStrategies.DefaultStrategy,
    DebugPayloads = false
};
```

Name              | Description                                                                                                     | Default
----------------- | --------------------------------------------------------------------------------------------------------------- | -------------------------------------
AllowResuming     | A value indicating whether it should be tried to resume the Lavalink server session if the connection was lost. | true
BufferSize        | The internal receive buffer size (buffer can overflow and will be stored in a infinity-expanding buffer)        | 1048576 (`1 MiB`)
DisconnectOnStop  | A value indicating whether a player should disconnect if the playing track stops and there are no enqueued.     | true
ReconnectStrategy | The reconnect strategy to use when the connection to the Lavalink server was lost.                              | `ReconnectStrategies.DefaultStrategy`
WebSocketUri      | The WebSocket Endpoint URI of the Lavalink server.                                                              | `ws://localhost:8080/`
DebugPayloads     | A value indicating whether the payload I/O should be logged.                                                    | false
Password          | The lavalink node password (see your `application.yml`)                                                         | `youshallnotpass`
RestUri           | The RESTful HTTP API endpoint URI of the Lavalink node(see your `application.yml`)                              | `http://localhost:8080/`

--------------------------------------------------------------------------------

## Using the Node

> Initializing the Lavalink Node

```csharp
// Get required services
var discordClient = serviceProvider.GetRequiredService<DiscordSocketClient>();
var audioService = serviceProvider.GetRequiredService<IAudioService>();

// Note: Do not hard-code your token, consider using an external file which
// is not being deployed to the VCS. Treat your token as your password.
await _client.LoginAsync(TokenType.Bot, "[Your Token]");
await _client.StartAsync();

// Initialize Lavalink Node connection
discordClient.Ready += () => audioService.InitializeAsync();
```

Before using the node, you have to initialize it.

`LavalinkNode#InitializeAsync()`

<aside class="warning">
You must connect to the Discord Gateway first. It is recommended to initialize the node in the <code>Ready</code> event of the discord client.
</aside>

Okay, done! Before running the program make sure that your lavalink server is running.
