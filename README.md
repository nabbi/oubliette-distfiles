# oubliette-distfiles

Patches that ebuilds in the [oubliette overlay](https://github.com/nabbi/oubliette-overlay)
download when a USE flag asks for them. They are too large for an ebuild's `files/` directory, or
optional enough that they should not ship to every host.

[oubliette-patches](https://github.com/nabbi/oubliette-patches) is the other kind: Portage user
patches, applied to every build of a package.

## Layout

`<category>/<package>/<name>.patch`, one file per feature. An ebuild pins a commit of this repository
in `SRC_URI`:

```
https://raw.githubusercontent.com/nabbi/oubliette-distfiles/<commit>/<category>/<package>/<name>.patch
```

A patch that changes gets a new commit here; the ebuild then takes the new commit and a new distfile
name, and its Manifest is regenerated. Commits are never rewritten: an ebuild somewhere may still
point at them.

## Patches

| Patch | USE flag | What it does | License |
| --- | --- | --- | --- |
| `www-misc/zoneminder/neolink.patch` | `www-misc/zoneminder[neolink]` | `neolink://` Source Paths for Reolink cameras that only speak Baichuan (TCP 9000; no RTSP or ONVIF). ZoneMinder runs one [neolink](https://github.com/calebdame/neolink-hub) per such monitor on loopback and reads its RTSP stream, whenever neolink is installed where ZoneMinder looks for it (`ZM_PATH_NEOLINK`, by default `/usr/bin/neolink`). The user guide section in the patch says which neolink build is recommended and why. Not in upstream ZoneMinder. | GPL-2, as ZoneMinder |

Each patch says in its header which upstream commits it was made against and applies to.
