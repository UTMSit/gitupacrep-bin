# gitupacrep-bin — prebuilt binary packages for comrun7/upac

Prebuilt counterparts of packages in
[UTMSit/gitupacrep](https://github.com/UTMSit/gitupacrep) (the source
repository). Used by `upac -b` / `upac --binary`: when a matching
binary package exists (same name, version, revision), upac downloads
and extracts it instead of compiling from source. Everything else
falls back to the normal source build, per package.

## Layout

Mirrors the source repository:

```
<category>/<name>.build                          # recipe (copied from gitupacrep)
<category>/<name>-<version>-r<revision>.tar.xz   # prebuilt install tree
```

- The tarball contains install-tree paths relative to `/`
  (`usr/lib64/...`, `usr/bin/...`, ...), owned by root:root.
- Filenames are constructed by upac from the recipe fields; they must
  match exactly.
- Keep each tarball under GitHub's 100 MB per-file limit (compress
  with xz; check large packages before committing).
- Build binaries with the distro baseline flags (`-march=x86-64`),
  never host-tuned (`-march=native`/`znver*`): binpkgs run on user
  machines, not the build host.

## Creating a binpkg

`tools/mkbinpkg.sh` (run inside comrun7, where the package is
installed, or on the build host with a staging tree):

```
# package already installed via upac (uses /var/lib/upac/files/<name>):
tools/mkbinpkg.sh <category>/<name>

# from a DESTDIR staging tree instead:
tools/mkbinpkg.sh <category>/<name> <staging-dir>
```

Environment: `BINREPO` = path to a local gitupacrep-bin checkout
(default `~/gitupacrep-bin`), `SRCREPO` = source repo checkout
(default `/var/cache/upac/repo`).

The script copies the source recipe into the binrepo, reads
VERSION/REVISION from it, and writes the tarball next to it. Review
the diff, then commit and push.

## Notes

- Unsigned for now, like source recipes.
- The source repo remains authoritative for DEPENDS/versioning;
  binrepo recipes are copies — bump both together.
- `upac -u` refreshes this repo only when called as `upac -b -u`;
  otherwise the checkout at `upac -b <pkg>` time is used as-is.
