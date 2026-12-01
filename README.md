# dotfiles

managed by [chezmoi](https://www.chezmoi.io/)

### Windows
```
irm https://win.creekmore.io | iex
```

### Linux / OSX
```bash
bash <(curl -sSL https://unix.creekmore.io)
```
### Apply
```powershell
$env:BW_SESSION = bw unlock --raw
chezmoi apply
```
```bash
export BW_SESSION=$(bw unlock --raw)
chezmoi apply
```
