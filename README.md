<div align="center">

# Niri Dots

**Arch Linux** · [Niri](https://github.com/YaLTeR/niri) · [iNiR](https://github.com/snowarch/iNiR) · Alacritty

Снапшот рабочего стола — один конфиг, без чужих waybar/minimal-стеков.

[![Niri](https://img.shields.io/badge/Niri-26.04-5E9FD6?style=flat-square)](https://github.com/YaLTeR/niri)
[![Shell](https://img.shields.io/badge/iNiR-2.30-8B5CF6?style=flat-square)](https://github.com/snowarch/iNiR)
[![Terminal](https://img.shields.io/badge/Terminal-Alacritty-F46D01?style=flat-square)](https://alacritty.org/)
[![Distro](https://img.shields.io/badge/Arch-Linux-1793D1?style=flat-square&logo=archlinux&logoColor=white)](https://archlinux.org/)

Пример железа: **ноутбук eDP + внешний HDMI 27″** · `2880×1800@120` + `2560×1440@120`

</div>

---

## What’s in this snapshot

| Surface | Default in this export |
|---------|------------------------|
| Launcher | iNiR **all-apps grid** (Launchpad-style), unused apps folded into an **Unused** section |
| Settings | **Overlay mode** on the pointer output (dual-monitor aware) |
| Bar / dock | Islands bar + island dock |
| Shell unit | `systemd/inir.service` with `ExecStartPre=… cleanup-helpers` (no swayidle pile-up after restart) |
| Outputs | Autogen `90-user-extra.kdl` — example layout is eDP left, HDMI right |

iNiR itself is **not** vendored here. Install `inir` / `qs` separately (AUR or a git checkout), then apply this repo.

Оформление (тема samurai / aurora, обои, matugen-шаблоны, kdeglobals, Papirus) ставится вместе с `./install.sh`: обои кладутся в `~/.local/share/niri-dots/wallpapers/default.png`, пути прописываются в `inir` config, затем по возможности выполняется `inir theme apply all`.

---

## Quick start

```bash
git clone git@github.com:putniikiis/dotfiles.git
cd dotfiles
chmod +x install.sh
./install.sh
```

Скрипт ставит пакеты из `packages.txt`, копирует конфиги в `~/.config`, подставляет `$HOME` и **генерирует мониторы под текущее железо**. Бэкапы: `~/.local/state/niri-dots/backups/`.

После установки — сессия **Niri**. Если iNiR ещё не в `PATH`:

```bash
./install.sh --configs
```

---

## Installer

`install.sh` рассчитан на **чужое устройство**: не копирует слепо `eDP`/`HDMI` из примера, а читает DRM и собирает `90-user-extra.kdl`.

| Команда | Назначение |
|---------|------------|
| `./install.sh` | Полная установка (пакеты + конфиги + systemd) |
| `./install.sh --packages` | Только `pacman` из `packages.txt` |
| `./install.sh --configs` | Только конфиги + автодетект мониторов |
| `./install.sh --fix-outputs` | Пересобрать выходы после смены мониторов |
| `./install.sh --detect-only` | Показать JSON детекта (без записи) |
| `./install.sh --validate` | Проверить `niri validate` |

### Что делает автоматически

1. **Детект выходов** — `/sys/class/drm` + `edid-decode` (если есть): connector, режим, scale, позиция слева направо.
2. **Scale** — по PPI из EDID; для ноутбуков 2.8K без EDID size — ~1.5; для обычного QHD/FHD — 1.
3. **Пути** — все `/home/<кто-то>/…` в конфигах заменяются на `$HOME` текущего пользователя.
4. **Validate + fix** — `niri validate`; при ошибке снижает scale до 1, затем минимальный stub на `eDP-1`.
5. **Опционально** — `arzopa-picture-balance` и Muslim Reminder подключаются только если бинарники уже есть.
6. **Обои** — абсолютные пути к несуществующим файлам в `inir` config очищаются.
7. **systemd** — ставит `inir.service` (и plugins unit); unit чистит orphan `swayidle` / keyboard daemon перед стартом.

Переменная окружения:

```bash
NIRI_KB_LAYOUT=us ./install.sh --fix-outputs   # по умолчанию us,ru
```

Не запускай от root. `sudo` нужен только для `pacman`.

---

## Example dual-monitor layout

Файл `configs/niri/config.d/90-user-extra.kdl` — **пример**. На другой машине его **перепишет** `./install.sh --fix-outputs`.

| Output | Role | Mode (example) |
|--------|------|----------------|
| `eDP-1` | Laptop 14″, focus at startup | `2880×1800@120`, scale `1.6` |
| `HDMI-A-1` | External 27″ to the right | `2560×1440@120`, scale `1` |

Logical layout: laptop at `x=0`, external at `x=1800`.

---

## Preview

| Desktop | Overview |
|:-------:|:--------:|
| ![Desktop](media/screenshots/01-desktop-arzopa.png) | ![Overview](media/screenshots/03-overview.png) |
| *Стол (HDMI)* | *Niri overview* |

| Launcher | Control panel |
|:--------:|:-------------:|
| ![Launcher](media/screenshots/04-launcher.png) | ![Control panel](media/screenshots/07-control-panel.png) |
| *iNiR Launchpad / apps* | *Быстрые настройки* |

| Settings | Terminal |
|:--------:|:--------:|
| ![Settings](media/screenshots/05-settings-inir.png) | ![Terminal](media/screenshots/06-terminal-kitty.png) |
| *iNiR settings overlay* | *Kitty + fish + fastfetch* |

<p align="center">
  <img src="media/screenshots/02-desktop-laptop.png" alt="Laptop eDP" width="720" />
  <br />
  <sub>Ноутбук · eDP · пустой workspace</sub>
</p>

---

## Stack

| Layer | Choice |
|-------|--------|
| Compositor | **Niri** 26.04 |
| Desktop shell | **iNiR** 2.30 (Quickshell) |
| Launcher | All-apps grid + AppUsage unused section |
| Settings | Overlay on pointer screen |
| Terminal | **Kitty** |
| Shell | fish + Starship |
| Icons | Papirus-Dark |
| Pointer theme | capitaine-cursors-light |
| Portals | xdg-desktop-portal-gnome (ScreenCast) + gtk |
| Plugins host | `quickshell/inir-plugins` |

---

## Keybindings

`Mod` = Super/Win. Полный список в сессии: **Mod+/** (iNiR cheatsheet).  
База: `configs/niri/config.d/70-binds.kdl`. Личное / железо: `90-user-extra.kdl` (генерируется установщиком).

### Applications

| Keys | Action |
|------|--------|
| `Mod+T` / `Mod+Return` | Terminal (Kitty via `inir terminal`) |
| `Super+W` | Browser |
| `Super+E` | Files (Nautilus) |
| `Mod+Space` | iNiR Launchpad / overview |
| `Mod+Alt+C` | Clipboard history |
| `Mod+Tab` / `Mod+O` | Niri overview |

### Shell & UI

| Keys | Action |
|------|--------|
| `Mod+Shift+,` | iNiR settings (overlay) |
| `Mod+Ctrl+P` | Plugins page |
| `Mod+P` / `XF86Display` | Displays page |
| `XF86TouchpadToggle` | Touchpad settings |
| `Mod+/` | Cheatsheet |
| `Mod+Alt+V` | Clipboard history |
| `Super+G` | Overlay tools |
| `Ctrl+Alt+T` | Wallpaper picker |
| `Mod+Shift+W` | Cycle panel family |

### Windows & workspaces

| Keys | Action |
|------|--------|
| `Mod+Q` | Close window |
| `Mod+F` | Maximize column |
| `Mod+Shift+F` | Fullscreen |
| `Mod+V` | Toggle floating |
| `Mod+1` … `Mod+9` | Focus workspace |

### Capture & media

| Keys | Action |
|------|--------|
| `Mod+Shift+S` / `Ctrl+Shift+S` | Region screenshot menu |
| `Mod+Shift+X` | Region OCR |
| `Mod+Alt+R` | Record with sound |
| `Print` / `Ctrl+Print` / `Alt+Print` | Screen / output / window |

### Session

| Keys | Action |
|------|--------|
| `Mod+L` | Lock |
| `Mod+Shift+Q` / `Ctrl+Alt+Delete` | Session menu |
| `Mod+Ctrl+O` | Quran Reminder (если установлен) |

---

## Layout

```text
dotfiles/
├── install.sh                 # установщик + адаптация под устройство
├── packages.txt               # pacman-зависимости
├── scripts/
│   └── detect-outputs.py      # DRM/EDID → Niri output blocks
├── configs/
│   ├── inir/config.json       # Launchpad, overlay settings, bar/dock
│   ├── niri/config.d/         # binds, startup, 90-user-extra (+ .example)
│   ├── alacritty/ fish/ …     # terminal & shell
│   └── angelos/               # legacy companion settings (optional)
├── quickshell/inir-plugins/   # host плагинов
├── systemd/                   # inir (+ cleanup-helpers) · inir-plugins
├── bin/                       # вспомогательные скрипты
└── media/screenshots/         # превью
```

---

## Notes

- После смены мониторов: `./install.sh --fix-outputs`.
- Не запускай upstream `setup` из чужого клона iNiR поверх этого снапшота.
- Нужен установленный `inir` ≥ 2.30 с командой `inir cleanup-helpers` (есть в свежих unit’ах).
- Экспорт снимка: `2026-12-01` · niri `26.04` · iNiR `2.30`.
