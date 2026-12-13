# Scoop Apps

A personal [Scoop](https://scoop.sh/) bucket for Windows.

## Installation

Add the bucket once.

```powershell
scoop bucket add scoop-apps https://github.com/0xEFEF/scoop-apps
```

Use the command for the app you want to install.

| App | Install command |
| --- | --- |
| [Charles](https://www.charlesproxy.com/) | `scoop install scoop-apps/charles` |
| [Douyin DevTools](https://developer.open-douyin.com/) | `scoop install scoop-apps/douyin-devtools` |
| [Manuskript](https://www.theologeek.ch/manuskript/) | `scoop install scoop-apps/manuskript` |
| [TickTick](https://ticktick.com/) | `scoop install scoop-apps/ticktick` |
| [WeChat DevTools](https://developers.weixin.qq.com/doc/) | `scoop install scoop-apps/wechat-devtools` |

## Maintenance

Excavator checks for updates every four hours. To check versions locally, run
`./bin/checkver.ps1` from the repository root.

For new manifests, follow the [Scoop contributing guide](https://github.com/ScoopInstaller/.github/blob/main/.github/CONTRIBUTING.md).
