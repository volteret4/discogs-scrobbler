# discogs-scrobbler

App de Android para hacer scrobble en Last.fm de tus discos físicos: escanea el código de barras, busca la edición en Discogs y la marca como escuchada.

**[Instalación](#instalación)** · **[Uso](#uso)** · [Documentación](https://volteret4.github.io/docs/proyectos/discogs-scrobbler/)

## Instalación

Necesitas Android 7 o superior. Para compilarla hacen falta el SDK de Android, JDK 17 y claves de API de [Discogs](https://www.discogs.com/settings/developers) y [Last.fm](https://www.last.fm/api/account/create).

```bash
git clone https://github.com/volteret4/discogs-scrobbler.git && cd discogs-scrobbler
```

Crea `local.properties`:

```properties
sdk.dir=/ruta/a/Android/Sdk
discogs.consumer.key=
discogs.consumer.secret=
lastfm.api.key=
lastfm.api.secret=
```

Compila e instala en el móvil conectado:

```bash
./gradlew installDebug
```

## Uso

1. Entra con tus cuentas de Discogs y Last.fm.
2. Escanea el código de barras de un disco, búscalo por nombre o elígelo en tu colección de Discogs.
3. Haz scrobble: se envían todas sus canciones, separadas 3,5 minutos entre sí.
