# Setup/Installation Instructions

> The installer name has been changed a bit, so starting from version `0.4.2` and above, it will be the changed one.

Download the installer (the executable, which is now the `MikuMikuApp-v0.4.2-Win64-Installer.exe`).

1. Once you finish downloading the installer, simply open it, then finish the setup provided by the setup wizard.
2. That's it :)

# Dev Setup

If you wish to download the project itself *uncompiled*, there won't be that much of an issue! As of version `0.4.2` and above, I've included tools for building the app yourself. Just refer to the `tools/` directory that is in the root directory, as I placed the `build_app.py` script there. Just read the comments, as I described how to use it. Simply run that script, to build the app, which includes the installer as well by default.
Don't forget to use `uv` for your package manager instead of `pip`, as it will make this process easier!

**Requirements**

- `uv`: Have it installed globally.
- (Optional) `pip`: Won't hurt having two package managers.

If you know how to use `uv`, then just setup the project as prescribed with `uv`'s commands. Usually, you'd be doing:

```bash
uv sync --dev
```

Adding the `--dev` flag makes it so that you'll also download the dev dependencies, since you'll need them if you plan to build the app yourself.