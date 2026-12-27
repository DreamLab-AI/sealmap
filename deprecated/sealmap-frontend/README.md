# sealmap-frontend (deprecated)

This crate was renamed to [`sealmap-extract`](https://crates.io/crates/sealmap-extract)
in sealmap 0.2.0. This crate only re-exports `sealmap-extract` so existing
builds keep working: 0.1.1 re-exports the 0.2 line, and 0.2.0 re-exports the
0.4 line so that nothing still requires the old one.

Replace the dependency:

```toml
[dependencies]
sealmap-extract = "0.4"
```

and the import paths (`sealmap_frontend::` becomes `sealmap_extract::`).

Licensed under either of MIT or Apache-2.0, at your option.
Source: <https://github.com/DreamLab-AI/sealmap>.
