# rcd-zed

```text
    ___   __                  _      __  ___                 _   __              __
   /   | / /_____  ____ ___  (_)____/  |/  /__  ____ _____ _/ | / /__  _________/ /
  / /| |/ __/ __ \/ __ `__ \/ / ___/ /|_/ / _ \/ __ `/ __ `/  |/ / _ \/ ___/ __  /
 / ___ / /_/ /_/ / / / / / / / /__/ /  / /  __/ /_/ / /_/ / /|  /  __/ /  / /_/ /
/_/  |_\__/\____/_/ /_/ /_/_/\___/_/  /_/\___/\__, /\__,_/_/ |_/\___/_/   \__,_/
                                             /____/
```

![AtomicMegaNerd](https://github.com/AtomicMegaNerd/AtomicMegaNerd/blob/main/img/RCD-AtomicMegaNerd-Beard-400.png)

AtomicMegaNerd's [Zed](https://zed.dev) configuration.

## Deployment on Nix Systems

See
[https://github.com/AtomicMegaNerd/dotfiles/blob/main/nix/zed.nix](https://github.com/AtomicMegaNerd/dotfiles/blob/main/nix/zed.nix).

You just want home-manager to clone this repo to `~/.config/zed` in a way that keeps it mutable.

## Deployment on Non-nix Systems

For non-nix system we use [mise-en-place](https://mise.jdx.dev/). Please install it before cloning
this repo.

Clone directly to `~/.config/zed`:

```sh
git clone git@github.com:AtomicMegaNerd/rcd-zed ~/.config/zed
```

Then enable mise:

```sh
mise trust .
mise install
mise setup
```

The last command will setup pre-commit on the non-nix system.
