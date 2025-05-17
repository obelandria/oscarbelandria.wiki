En esta guía detallada aprenderás cómo montar un servidor multimedia completamente automatizado que, al añadir una serie o película, se encargue de:
Buscar enlaces (torrents/magnets) con Jackett/Prowlarr
Gestionar contenidos (Sonarr para series, Radarr para películas)
Descargar archivos vía Torrent
Ver el contenido en tu TV con Plex o Jellyfin
¡Solo necesitas definir un docker-compose.yml y unas variables de entorno!

1. Prepara tu entorno
Crea un directorio para el proyecto
Crea un archivo nano .env con estas variables (ajusta ARRPATH a tu ruta de almacenamiento)

```bash
nano .env
```

Agregamos la siguiente informacion y guardamos

```bash
ARRPATH=/media/ # CUIDADO! mantener la barra del final al cambiar la ruta

# Variables globales
TZ=Europe/Madrid
PUID=1000
PGID=1000
```
creamos el archivo docker-compose.yml

```bash
nano docker-compose.yml
```


```bash
services:
  # Gestores de Descargas (Torrent)
  qbittorrent:
    image: lscr.io/linuxserver/qbittorrent:latest
    container_name: qbittorrent
    hostname: qbittorrent
    restart: unless-stopped
    volumes:
      - ${ARRPATH}qbittorrent/config:/config
      - ${ARRPATH}downloads:/downloads
    ports:
      - "8080:8080"       # Interfaz Web
      - "6881:6881"       # Puerto TCP para Torrents
      - "6881:6881/udp"   # Puerto UDP para Torrents
    environment:
      - WEBUI_PORT=8080
      - TORRENTING_PORT=6881
    env_file:
      - ./.env

  # Indexadores
  prowlarr:
    image: lscr.io/linuxserver/prowlarr:latest
    container_name: prowlarr
    hostname: prowlarr
    restart: unless-stopped
    volumes:
      - ${ARRPATH}prowlarr/config:/config
      - ${ARRPATH}prowlarr/backup:/data/backup
      - ${ARRPATH}downloads:/downloads
    ports:
      - "9696:9696"       # Interfaz Web
    env_file:
      - ./.env

  jackett:
    image: lscr.io/linuxserver/jackett:latest
    container_name: jackett
    hostname: jackett
    restart: unless-stopped
    volumes:
      - ${ARRPATH}jackett/data:/config
      - ${ARRPATH}blackhole:/downloads
    ports:
      - "9117:9117"       # Interfaz Web
    env_file:
      - ./.env

  # Gestión de Medios (Películas y Series)
  sonarr:
    image: lscr.io/linuxserver/sonarr:latest
    container_name: sonarr
    hostname: sonarr
    restart: unless-stopped
    volumes:
      - ${ARRPATH}sonarr/config:/config
      - ${ARRPATH}sonarr/backup:/data/backup
      - ${ARRPATH}sonarr/tvshows:/data/tvshows
      - ${ARRPATH}downloads:/downloads
    ports:
      - "8989:8989"       # Interfaz Web
    env_file:
      - ./.env

  radarr:
    image: lscr.io/linuxserver/radarr:latest
    container_name: radarr
    hostname: radarr
    restart: unless-stopped
    volumes:
      - ${ARRPATH}radarr/config:/config
      - ${ARRPATH}radarr/movies:/data/movies
      - ${ARRPATH}radarr/backup:/data/backup
      - ${ARRPATH}downloads:/downloads
    ports:
      - "7878:7878"       # Interfaz Web
    env_file:
      - ./.env

  # Servidores de Streaming Multimedia
  jellyfin:
    image: lscr.io/linuxserver/jellyfin:latest
    container_name: jellyfin
    hostname: jellyfin
    restart: unless-stopped
    volumes:
      - ${ARRPATH}jellyfin/config:/config
      - ${ARRPATH}radarr/movies:/data/movies
      - ${ARRPATH}sonarr/tvshows:/data/tvshows
    ports:
      - "8096:8096/tcp"   # Interfaz Web
      - "7359:7359/udp"   # Descubrimiento automático
      - "1900:1900/udp"   # DLNA/UPnP
    env_file:
      - ./.env

  plex:
    image: lscr.io/linuxserver/plex:latest
    container_name: plex
    hostname: plex
    network_mode: host #El puerto será 32400, entra en IP:32400/web
    restart: unless-stopped
    environment:
      - VERSION=docker
      # Si quieres que Plex se reclame automáticamente, descomenta y pon tu token:
      # - PLEX_CLAIM=<TU_PLEX_CLAIM_TOKEN>
    volumes:
      - ${ARRPATH}plex/config:/config
      - ${ARRPATH}sonarr/tvshows:/data/tvshows
      - ${ARRPATH}radarr/movies:/data/movies
    env_file:
      - ./.env
```

3. Arranca los contenedores

```bash
docker compose up -d
```

4. Configuración inicial suite *arr

qBittorrent
1. Accede a http://<TU_SERVIDOR>:8080 (usuario admin, contraseña de docker logs qbittorrent).
2. Cambia credenciales en Tools > Options > Web UI y dale a Save

Radarr / Sonarr
1. Entra en http://<TU_SERVIDOR>:7878 (Radarr) o 8989 (Sonarr).
2. Media Management: añade /data/movies o /data/tvshows; si no es editable, ajusta permisos chown -R 1000:1000 /media
3. Download Clients: añade qBittorrent (host qbittorrent, puerto 8080, tus credenciales) o el cliente que vayas a usar
4. Copia la API Key en General.

Prowlarr
1. http://<TU_SERVIDOR>:9696
2. Download Clients: conecta qBittorrent.
3. Apps: añade Radarr y Sonarr usando sus URLs (http://<TU_SERVIDOR>:7878) y sus API Keys.

Indexers
1. Añade indexadores de contenido en Prowlarr ➞ Indexers > Add Indexer

5. Demo: descarga de dominio público
En Radarr he descargado unas películas de dominio público sin copyright.
1. Add New Movie → The Birth of a Nation (1915)
2. Observa cómo cambia a Downloading y aparece en qBittorrent.
3. Repite con Nanook of the North (1922) y The General (1926).

En Jellyfin/Plex tendrás las películas con carátulas, sinopsis y actores listas para reproducir

6. Bonus Q&A
* Hardlinks: evita duplicar espacio. En Radarr/Sonarr > Settings > Media Management > Importing ➞ activa Use Hardlinks (está activada por defecto). Para que este funcione es necesario que las carpetas estén en el mismo medio.
* Búsqueda multilenguaje: en Settings > Profiles, edita perfiles y cambia Language: Spanish para buscar también en castellano. Gracias a Dani de [Domoticarte](https://www.youtube.com/@domoticarte?ref=jonatancastro.com) por el tip!.
* Más apps: incorpora fácilmente Lidarr (música) o Readarr (libros) copiando sus bloques oficiales Docker Compose.
* VPN global: añade el contenedor [Gluetun](https://github.com/qdm12/gluetun?ref=jonatancastro.com) en tu Compose y configura tus servicios para que enruten todo el tráfico a través de él.
