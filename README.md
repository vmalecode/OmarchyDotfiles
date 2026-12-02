# Omarchy dotfiles

Managed with [chezmoi](https://chezmoi.io).

## Workflow

Edit configs, then:

```sh
chezmoi cd
chezmoi re-add
git add, commit, push
```

## Night light

Night light turns on at sunset and off at sunrise in Seattle. `~/.local/bin/nightlight-sunset` calculates the day's times and writes them to `hyprsunset.conf`; a systemd user timer runs it daily at 4 AM and at login.
