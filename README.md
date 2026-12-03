# TPV Mello Caja — releases

Este repo **solo publica binarios**: el instalador de Windows (`*-setup.exe`), su firma del
actualizador (`.sig`) y `latest.json`, que las cajas consultan para actualizarse solas.

- Estable: `https://github.com/mellomda3/tpv-mello-releases/releases/latest/download/latest.json`
- Beta: `https://github.com/mellomda3/tpv-mello-releases/releases/download/channel-beta/latest.json`

El código fuente es privado. Las actualizaciones van firmadas con la clave del actualizador de
Tauri: una caja solo instala un paquete cuya firma coincide con la clave pública que trae.
El instalador **no** tiene firma Authenticode, así que Windows SmartScreen puede avisar en una
instalación nueva ("Más información" → "Ejecutar de todas formas").
