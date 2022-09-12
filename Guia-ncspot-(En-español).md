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