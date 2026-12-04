# furrVI-max

**FurrVI MAX** packaged for the FurrVI launcher.

The launcher downloads the latest release and sets everything up by itself: pick **MAX** on the launcher's home page and press Download, then Play.

Each release holds:
- `furrVI-max-<version>.zip`: `bin\darner.exe` and NVIDIA Streamline / DLSS (redistributed under NVIDIA's licences).

No game files are included. Darner runs your own copy of the game.

## MAX renderer profile

The MAX source patch enables `DARNER_SEND_BESIDE=1`, `DARNER_SWEEP_OFF_THREAD=1`, and `DARNER_PREPARE_HEAP_REFRESH=1` when starting Darner with `play`. It also includes the heap refresh implementation that the v1.0.0 executable lacks. The saved settings file or a `--set DARNER_<NAME>=0` argument can disable each default for comparison or troubleshooting.

To build the updated engine, extract the [MAX v1.0.0 source archive](https://github.com/furrVIco/furrVI-max/releases/download/v1.0.0/furrVI-max-v1.0.0-source.zip). Open a Visual Studio Developer PowerShell in the extracted source directory and run these commands with the path to your checkout of this repository.

```powershell
git apply --check C:/path/to/furrVI-max/max-renderer-profile.patch
git apply C:/path/to/furrVI-max/max-renderer-profile.patch
cargo build --release --locked -p darner
```

The result is `target/release/darner.exe`. With MAX closed, back up `max/bin/darner.exe` in your FurrVI builds folder and copy in the rebuilt executable. Restoring the backup rolls back the change. Launcher downloads still follow the published MAX release assets.
