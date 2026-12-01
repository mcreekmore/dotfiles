# Windows Setup

## Setup

```powershell
# in admin powershell
Set-ExecutionPolicy unrestricted
./setup.ps1
```

## Manually install

- [MSI Afterburner](https://www.msi.com/Landing/afterburner/graphics-cards)
- [Jagex Launcher](https://www.runescape.com/launcher)

## Game saves backup

```powershell
./Backup-AppDataLocal.ps1                                    # defaults: -SourceDrive E: -Username matt
./Backup-AppDataLocal.ps1 -SourceDrive F: -Username someone   # different drive/user
```

## wsl

### Export current image

```powershell
wsl --export (distribution) (filename.tar)
```

### Import image

```powershell
wsl --import ubuntu C:\wsl .\ubuntu.tar
wsl --set-default ubuntu
```

To configure default user go into the wsl instance and make the following change

```conf
# in /etc/wsl.conf
[user]
default=matt
```

Then terminate wsl

```powershell
 wsl --terminate ubuntu
```

## Wezterm config

```powershell
git clone https://github.com/mcreekmore/.dotfiles.git C:\Users\matt\.config\wezterm\
cd C:\Users\matt\.config\wezterm\
mklink .\wezterm.lua .config\wezterm\wezterm.lua
```

## Bitwarden (chezmoi secrets)

Templates like `code/infrastructure/terraform/private_.envrc.tmpl` read secrets with `bitwardenFields`. If `chezmoi diff`/`apply` asks for the master password several times and then fails with `bw.exe get item ...: exit status 1`, unlock once so bw and chezmoi share one session:

```powershell
$env:BW_SESSION = bw unlock --raw
chezmoi diff
```

chezmoi hides bw's real error. To see it without printing the secret:

```powershell
bw get item proxmox | Out-Null
```

- `More than one result was found`: another item matches the name. Rename one, or use the item ID in the template.
- `Not found.`: the item name in the template doesn't match Bitwarden.
- `map has no entry for key "X"`: the item exists, but it has no custom field named `X` (names are case-sensitive).
