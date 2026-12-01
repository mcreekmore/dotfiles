# dotfiles

managed by [chezmoi](https://www.chezmoi.io/)

### Windows
```pwsh
# install
irm https://win.creekmore.io | iex

# apply
$env:BW_SESSION = bw unlock --raw
chezmoi apply
```

### Linux / OSX
```bash
# install
bash <(curl -sSL https://unix.creekmore.io)

# apply
export BW_SESSION=$(bw unlock --raw)
chezmoi apply
```