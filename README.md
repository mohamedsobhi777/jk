# jk

A small CLI for managing Jupyter kernels backed by [uv](https://github.com/astral-sh/uv) virtualenvs.

It replaces the usual routine of creating a venv, installing `ipykernel`, registering the
kernel, and fixing missing `pip` with a single command.

## Requirements

- Python 3.8+ (standard library only)
- `uv` on your `PATH`

## Install

```bash
git clone https://github.com/mohamedsobhi777/jk.git
ln -s "$PWD/jk/jk" ~/.local/bin/jk   # any directory on your PATH
```

## Usage

```bash
jk add [PATH] [-n NAME] [-d DISPLAY] [--python VER] [--force] [PKG ...]
jk ls
jk pip NAME ARGS...
jk rm NAME [NAME ...]
jk prune [-y]
```

| Command | What it does |
| --- | --- |
| `jk add` | Creates `PATH/.venv` with `uv venv --seed` if it does not exist, installs `ipykernel` and any extra packages, makes sure `pip` is present (so `%pip` works in notebooks), and registers the kernel. `PATH` defaults to the current directory and can also point straight at an existing venv. |
| `jk ls` | Lists user kernels, their Python, and marks kernels whose interpreter no longer exists. |
| `jk pip` | Runs `uv pip ...` against a kernel's interpreter, e.g. `jk pip myproj install torch`. |
| `jk rm` | Unregisters kernels. The venv is not touched. |
| `jk prune` | Unregisters every kernel whose interpreter is missing (asks first unless `-y`). |

### Examples

```bash
cd ~/projects/rl-course
jk add                                  # kernel "rl-course", shown as "Python (rl-course)"
jk add --python 3.11 gymnasium torch    # pick a Python version and install packages
jk add ~/old/project/.venv -n old -d "Old project"
jk pip rl-course install matplotlib
jk prune
```

### Defaults

- **Kernel name:** the project directory name, lowercased, with unsafe characters replaced by `-`.
- **Display name:** `Python (<name>)`.
- **Location:** kernels go in `~/.local/share/jupyter/kernels` (or `$JUPYTER_DATA_DIR/kernels`).
- **Name clashes:** `jk add` refuses to overwrite a same-named kernel that points at a different interpreter unless you pass `--force`.
