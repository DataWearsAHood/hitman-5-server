# Containerised deployment

Containerised version of [LennardF1989's reverse-engineering of the contracts server](https://github.com/LennardF1989/Hitman-5-Server/releases/), based on [this guide](https://steamcommunity.com/sharedfiles/filedetails/?id=3005272574)

- File fetched at build-time (Server binary): [Linux-x64.zip](https://github.com/LennardF1989/Hitman-5-Server/releases/download/v1.2.2/Linux-x64.zip)

## Using the server

- Game setup (same as direct use of the conde/binaries):
  - Add `Bin/Hook/dinput8.dll` and `Bin/Hook/hook.ini` to game-root (e.g.: `~/.local/share/Steam/steamapps/common/Hitman Absolution`)
  - Configure `Steam > Hitman Absolution > Properties > General > Launch Options` with `WINEDLLOVERRIDES=dinput8=n,b %command%`
- Docker setup:
  - Optionally, set custom zip-URL and SHA256SUM via .env
  - Optionally, edit the values in the `Src/HM5.Server/appsettings.json` file
  - Build/launch with `sudo docker compose run --service-ports hm5-server`
    - Or if already built: `sudo docker compose up hm5-server`
- In-game: select the `Contracts` mode

### Dev rebuild steps

When making changes, it's important to tear-down _both the container and image_ so the rebuild pulls in all changes: `sudo docker compose up --build --force-recreate --remove-orphans hm5-server`
