# Beringei Music

Web-app (PWA) til Beringei Music: alle sange med links til musiktjenesterne, og udvalgte sange kan afspilles direkte i appen, også uden net.

- `index.html`: selve appen, med sanglisten i `tracks` nederst i filen
- `audio/`: sange i 192 kbps MP3, lavet fra Mixea-masterne
- `sw.js`: gør appen installerbar og gemmer sangene til afspilning uden net
- `manifest.webmanifest` og `icons/`: app-navn og ikoner til hjemmeskærmen

Ny sang med lyd: læg MP3-filen i `audio/`, tilføj `"src": "audio/filnavn.mp3"` på sangen i `tracks`, og hæv `SHELL_CACHE`-versionen i `sw.js`.
