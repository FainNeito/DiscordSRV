# Enthusia Discord `-ip` reply

The bot sends an embed in the originating channel when someone types `-ip` in the configured Discord server. The reply is disabled by default. Existing plain-text canned responses continue to use `DiscordCannedResponses`.

To enable the embed, replace the `DiscordServerIpResponse` section in the responding bot's `messages.yml` with this configuration. Enable it on one bot per Discord server to prevent duplicate replies.

```yaml
DiscordServerIpResponse:
  Enabled: true
  GuildId: "1410303324745371709"
  Embed:
    Color: "#F58B24"
    Title:
      Text: "Enthusia SMP Server IP"
    ThumbnailUrl: "https://raw.githubusercontent.com/FainNeito/DiscordSRV/master/docs/assets/enthusia-logo-animated.gif"
    Description: |-
      **Java Edition** `enthusia.net`
      **Bedrock Edition** `bedrock.enthusia.net`
      **Bedrock Port** `19132`

      **How to Join on Xbox, PlayStation, and Nintendo Switch**
      [Watch the console connection guide](https://www.youtube.com/watch?v=55-QIFQ2sf4)
```

The thumbnail uses the 13-frame Enthusia crest from the resource pack. Discord uses its image proxy to display it. Animation playback follows the viewer's Discord GIF and reduced-motion settings.
