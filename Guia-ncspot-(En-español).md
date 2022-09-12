## Introducción

`ncspot` es un cliente de Spotify de [ncurses] escrito en [Rust] usando `librespot`. Está fuertemente inspirado en los clientes MPD de [ncurses], como [ncmpc]. Mi motivación era proporcionar una alternativa simple y amigable con los recursos al cliente oficial, como así como para soportar plataformas que actualmente no tienen un cliente de Spotify, como las distribuciones BSD.

### A tener en cuenta
`ncspot` ofrece características que son legalmente incompatibles con Spotify gratuito, Revisar [comparación de cuentas] y [Directrices para usuarios de Spotify]. **Debes** tener una suscripción prémium de Spotify existente para usar `ncspot`.

![Pantalla de búsqueda](https://i.postimg.cc/d0pKMBwq/screenshot-thumb.webp)

[Ncurses]:https://es.wikipedia.org/wiki/Ncurses
[Rust]:https://www.rust-lang.org/es/
[Ncmpc]:https://musicpd.org/clients/ncmpc/
[comparación de cuentas]:https://support.spotify.com/es/article/premium-plans/
[Directrices para usuarios de Spotify]:https://www.spotify.com/es/legal/user-guidelines/

## La comparación con la aplicación oficial
Se utilizó <code>ps_mem</code> para analizar su rendimiento en Linux mientras se reproducía la misma canción:

Cliente | Memoria Privada | Memoria Compartida | Total
-- | -- | -- | --
ncspot | 22.1 MiB | 24.1 MiB | 46.2 MiB
Spotify | 407.3 MiB | 592.7 MiB | 1000.0 MiB

## Instalacion

### En macOS

`ncspot` está disponible en el gestor de paquetes [Homebrew](https://brew.sh/index_es) 

```zsh
brew install ncspot
```

### En Windows

`ncspot` Está disponible en el gestor de paquetes [Scoop](https://scoop.sh/):

```powershell
scoop install ncspot
```

### En Linux

instálelo usando el administrador de paquetes de su distribución;

## Los atajos del teclado

Las combinaciones de teclas que se enumeran a continuación están configuradas de forma predeterminada. Además, si usted
compilo `ncspot` con soporte [MPRIS], es posible que pueda usar teclas de medios para controlar reproducción.

[MPRIS]:https://wiki.archlinux.org/title/MPRIS

### Navegación

| Clave | Comando |
|----------------------------------|------------------------------------------- -------------------------------------------------- |
| <kbd>?</kbd> | Mostrar pantalla de ayuda. |
| <kbd>F1</kbd> | Cola (Ver [comandos específicos](#queue)). |
| <kbd>F2</kbd> | Búsqueda. |
| <kbd>F3</kbd> | Biblioteca (Ver [comandos específicos](#library)). |
| <kbd>F8</kbd> | Carátula del álbum (si se creó con la función de "portada"). |
| <kbd>/</kbd> | Abra una barra de búsqueda similar a [Vim] (consulte [comandos específicos] (#vim-like-search-bar)). |
| <kbd>:</kbd> | Abra un símbolo del sistema similar a [Vim] (consulte [comandos específicos] (#comandos similares a [Vim])). |
| <kbd>Esc</kbd> | Cierre la barra de búsqueda similar a [Vim] o el símbolo del sistema. |
| <kbd>Q</kbd> | Salir de `ncspot`. |

[Vim]:https://invidious.snopyta.org/TmNa4y-K5Z8