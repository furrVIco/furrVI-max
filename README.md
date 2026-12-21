# furrVI-max

**FurrVI MAX** packaged for the FurrVI launcher.

The launcher downloads the latest release and sets everything up by itself: pick **MAX** on the launcher's home page and press Download, then Play.

Each release holds:
- `furrVI-max-<version>.zip`: `bin\darner.exe` and NVIDIA Streamline / DLSS (redistributed under NVIDIA's licences).

No game files are included. Darner runs your own copy of the game.

## MAX renderer profile

Built in since **v1.0.1**: `DARNER_SEND_BESIDE=1`, `DARNER_SWEEP_OFF_THREAD=1` and `DARNER_PREPARE_HEAP_REFRESH=1` are on when Darner starts with `play`. The saved settings file or a `--set DARNER_<NAME>=0` argument turns each one off for comparison or troubleshooting.

`max-renderer-profile.patch` is the change itself, against the [v1.0.0 source archive](https://github.com/furrVIco/furrVI-max/releases/download/v1.0.0/furrVI-max-v1.0.0-source.zip). The source archives of v1.0.1 and later already hold it. To build one, run this in the extracted source, in a Visual Studio Developer PowerShell:

```powershell
cargo build --release --locked -p darner
```
