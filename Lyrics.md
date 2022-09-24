Lavalink4NET has the option to **retrieve lyrics** from the [Lyrics.ovh](http://lyrics.ovh/) [API](https://lyricsovh.docs.apiary.io).

## Initializing the service

Before you can retrieve lyrics from the API you have to create an instance of the [LyricsService](https://github.com/angelobreuer/Lavalink4NET/blob/master/src/Lavalink4NET/Lyrics/LyricsService.cs) class as following:

###### Using the constructor

<kbd>LyricsService(LyricsOptions options, ILavalinkCache cache = null)</kbd>

```csharp
using Lavalink4NET.Lyrics;

// Create an instance with the default options and without caching
var service = new LyricsService(new LyricsOptions());
```

<br>

###### Using Dependency Injection / IoC

```csharp
using Lavalink4NET.Lyrics;
using Microsoft.Extensions.DependencyInjection;

// Setup service provider
var serviceProvider = new ServiceCollection()
    .AddSingleton<LyricsOptions>()
    .AddSingleton<LyricsService>()
    .BuildServiceProvider();

// Get the lyrics service
var lyricsService = serviceProvider.GetRequiredService<LyricsService>();
```

## Options

Name              | Description                                                                                                     | Default
----------------- | --------------------------------------------------------------------------------------------------------------- | -------------------------------------
RestUri           | The RESTful HTTP API endpoint URI of the Lavalink node(see your `application.yml`)                              | `https://api.lyrics.ovh/v1/`
SuppressExceptions|A value indicating whether exceptions should be suppressed and requests where an exception occurs should return default.|`true`|
CacheTime | The time how long the request should be cached. Only takes effect when a cache is specified in the constructor.|5 minutes
Decompression|A value indicating whether the HTTP client should accept compressed HTTP payloads.|true|
UserAgent|The user agent header value; or null to disable the addition of the header.|`Lavalink4NET`

## Caching

The [LyricsService](https://github.com/angelobreuer/Lavalink4NET/blob/master/src/Lavalink4NET/Lyrics/LyricsService.cs) supports request
 caching which speeds up requesting. You have to specify a cache implementation 
([ILavalinkCache](https://github.com/angelobreuer/Lavalink4NET/blob/master/src/Lavalink4NET/ILavalinkCache.cs)) in the constructor 
of the [LyricsService](https://github.com/angelobreuer/Lavalink4NET/blob/master/src/Lavalink4NET/Lyrics/LyricsService.cs).

See also: [Request Caching Wiki Page](https://github.com/angelobreuer/Lavalink4NET/wiki/Request-Caching).

## Getting lyrics

You can get the lyrics for a track using the following method.

<kbd>GetLyricsAsync(string artist, string title, CancellationToken cancellationToken = default)</kbd>

###### Example

```csharp
// Get lyrics from the lyrics.ovh API service
var lyrics = await lyricsService.GetLyricsAsync("Coldplay", "Adventure of a Lifetime");

// Print out lyrics in console
Console.WriteLine(lyrics);
```
<br>

###### Result

```
Turn your magic on
Umi she'd say
Everything you want's a dream away
And we are legends every day
That's what she told me

Turn your magic on
To me she'd say
[...]
```