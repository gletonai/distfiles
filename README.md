# distfiles

Public release archives used by packages in the `bakusaiga` Gentoo overlay.

Archives are published as release assets, one tag per
`<project>-<version>` or `<project>-<version>-<kind>`. The hashes pinned in the
corresponding ebuild's `Manifest` are the ones listed here.

## Checksums

`SHA512SUMS` and `BLAKE2BSUMS` cover every asset in this repository. Each
release also ships a `<asset>.sha512` next to the archive.

Verify a directory of downloads with:

```sh
sha512sum -c SHA512SUMS
b2sum -c BLAKE2BSUMS
```

## gravbattle

- `gravbattle-0.1.0.tar.gz` — source archive from the private upstream
  repository at commit `25cd9fd990f9507c6374770e5da6466ba1605de9`.

## Go dependency bundles

Pre-populated `GOMODCACHE` archives (`go-mod/cache` only) for packages that
cannot use the deprecated `EGO_SUM` mechanism.

- `OpenLinkHub-0.9.5-deps.tar.xz` — OpenLinkHub 0.9.5
- `crush-0.105.0-deps.tar.xz` — crush 0.105.0
