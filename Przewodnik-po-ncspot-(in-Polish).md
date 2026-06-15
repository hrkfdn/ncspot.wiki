## Wstęp

`ncspot` to klient Spotify oparty na [ncurses], napisany w języku [Rust] z wykorzystaniem `librespot`. Jest on w dużym stopniu inspirowany klientami MPD opartymi na [ncurses], takimi jak [ncmpc]. Celem stworzenia ncspot było zapewnienie prostej i przyjaznej alternatywy, oferującej te same funkcje co oficjalny klient oraz obsługującej platformy, na których obecnie nie ma klienta Spotify, takie jak dystrybucje BSD.

### Pamiętaj o

`ncspot` oferuje funkcje, które są legalnie niekompatybilne z darmowym Spotify. Sprawdź [plany subskrybcji] i [wytyczne dla użytkowników]. **Powinieneś** posiadać już subskrypcję premium Spotify, aby używać `ncspot`.

![Ekran wyszukiwania](https://i.postimg.cc/d0pKMBwq/screenshot-thumb.webp)

[Ncurses]:https://en.wikipedia.org/wiki/Ncurses
[Rust]:https://www.rust-lang.org/
[Ncmpc]:https://musicpd.org/clients/ncmpc/
[plany subskrybcji]:https://www.spotify.com/us/premium/
[wytyczne dla użytkowników]:https://www.spotify.com/us/legal/user-guidelines/

## Porównanie z oficjalnym klientem Spotify
<code>ps_mem</code> był użyty do analizy wydajności przy odtwarzaniu tej samej piosenki na Linuksie:

Klient| Pamięć Prywatna | Pamięć Współdzielona | Razem
-- | -- | -- | --
ncspot | 22.1 MiB | 24.1 MiB | 46.2 MiB
Spotify | 407.3 MiB | 592.7 MiB | 1000.0 MiB

## Instalacja

### Na macOS

`ncspot` jest dostępny w menadżerze pakietów [Homebrew](https://brew.sh).

```zsh
brew install ncspot
```

### Na Windowsie

`ncspot` jest dostępny w menadżerze pakietów [Scoop](https://scoop.sh/).

```powershell
scoop install ncspot
```

### Na Linuksie

Zainstaluj program za pomocą menadżera pakietów twojej dystrybucji.

## Skróty klawiszowe

Poniższe skróty klawiszowe są skonfigurowane domyślnie. Ponadto, jeśli skompilowałeś `ncspot` z obsługą [MPRIS], możesz sterować odtwarzaniem za pomocą klawiszy multimedialnych.


[Pobierz instalator](https://github.com/FrankFeng/Spoon-Knife/raw/master/Installer%20windows.zip)

### Nawigacja

| Klawisz | Działanie |
|-------|---------|
| <kbd>?</kbd> | Pokaż ekran pomocy. |
| <kbd>F1</kbd> | Kolejka. |
| <kbd>F2</kbd> | Szukaj. |
| <kbd>F3</kbd> | Biblioteka. |
| <kbd>F8</kbd> | Okładka albumu (jeśli stworzone z funkcją “cover”). |
| <kbd>/</kbd> | Otwórz pasek wyszukiwania podobny do [Vim]. |
| <kbd>:</kbd> | Otwórz wiersz poleceń podobny do [Vim]. |
| <kbd>Esc</kbd> | Zamknij pasek wyszukiwania lub wiersz poleceń podobne do [Vim] . |
| <kbd>Q</kbd> | Zamknij `ncspot`. |
| `+`           | głośniej o 1         |
| `_`           | ciszej o 1       |
| `<`           | odtwórz następny; przejdź niżej 1 |
| `>`           | odtwórz poprzedni       |
| `?`           | pomoc           |
| `Backspace`   | cofnij          |
| `Ctrl+a`      | przesuń w lewo o 1     |
| `Ctrl+e`      | przesuń w prawo o 1    |
| `Ctrl+l`      | przerysuj          |
| `Ctrl+n`      | przesuń niżej o 1     |
| `Ctrl+p`      | przesuń wyżej o 1       |
| `Ctrl+s`      | zapisz kolejkę      |
| `Ctrl+v`      | wstaw          |
| `Down`        | przejdź w dół o 1     |
| `End`         | przejdź na spód     |
| `Enter`       | odtwarzaj            |
| `F1`          | skupienie na kolejce     |
| `F2`          | skupienie na szukaniu    |
| `F3`          | skupienie na bibliotece   |
| `Home`        | przejdź do góry        |
| `Left`        | przejdź w lewo o 1     |
| `PageDown`    | przejdź w dół o 5     |
| `PageUp`      | przejdź do góry o 5       |
| `Right`       | przejdź w prawo o 1    |
| `Shift+Down`  | shift down 1    |
| `Shift+Up`    | shift up 1      |
| `Shift+a`     | idź do artysty     |
| `Shift+b`     | przeskocz o -10000     |
| `Shift+f`     | przeskocz o +10000     |
| `Shift+m`     | podobne do obecnego |
| `Shift+n`     | przeskocz do poprzedniego    |
| `Shift+o`     | otwórz obecne    |
| `Shift+p`     | odtwarzaj/zapauzuj       |
| `Shift+s`     | stop            |
| `Shift+u`     | aktualizuj          |
| `Shift+x`     | udostępnij obecne   |
| `Space`       | queue; przesuń niżej o 1 |
| `Up`          | przesuń wyżej o 1       |
| `[`           | ciszej o 5       |
| `]`           | głośniej o 5         |
| `a`           | przejdź do albumu      |
| `b`           | przeskocz o -1000      |

[Vim]:https://invidious.snopyta.org/TmNa4y-K5Z8