Lavalink4NET supports multiple [Lavalink plugins](https://github.com/freyacodes/Lavalink/blob/master/PLUGINS.md), including:

- [**SponsorBlock**](https://github.com/Topis-Lavalink-Plugins/Sponsorblock-Plugin) - A Lavalink plugin to skip SponsorBlock segments in YouTube videos.
- [**Google Cloud TTS**](https://github.com/DuncteBot/tts-plugin) - A Lavalink plugin to add support for Google TTS capabilities.
- [**Topis Source Manager**](https://github.com/Topis-Lavalink-Plugins/Topis-Source-Managers) - A Lavalink plugin to add some custom sources including Spotify & apple Music.
- [**Lavalink Filter Plugin**](https://github.com/rohank05/lavalink-filter-plugin) - A Lavalink plugin to add additional filters like Echo. (Previously named Extra Filter Plugin)
- [**DuncteBot**](https://github.com/DuncteBot/skybot-lavalink-plugin) - A Lavalink plugin to add a ton of custom sources including MixCloud, Cyp.it, Reddit, Tiktok and many more.

## Adding Plugins To Lavalink
To install plugins either download the latest release file from their respective respository and place it in your `plugins` folder. You can also simply list them in your `application.yml`. However, the `application.yml` method will vary depending on the plugin you are adding. Refer to their specific repositories if you go this route.

## Configuring/Using SponsorBlock
To initialize the integration, call the UseSponsorBlock method on the audio service:
```cs
var audioService = serviceProvider.GetRequiredService<IAudioService>();
audioService.UseSponsorBlock();
```

You can configure the default categories to skip by:
```cs
var sponsorBlock = audioService.Integrations.Get<ISponsorBlockIntegration>();
sponsorBlock.DefaultSkipCategories = ImmutableArray.Create(
	SegmentCategory.SelfPromotion,
	SegmentCategory.Sponsor,
	SegmentCategory.Intro,
	SegmentCategory.Outro,
	SegmentCategory.Filler,
	SegmentCategory.Interaction,
	SegmentCategory.Preview,
	SegmentCategory.OfftopicMusic
);
```

**Note:** The above code snippit lists all current categories, you should only define/include the ones you would like to skip. By default, no categories are selected.

You can also configure sponsorblock on a per-guild basis, like:
```cs
var player = await GetPlayerAsync();

if(player == null)
{
	return;
}

player.GetCategories().Add(SegmentCategory.Intro);
player.GetCategories().Remove(SegmentCategory.OfftopicMusic);
player.GetCategories().AddAll();
```

## Configuring/Using Google Cloud TTS
You can implement a basic version of the Google TTS system with the following code:
```cs
var track = await _audioService.GetTextToSpeechTrackAsync("Hello!").ConfigureAwait(false);
await player.PushTrackAsync(track).ConfigureAwait(false);
```

or you can configure more advanced settings using the following code:
```cs
var input = new SynthesisInput { Text = text, };

var options = new VoiceSelectionParameters
{
	Gender = SsmlVoiceGender.Male,
	LanguageCode = "de-DE",
};

var config = new AudioConfiguration
{
	Pitch = 2F,
};

var track = await _audioService.GetTextToSpeechTrackAsync(input, options, config).ConfigureAwait(false);
await player.PushTrackAsync(track).ConfigureAwait(false);
```

## Configuring/Using Topis Source Manager
The Topis Source Manager plugin does not require any configuration in Lavalink4Net. All you have to do is install it in Lavalink as a plugin and [**enqueue**](https://github.com/angelobreuer/Lavalink4NET/wiki/Tracks#getting-tracks) tracks like you would normally.


## Configuring/Using Lavalink Filter Plugin
The lavalink filter plugin does not require any configuration in Lavalink4Net. All you have to do is install it in Lavalink as a plugin and use the following code to apply it:
```cs
var options = new EchoFilterOptions
{
	Delay = 1,
	Decay = 0
};

player.Filters.Echo(options);
await player.Filters.CommitAsync();
```

Due to these being external filters, the process to get the current values of them are also differnet. For example, you can get the current values of the echo filter with this:
```cs
var echoDelay = (player.Filters?[EchoFilterOptions.Name] as EchoFilterOptions)?.Delay ?? 1;
var echoDecay = (player.Filters?[EchoFilterOptions.Name] as EchoFilterOptions)?.Decay ?? 0;
```

## Configuring/Using DuncteBot
The DuncteBot plugin does not require any configuration in Lavalink4Net. All you have to do is install it in Lavalink as a plugin and [**enqueue**](https://github.com/angelobreuer/Lavalink4NET/wiki/Tracks#getting-tracks) tracks like you would normally.