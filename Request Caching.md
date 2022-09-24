Lavalink4NET supports request caching of tracks to the Lavalink node.

To use this feature an implementation of [ILavalinkCache](https://github.com/angelobreuer/Lavalink4NET/blob/master/src/Lavalink4NET/ILavalinkCache.cs) is required. You can use the [Lavalink4NET.MemoryCache](https://www.nuget.org/packages/Lavalink4NET.MemoryCache/) NuGet-Package for an example implementation.

## Example (using Constructor):

```csharp
using Lavalink4NET;
using Lavalink4NET.MemoryCache;

var cache = new LavalinkCache(); // <--
var myNode = new LavalinkNode([...], cache);
```

## Example (using DependencyInjection / IoC):

```csharp
using Lavalink4NET;
using Lavalink4NET.MemoryCache;
using Microsoft.Extensions.DependencyInjection;

var collection = new ServiceCollection()
    .AddSingleton<ILavalinkCache, LavalinkCache>() // <--
    .AddSingleton<IAudioService, LavalinkNode>()
    .AddSingleton<IDiscordClientWrapper, ...>()
    .BuildServiceProvider();
```
