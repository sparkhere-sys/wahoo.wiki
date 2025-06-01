# install()

a function in wahoo's `main.py`.

here's what it does:

- **Downloads** a package from the AUR (with git)
- **Builds** the package
- and then **installs** it. (with makepkg -si, but the user can make the function stop at building the package.)

## Details

first, `install()` checks if internet is available. if it is, then it continues. otherwise, it calls a `sys.exit(1)` which exits with code 1.

### Arguments
#### `pkg`
the package to be installed.
#### `source` (default: `https://aur.archlinux.org`)
defines a source for wahoo to install from.
#### `build` (default: `True`)
if false, then wahoo will stop after downloading. (meaning: it won't start the building process or install process)

### Flow
it defines two variables:
- **wahooroot** (`Path.home() / ".wahoo" / "source"`)
- and **sourcedir** (`wahooroot / pkg`)

after that, it runs `git clone {source}/{pkg}.git` (meaning: downloads the git repo from the source. the git repo's name must be identical to the package name, otherwise git will throw an error)

if `build` is set to `True`, then it will attempt to build and install the downloaded package. it prompts you if you want to build the package without installing, then runs `makepkg`.

## Notes
- if the source directory for the package already exists, it'll skip the download process.
- error handling is wrapped inside `run()`. see its wiki page for details on that.