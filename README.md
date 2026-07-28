# rcd-zed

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
