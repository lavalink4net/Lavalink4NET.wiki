## Play track

To play a track, you first need to resolve one (for more details see "Resolving a track").

```csharp
var myTrack = await myAudioService.GetTrackAsync("Hello World!", SearchMode.YouTube);
await myPlayer.PlayAsync(myTrack);
```

<aside class="notice">The QueuedLavalinkPlayer will enqueue the specified track when one is playing, you can change the behavior using the <code>enqueue</code> parameter.</aside>

## Stop track

When a track is playing, it can be stopped using:

```csharp
await myPlayer.StopAsync(disconnect: true);
```

<aside class="notice">
The QueuedLavalinkPlayer will clear it's track queue when stopping.
</aside>

## Pause Track

This will pause the track. It can be resumed using `myPlayer.ResumeAsync()`.

```csharp
await myPlayer.PauseAsync();
```

<aside class="notice">This method throws an exception if the track is already paused. You can check with <code>State != PlayerState.Paused</code>.</aside>

## Resume Track

This will resume the paused track.

```csharp
await myPlayer.ResumeAsync();
```

<aside class="notice">This method throws an exception if the track is not paused. You can check with <code>State == PlayerState.Paused</code>.</aside>

## Seeking

```csharp
await myPlayer.SeekPositionAsync(TimeSpan.FromSeconds(12));
```

The above example will play the track at the 12th second.

## Update Volume

```csharp
await myPlayer.SetVolumeAsync(.2f);
```

The above example will set the player volume to 20%.

The player volume can be set from `0f` (Muted / 0%) to `10f` (1000%).

## Disconnecting from the channel

Disconnecting from the voice channel, disconnects the player and leaves the voice channel.

```csharp
await myPlayer.DisconnectAsync();
```

## Connecting to a voice channel

```csharp
await myPlayer.ConnectAsync(voiceChannelId, selfDeaf: false, selfMute: false);
```

Remarks on `selfDeaf` and `selfMute`:

When `selfDeaf` is `true` then the user will be self-deafened. This does not affect playing. When `selfMute` is `false` then the user will be self-muted. This will also mute the player.
