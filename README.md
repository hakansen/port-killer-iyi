# Port Killer (iyi)

**English** · [Türkçe](README.tr.md)

[Softviser](https://softviser.com.tr)'s [Port Killer](https://github.com/softviser/port-killer), written again in the [iyi](https://iyi.dev) programming language with the [kilim](https://github.com/Tuntii/kilim) GUI framework. A small Windows tray app that shows which program listens on which port, and ends stuck development servers with one click.

The original is written in C# and speaks 34 languages; this one is in Turkish. It is a single file of 2.5 MB that needs nothing else installed.

| Light | Dark |
|---|---|
| ![Port Killer in iyi, light](docs/main-light.png) | ![Port Killer in iyi, dark](docs/main-dark.png) |

## Download

`PortKiller.exe` is on the [Releases](https://github.com/hakansen/port-killer-iyi/releases/latest) page, for 64-bit Windows 10 and 11. There is no installer: run it, and its icon appears beside the clock.

The program is not code-signed, so SmartScreen may warn you the first time: **More info > Run anyway**. Windows 11 with Smart App Control turned on blocks it. To check the download against `SHA256SUMS.txt`:

```powershell
Get-FileHash .\PortKiller.exe
```

## Build

You need Windows 10 or 11, [iyi](https://iyi.dev) 0.22.0 and the Visual C++ build tools.

```powershell
git clone https://github.com/hakansen/port-killer-iyi
cd port-killer-iyi
iyi build --release port_killer.iyi -o PortKiller.exe
.\PortKiller.exe --show
```

Without `--show` it starts in the tray. Closing the window leaves it there; "Çıkış" in the tray menu ends it.

## What it does

- Lists listening TCP ports with the kind of program behind each, development tools first. A press on a heading sorts, dragging its edge resizes the column.
- ✕ or Delete ends a program. It asks first for anything that is not a development tool. "Tümünü öldür" in the right-click menu ends all programs of that kind.
- When Windows wants an administrator for it, as for a service, it offers to go on through Windows' own prompt. The app itself never runs as administrator.
- Looks for changes every 3 seconds and tells you about new ports.
- Search by port, name, PID or address. F5 refreshes, Ctrl+F goes to the search.
- "Windows ile başlat" in the tray menu starts it with Windows. It is off until you tick it.
- Keeps itself up to date: every 4 hours it looks for a new [release](https://github.com/hakansen/port-killer-iyi/releases/latest) here, checks the download's SHA-256 and changes over while its window is closed. "Otomatik güncelle" in the tray menu turns that off. Version 1.0.0 cannot do this yet, so replace it by hand once.
- Follows Windows' light or dark mode and accent colour.

## Compared with the original

Measured on one Windows 10 PC with 26 open ports, original version 1.1.0. Memory is what belongs to the program alone.

| | iyi | .NET 8, needs the runtime | .NET 8, single file |
|---|---|---|---|
| Program file | 2.5 MB | 0.46 MB | 66.5 MB |
| Start, after the first time | about 70 ms | 95-115 ms | 210-240 ms |
| Memory in the tray | 6 MB | 11 MB | 43 MB |
| Memory with the window open | 26 MB | 13-14 MB | 45 MB |

## Limits

- The interface is in Turkish only.
- Ending a service through the administrator prompt has not been tried on a real service.
- A screen reader reads the rows, but the ✕ only as "Sonlandır" in the row's menu.

## Code

- `port_killer.iyi`: the program, its tray icon and window
- `app/`: the port list, the screen, updates and starting with Windows
- `test/`: `iyi test test`

The table is [kilim](https://github.com/Tuntii/kilim)'s own. The dialog, the tray icon and the Windows look come from [kilim-winlook](https://github.com/hakansen/kilim-winlook).

## Thanks

- [Softviser Yazılım](https://softviser.com.tr) for the original [Port Killer](https://github.com/softviser/port-killer): the idea, the design and the icon
- [iyi](https://github.com/iyilang/iyi) by Serdar Doğruyol and contributors
- [kilim](https://github.com/Tuntii/kilim) by Tuntii
- [iytm](https://github.com/sdogruyol/iytm), whose way of building a window program is used here

## License

[MIT](LICENSE). Others' parts are in [THIRD-PARTY.txt](THIRD-PARTY.txt).
