# Roadmap

Open items, not yet scheduled.

- `img:minify`: progress indicator / ETA for large batches.
- `img:minify`: per-file before/after results table.
- `--exclude` only filters `img:resize`; `img:minify` ignores it (inconsistent).
- `html:validate` does not set a non-zero exit code when lint errors are found.
- 4.1: replace the imagemin + bin-build stack (gifsicle, mozjpeg, pngquant-bin, zopflipng-bin) with sharp + svgo. This removes the unpatched `decompress` advisories, the native postinstall builds and the issue described in [troubleshooting-install.md](troubleshooting-install.md).
