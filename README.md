# DeepCrew AI Desktop

DeepCrew is a desktop assistant that works with your code and documents on your own computer,
using the model you choose. It is built on [deepcrew-ai](https://pypi.org/project/deepcrew-ai/).

This repository holds the installers and the guides. It does not hold the app's source code.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/start-dark.png">
  <img src="images/start.png" alt="The DeepCrew start page">
</picture>

[Download](../../releases/latest) · [Features](docs/features.md) · [How to](docs/how-to.md) · [Documentation](https://deepcrew-ai.aayushjoshi.dev/desktop/overview)

## Download

Get the latest version from [Releases](../../releases/latest).

| System | File |
| --- | --- |
| Windows | `DeepCrew-<version>-win-x64.exe` (installer) or `.zip` |
| Linux | `DeepCrew-<version>-linux-x86_64.AppImage` or `-amd64.deb` |
| macOS | `DeepCrew-<version>-mac-arm64.dmg` (Apple silicon) or `-mac-x64.dmg` (Intel) |

The installers are not signed yet. On Windows, if SmartScreen appears, choose **More info**, then
**Run anyway**. On Linux, make the AppImage executable first: `chmod +x DeepCrew-*.AppImage`.
On macOS, copy DeepCrew to Applications, then run
`xattr -dr com.apple.quarantine /Applications/DeepCrew.app` in Terminal.

## A closer look

**Changes need your approval**

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/project-dark.png">
  <img src="images/project.png" alt="A proposed file change waiting for approval">
</picture>

**Workflows with several agents**

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/workflows-dark.png">
  <img src="images/workflows.png" alt="The workflow canvas">
</picture>

## Guides

- [Features](docs/features.md): what the app can do.
- [How to](docs/how-to.md): setting up and everyday tasks.

## Custom versions

Need a version shaped around your team's work? Contact
[Aayush Joshi](https://github.com/Aayush-Joshi-01).

## Feedback

[Open an issue](../../issues/new). Never paste API keys or private files into an issue.
