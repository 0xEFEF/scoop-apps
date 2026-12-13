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
| [ComfyUI](https://www.comfy.org/) | `scoop install scoop-apps/comfy-ui` |
| [Douyin DevTools](https://developer.open-douyin.com/) | `scoop install scoop-apps/douyin-devtools` |
| [Manuskript](https://www.theologeek.ch/manuskript/) | `scoop install scoop-apps/manuskript` |
| [TickTick](https://ticktick.com/) | `scoop install scoop-apps/ticktick` |
| [WeChat DevTools](https://developers.weixin.qq.com/doc/) | `scoop install scoop-apps/wechat-devtools` |

## ComfyUI

The [Windows portable build](https://docs.comfy.org/installation/comfyui_portable_windows)
requires 64-bit Windows and an NVIDIA GPU for the included launcher.
Run `comfy-ui` or open ComfyUI from the Start menu. Visit <http://127.0.0.1:8188/>
once the server starts.

To open the models folder, run `explorer.exe "$(scoop prefix comfy-ui)\ComfyUI\models"`.
Scoop preserves models, user settings and workflows, custom nodes, inputs and
outputs across updates. Custom node Python dependencies may need reinstalling
after an update.

## Maintenance

Excavator checks for updates every four hours. To check versions locally, run
`./bin/checkver.ps1` from the repository root.

For new manifests, follow the [Scoop contributing guide](https://github.com/ScoopInstaller/.github/blob/main/.github/CONTRIBUTING.md).
