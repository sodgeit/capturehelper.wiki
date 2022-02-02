## List of Launch Parameters

OBS Studio supports the following launch parameters for automation and portable use

| Parameter                | Description |
| ----------------------- | ----------- |
| `--help`, `-h`          | Get list of available parameters. |
| `--version`, `-v`       | Get OBS version.* |
| `--startstreaming`      | Automatically start streaming. |
| `--startrecording`      | Automatically start recording. |
| `--startvirtualcam`      | Automatically start virtual camera. |
| `--startreplaybuffer`   | Automatically start Replay Buffer. |
| `--collection "name"` | Start with given scene collection. |
| `--profile "name"`    | Start with given profile. |
| `--scene "name"`      | Start with given scene. |
| `--custom-vbitrate <int>`  | Set specific video-bitrate. |
| `--custom-abitrate <int>`  | Set specific audio-bitrate. |
| `--custom-stream-server <string>`  | Override the server for streaming. |
| `--custom-stream-key <string>`     | Override the key for streaming. |
| `--studio-mode`         | Start with Studio Mode active. |
| `--minimize-to-tray`    | Start minimized to system tray. |
| `--hide-trayicon`    | Do not show the system trayicon. |
| `--close-after-streaming`    | Close the program after streaming. |
| `--portable`, `-p`      | Use portable mode. |
| `--multi`, `-m`         | Don't warn when launching multiple instances. |
| `--always-on-top`       | Start in 'always on top' mode. |
| `--verbose`             | Make log more verbose. |
| `--unfiltered_log`      | Disable log filter (do not suppress repeated lines). |
| `--disable-updater`     | Disable built-in updater (Windows/macOS only). |
| `--allow-opengl`        | Allow OpenGL renderer on Windows. |
| `--disable-missing-files-check` | Disable missing file check dialog on startup. |
| `--disable-logfile` | Disable writing of logfile. |
| `--disable-profilerfile` | Disable writing of profilerfile. |

\* = Not available on Windows