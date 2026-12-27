# Third-party notices

## Magnolia

Nola is derived from [Magnolia](https://github.com/magnolia-org/magnolia), a
desktop media client maintained by chair and its contributors. Magnolia's
upstream README offers its code under MIT or GPL-3.0. Nola uses the GPL-3.0
option for Magnolia-derived code in the combined Nola application.

The upstream MIT license text identifies its copyright notice as
Copyright (c) 2026 chair. The upstream license texts are retained in
[LICENSE-MIT](LICENSE-MIT) and [LICENSE-GPL](LICENSE-GPL). The full GPL-3.0
terms for Nola are in the repository-root [LICENSE](../LICENSE).

## Soia and mpv runtime

Nola uses `soia_utils` for mpv video embedding. The [Soia project](https://github.com/FengZeng/soia)
is licensed under GPL-3.0-only. The bundled runtime is obtained from
[FengZeng/mpv](https://github.com/FengZeng/mpv), whose release builds include
`soia_utils`; Nola currently pins `v0.41.0-r20` in
[`runtime_libs_release_config.env`](../scripts/runtime_libs_release_config.env).
The runtime project is GPL-3.0. The Nola application is distributed under
GPL-3.0-only; see the root [LICENSE](../LICENSE).
