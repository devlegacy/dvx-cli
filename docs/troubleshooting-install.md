# Troubleshooting: `pnpm install` en macOS (Apple Silicon)

## Síntoma

`pnpm install` (o `pnpm i`) falla en el postinstall de `mozjpeg@8.0.0`:

```
mozjpeg pre-build test failed
compiling from source
...
md5.c:124:10: error: unknown type name 'context'
...
make: *** [Makefile:934: all] Error 2
ERR_PNPM_EXECUTOR_LIFECYCLE_SCRIPT_FAILED
```

El `pre-build test` falla porque el binario vendorizado (`vendor/cjpeg`) es **x86_64** y este Mac es **arm64** (`spawn Unknown system error -86`). Por eso el paquete intenta compilar desde fuente, y ahí aparecen los dos problemas de abajo.

## Causa 1: C23 en `configure` (error de `md5.c`)

`mozjpeg` se compila con `autoreconf -fiv`, que usa el autoconf de Homebrew (2.73). Ese autoconf regenera `configure` y añade `-std=gnu23` a `CC`. Con C23, `md5.c` (código K&R antiguo) no compila.

Solución: desactivar la sonda de C23 al instalar.

```sh
ac_cv_prog_cc_c23=no pnpm install
```

Nota: poner `CC="cc -std=gnu17"` **no** funciona, porque autoconf añade `-std=gnu23` después y gana el último.

## Causa 2: symlink roto de libpng

`node_modules/mozjpeg/lib/install.js` fuerza en macOS:

```
libpng_LIBS='/usr/local/lib/libpng16.a -lz'
```

`/usr/local/lib/libpng16.a` es un symlink antiguo (2023, propiedad de root) que apuntaba a `/opt/homebrew/Cellar/libpng/1.6.40/...`. Tras un `brew upgrade` de libpng, ese archivo ya no existe y el symlink queda roto.

Solución (requiere sudo):

```sh
sudo ln -sf /opt/homebrew/lib/libpng16.a /usr/local/lib/libpng16.a
```

Si vuelve a fallar tras otro `brew upgrade libpng`, repite el comando. Para comprobar el destino:

```sh
ls -l /usr/local/lib/libpng16.a && test -e /usr/local/lib/libpng16.a && echo OK
```

## Procedimiento completo

```sh
sudo ln -sf /opt/homebrew/lib/libpng16.a /usr/local/lib/libpng16.a
ac_cv_prog_cc_c23=no pnpm install
```

Para no escribir el flag cada vez, se puede añadir a `~/.zshrc`:

```sh
export ac_cv_prog_cc_c23=no
```

Esto solo desactiva la sonda de C23 de autoconf, así que el efecto sobre otros `configure` es pequeño.

## Notas

- Ambas causas aparecen tras actualizaciones de Homebrew (autoconf y libpng), no tras cambios en el repo.
- `mozjpeg` solo lo usa `imagemin-mozjpeg`; si algún día se quita, se puede eliminar de `allowBuilds` en `pnpm-workspace.yaml` para evitar el postinstall.
