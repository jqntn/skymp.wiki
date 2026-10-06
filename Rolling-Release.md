# Rolling Release

The game server gives each new client build to the testers. A tester starts the game with one script, and the script installs the newest build first.

## How it works

| Step | Where | What happens |
|---|---|---|
| 1 | Your build | `cmake --build . --config Release` builds the client. |
| 2 | Your build | The target `publish_client_dist` zips `build/dist/client` into `build/dist/server/data/client/skymp-client.zip`. The zip has no `skymp5-client-settings.txt`. |
| 3 | Your build | The target writes the SHA-256 of the zip into `version.txt` next to it. |
| 4 | Game server | The server serves the `data` folder over HTTP: port 3000 when the game port is 7777, else the game port plus 1. |
| 5 | Tester PC | `skymp-update-and-play.bat` reads `version.txt`. If the version is new, it downloads the zip, checks the SHA-256, extracts the zip into the Skyrim folder, and starts `skse64_loader.exe`. |

The target zips the client only when a file content changes. An unchanged build takes about 10 seconds.

The game server serves a new zip at once. Server code changes still need a server restart.

## Setup on your PC (one time)

1. Run `cmake . -DPUBLISH_CLIENT_DIST=ON` in the `build` folder.
2. Build as usual.

`INSTALL_CLIENT_DIST` still copies the client into your own Skyrim folder.

## Setup for a new tester (one time)

1. Join your Radmin VPN network.
2. Start your game server.
3. The tester opens `http://26.218.50.191:3000/client/skymp-client.zip` in a browser.
4. The tester extracts the zip into the Skyrim Special Edition folder.
5. The tester starts `skymp-update-and-play.bat` in that folder.

At the first start, the script asks for the server IP address. It then writes `Data/Platform/Plugins/skymp5-client-settings.txt` with a random profile ID. After that, the tester always starts the game with `skymp-update-and-play.bat`.

## Files

| File | Role |
|---|---|
| `cmake/publish_client_dist.cmake` | Zips the client and writes `version.txt` |
| `CMakeLists.txt` | Option `PUBLISH_CLIENT_DIST` and target `publish_client_dist` |
| `misc/rolling-release/skymp-update-and-play.ps1` | The tester updater |
| `misc/rolling-release/skymp-update-and-play.bat` | Starts the updater with Windows PowerShell |
| `skymp-client-version.txt` (tester Skyrim folder) | The installed version |

## Failure cases

| Case | Result |
|---|---|
| The game server is off | The script shows "Update failed" and starts the game with the current client. |
| A download stops early, or a new build replaces the zip during the download | The SHA-256 check fails. The script installs nothing and starts the game. |
| Skyrim runs during the install | The extract fails. Close Skyrim, then start the script again. |
| Windows locks the zip during your build | The build stops with a message. Build again after the download. |

## Security

The game server serves only the `data` folder. It blocks `/scripts/`, `.esm`, `.esp`, `.esl`, and `.bsa` files. The firewall rules `skymp TCP 3000 (Radmin)` and `skymp UDP 7777 (Radmin)` allow traffic only to the Radmin address `26.218.50.191`.
