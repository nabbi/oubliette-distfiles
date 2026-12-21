# oubliette-distfiles

Files that ebuilds in the [oubliette overlay](https://github.com/nabbi/oubliette-overlay)
download: patches that a USE flag asks for, too large for an ebuild's `files/` directory or optional
enough that they should not ship to every host, and dependency tarballs (npm packages, Go modules without a golang-dist fork, and Rust crates where listing each
one in the ebuild would run to hundreds of `SRC_URI` entries).

[oubliette-patches](https://github.com/nabbi/oubliette-patches) is the other kind: Portage user
patches, applied to every build of a package.

## Layout

`<category>/<package>/<name>.patch`, one file per feature, and
`<category>/<package>/<package>-<version>-{deps,vendor,crates}.tar.xz`, one per packaged version. An ebuild pins a
commit of this repository in `SRC_URI`:

```
https://raw.githubusercontent.com/nabbi/oubliette-distfiles/<commit>/<category>/<package>/<file>
```

A file that changes gets a new commit here; the ebuild then takes the new commit and a new distfile
name, and its Manifest is regenerated. Commits are never rewritten: an ebuild somewhere may still
point at them.


Each patch says in its header which upstream commits it was made against and applies to.

## npm dependency tarballs

| Tarball | Ebuild | What it holds |
| --- | --- | --- |
| `dev-util/pi-coding-agent/pi-coding-agent-<version>-deps.tar.xz` | `dev-util/pi-coding-agent` | `node_modules` and `package-lock.json` of `@earendil-works/pi-coding-agent`: production dependencies only, installed with `--ignore-scripts`. Their licenses are those of the npm packages inside, which the ebuild's `LICENSE` lists. |

The overlay's `scripts/npm-dist-deps <category>/<package> <npm-name> <version>` writes them here. A
new version gets a new file; old ones stay for the ebuilds that pin them.

## Go vendor tarballs

| Tarball | Ebuild | What it holds |
| --- | --- | --- |
| `media-video/go2rtc/go2rtc-<version>-vendor.tar.xz` | `media-video/go2rtc` | `go mod vendor` of the upstream tag, as `<package>-<version>/vendor`, so it unpacks into the ebuild's `S`. Their licenses are listed in the ebuild's `LICENSE`. |

The overlay's `scripts/go-dist-vendor <category>/<package> <owner/repo> <tag>` writes them here. Go packages
that have a golang-dist fork (`scripts/golang-dist-deps`) get their deps tarball from the fork's releases instead.

## Crate tarballs

| Tarball | Ebuild | What it holds |
| --- | --- | --- |
| `sys-apps/nono/nono-<version>-crates.tar.xz` | `sys-apps/nono` | the crates of `Cargo.lock` under `cargo_home/gentoo`, as `cargo.eclass` unpacks them. Their licenses are listed in the ebuild's `LICENSE`. |

Made with `pycargoebuild --write-crate-tarball --crate-tarball-path <here> -i <ebuild> <source>/<member crate>`,
which also fills the ebuild's crate `LICENSE+=`.
