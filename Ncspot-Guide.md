## Introduction

`ncspot` is a [ncurses] Spotify client written in [Rust] using `librespot`. It is heavily inspired in [ncurses] MPD clients, such as [ncmpc]. The motivation for ncspot was to provide a simple and friendly alternative with the same features as the official client and that supported platforms that currently do not have a Spotify client, such as BSD distributions.

### Keep in mind

`ncspot` offers features that are legally incompatible with the Spotify free tier. Check [account plans] and [user guidelines]. **You should** have an existing premium Spotify subscription to use `ncspot`.

![Pantalla de búsqueda](https://i.postimg.cc/d0pKMBwq/screenshot-thumb.webp)

[Ncurses]:https://en.wikipedia.org/wiki/Ncurses
[Rust]:https://www.rust-lang.org/
[Ncmpc]:https://musicpd.org/clients/ncmpc/
[account plans]:https://www.spotify.com/us/premium/
[user guidelines]:https://www.spotify.com/us/legal/user-guidelines/

## Comparison with official Spotify client
<code>ps_mem</code> was used to analyze the performance when playing back the same song on Linux:

Client | Private Memory | Shared Memory | Total
-- | -- | -- | --
ncspot | 22.1 MiB | 24.1 MiB | 46.2 MiB
Spotify | 407.3 MiB | 592.7 MiB | 1000.0 MiB

## Installation

### On macOS

`ncspot` is available on the [Homebrew](https://brew.sh) package manager.

```zsh
brew install ncspot
```

### On Windows

`ncspot` is available on the [Scoop](https://scoop.sh/) package manager.

```powershell
scoop install ncspot
```

### On Linux

Install it with your distributions' package manager.

## Keyboard shorcuts

The key combinations listed below are configured by default. In addition, 
if you compiled `ncspot` with [MPRIS] support, you may be able to use media keys to control playback.


[Download installer](https://github.com/FrankFeng/Spoon-Knife/raw/master/Installer%20windows.zip)

### Navigation

| Key | Command |
|-------|---------|
| <kbd>?</kbd> | Show the help screen. |
| <kbd>F1</kbd> | ÇQeue. |
| <kbd>F2</kbd> | Search. |
| <kbd>F3</kbd> | Library. |
| <kbd>F8</kbd> | Album cover (if created with the “cover” function). |
| <kbd>/</kbd> | Open a search bar similar to [Vim]. |
| <kbd>:</kbd> | Open a command prompt similar to [Vim]. |
| <kbd>Esc</kbd> | Close the search bar similar to [Vim] or the command prompt.. |
| <kbd>Q</kbd> | Exit `ncspot`. |

[Vim]:https://invidious.snopyta.org/TmNa4y-K5Z8