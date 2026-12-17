# My custom dotfiles

## TODO

- migrate from rofi to quickshell
- reorder scripts into /scripts folder

## Installazione Arch Linux

Settings per la mia installazione di arch linux

### Partitions

BRTFS, use compression. Encryption: LVM on LUKS
BRTFS snapshots: Snapper (better fo BRTFS)

### Swap

Swap on zram? yes
algorithm: zstd

### Bootloader

Limine

### Profile

Desktop -> hyprland
drivers -> you know

### Applications

Pipewire, sddm

## Postinstall

```bash
sudo pacman -Syu git stow zsh fzf eza zoxide quickshell neovim base-devel figlet nodejs npm
yay -S oh-my-posh
```

zsh default shell, relog

```bash
chsh -s $(which zsh)
```

yay:

```bash
git clone https://aur.archlinux.org/yay.git
cd yay
makepkg -si
```

pacman animation

```bash
#!/bin/bash
sudo sed -i 's/^#Color/Color/' /etc/pacman.conf
grep -qxF 'ILoveCandy' /etc/pacman.conf || sudo sed -i '/^Color/a ILoveCandy' /etc/pacman.conf
```

# Inizializzazione

```bash
systemctl --user enable --now hyprpolkitagent.service
```

# Clipboard manager

```
sudo pacman -S clipse wl-clipboard
```

#SDDM
Per installare un tema di sddm:
Verifica che tutte le dipendenze siano rispettate

```bash
pacman -Syu qt6-svg qt6-declarative qt5-quickcontrols2
```

Installa il tema

# Grub

1. clone this repo or downkload the .zip

```bash
git clone https://github.com/mino29/tokyo-night-grub.git
```

2. Change directory

```
cd tokyo-night-grub
```

3. copy the whole tokyo-night directory grub themes

```bash
sudo cp -r tokyo-night /boot/grub/themes
```

4. edit grub file

```
sudo vim /etc/default/grub
```

change `#GRUB_THEME=` to `GRUB_THEME="/boot/grub/themes/tokyo-night/theme.txt"` 5. use magic and reboot

run this command

```
sudo grub-mkconfig -o /boot/grub/grub.cfg
```

then reboot and voila
