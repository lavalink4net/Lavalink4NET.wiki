## Enabling logging

Lavalink4NET provides additional logging:

To enable it specify a logger implementation in the constructor:

```csharp
var audioService = new LavalinkNode(new LavalinkNodeOptions{[...]}, 
    new DiscordClientWrapper(client),
    [Your Logger Implementation]);
```

## Creating a logger implementation

> Example implementation

```csharp
public class MyLogger
{
    public void Log(object source, string message, LogLevel level = LogLevel.Information, Exception exception = null) 
    {
        Console.WriteLine($"{level} {message} (from {source.GetType().FullName})");

        if (exception != null)
        {
            Console.WriteLine(exception);
        }
    }
}
```

For an example implementation you can see: [CustomLogger.cs](https://github.com/angelobreuer/Lavalink4NET/blob/master/samples/Lavalink4NET.Discord_NET.ExampleBot/CustomLogger.cs). The example is a wrapper for Microsoft.Extensions.Logging(.Abstraction) to a Lavalink4NET logger.

If you want to create your own logger implementation, you need to implement the [ILogger](https://github.com/angelobreuer/Lavalink4NET/blob/master/src/Lavalink4NET/Util/ILogger.cs) interface.
