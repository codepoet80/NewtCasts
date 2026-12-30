# NewtCasts

![A podcast's episodes, with one playing](images/playing.png) ![The home page: recent episodes and followed podcasts](images/home.png)

A podcast player for the Apple MessagePad 2000 and 2100 (Newton OS 2.1). Search or browse for podcasts, follow the ones you like, and listen over Wi-Fi or Ethernet. It remembers where you stopped.

A Newton can't fetch or decode a modern podcast by itself. A server, [podcast-service](https://github.com/webOSArchive/podcast-service) at podcasts.webosarchive.org, finds the podcasts, reads their feeds and converts the sound to a format the Newton can decode (IMA ADPCM). The Newton streams it a few seconds at a time, so an episode takes no room on the store.

## What you need

- A MessagePad 2000 or 2100. The eMate and older MessagePads aren't supported.
- Newton Internet Enabler 2, and a working connection that gives at least 6 KB per second: for example a Wi-Fi or Ethernet card with its driver.
- About 52K on the internal store or a card.

## Installing

Download `NewtCasts.newtonpkg` and install it with Newton Connection, or any other package installer. If NewtCasts is already on your Newton, close it and wait half a minute first.

## Using it

- **Search**, or tap **Topics**, to find a podcast. **Follow** puts it on the home page.
- Tap an episode to play it. The first time, the server may need a moment to convert it.
- Tap the bar to go to another place in the episode. The volume is in the Extras drawer.
- Tap the X next to a recent episode to take it off the home page.
- The line below the title shows the speed, how many seconds of sound are waiting, and any requests that were lost or refused. If it often runs dry, move closer to the hotspot.
- The Newton stays awake while it plays. Playing stops when you close NewtCasts or rotate the screen; your place is kept.

## Building

`ntxbuild.sh NewtCasts.newtonproj` ([Newton-Toolkit](https://github.com/codepoet80/Newton-Toolkit)/Tools) builds `NewtCasts.newtonpkg`. NTX sometimes crashes while building; run it again.

| File | |
| --- | --- |
| `config.newtonscript` | the server's address |
| `net.newtonscript` | HTTP requests, checked and retried |
| `player.newtonscript` | fetches the sound in pieces and queues them |
| `NewtCasts.newtonscript` | the screen, and what is saved |
