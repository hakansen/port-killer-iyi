# Port Killer (iyi)

**English** · [Türkçe](README.tr.md)

[Softviser](https://softviser.com.tr)'s [Port Killer](https://github.com/softviser/port-killer), written again in the [iyi](https://iyi.dev) programming language with the [kilim](https://github.com/Tuntii/kilim) GUI framework. A small Windows tray app that shows which program listens on which port, and ends stuck development servers with one click.

The original is written in C# and is the one to use every day: it speaks 34 languages and has ready downloads. This version is a try at how far iyi and kilim go for a real Windows tool.

| Light | Dark |
|---|---|
| ![Port Killer in iyi, light](docs/main-light.png) | ![Port Killer in iyi, dark](docs/main-dark.png) |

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

- Groups listening TCP ports by program, development tools first.
- ✕ or Delete ends a program. It asks first for anything that is not a development tool. "Tümünü öldür" ends all programs of a group.
- When Windows wants an administrator for it, as for a service, it offers to go on through Windows' own prompt. The app itself never runs as administrator.
- Looks for changes every 3 seconds and tells you about new ports.
- Search by port, name, PID or address. F5 refreshes, Ctrl+F goes to the search.
- Follows Windows' light or dark mode and accent colour.

## Compared with the original

Measured on one Windows 10 PC with 26 open ports, original version 1.1.0. Memory is what belongs to the program alone.

| | iyi | .NET 8, needs the runtime | .NET 8, single file |
|---|---|---|---|
| Program file | 2.2 MB | 0.46 MB | 66.5 MB |
| Start, after the first time | about 70 ms | 95-115 ms | 210-240 ms |
| Memory in the tray | 6 MB | 11 MB | 43 MB |
| Memory with the window open | 26 MB | 13-14 MB | 45 MB |

## Limits

- The interface is in Turkish only.
- No ready download: build it yourself.
- Ending a service through the administrator prompt has not been tried on a real service.
- A screen reader reads the table's headings but not its rows.

## Code

- `port_killer.iyi`: the program, its tray icon and window
- `app/`: the port list and the screen
- `ui/`: a Windows look for kilim, with a table, dialog, tray icon and icon buttons. It knows nothing of ports, so you can copy it into another kilim app.
- `test/`: `iyi test test`

## Thanks

- [Softviser Yazılım](https://softviser.com.tr) for the original [Port Killer](https://github.com/softviser/port-killer): the idea, the design and the icon
- [iyi](https://github.com/iyilang/iyi) by Serdar Doğruyol and contributors
- [kilim](https://github.com/Tuntii/kilim) by Tuntii
- [iytm](https://github.com/sdogruyol/iytm), whose way of building a window program is used here

## License

[MIT](LICENSE). Others' parts are in [THIRD-PARTY.txt](THIRD-PARTY.txt).
