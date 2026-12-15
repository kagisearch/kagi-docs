# Embedded Video Playback

Kagi can play supported videos from search results without opening the video’s original site.

Select a supported video thumbnail in search results or the Videos tab to open the player. The player opens in a dialog on desktop and fills the screen on mobile. Click a result title to open its original page. Close the player with the close button, Escape, or a click outside.

![Embedded video playback prompt with Play here and Watch on original site options](media/embedded-video-playback.png)

## Playback options

The default setting, **Ask before playing**, shows a prompt with two options:

- **Play here** opens the embedded player.
- **Watch on original site** opens the video on its original site.

The prompt also has a **Remember my choice across devices** checkbox. It is checked by default. When checked, your choice is saved to your Kagi account and applies across devices.

You can change this behavior in [Search Settings](../settings/search.md), under **Embedded Video Playback**:

- **Ask before playing** shows the prompt each time. This is the default.
- **Always play the embedded video** opens the player when you select a video thumbnail.
- **Always open the original site** opens the video on its original site.

## Supported videos and privacy

Embedded playback supports YouTube, Vimeo, Facebook, and Instagram. Kagi tries to embed videos from supported platforms and formats. Links from unsupported platforms or formats open as usual on their original sites.

Playing a video here connects your browser directly to the video provider. In **Ask before playing** mode, Kagi loads the embedded player only after you select **Play here**.

JavaScript is required for inline playback. Inline playback is not available in Privacy Pass sessions.
