# Vencord Plugins by feve

A collection of custom Vencord plugins and themes maintained by [feve](https://github.com/fevegit).

Project roadmap: https://github.com/users/fevegit/projects/1

| Project | Purpose | Interface |
| --- | --- | --- |
| [FakeDeafen+](https://github.com/fevegit/FakeDeafenPlus) | Appear deafened while continuing to hear and speak locally. | Dynamic English and Spanish interface. |
| [AutoReconnect](https://github.com/fevegit/AutoReconnect) | Automatically recover the last Discord voice connection. | Dynamic English and Spanish interface. |
| [ViewerEyes](https://github.com/fevegit/ViewerEyes) | Show who is watching your Discord stream. | Dynamic English and Spanish interface. |
| [HiddenServers](https://github.com/fevegit/HiddenServers) | Hide individual servers or complete server folders. | Dynamic English and Spanish interface. |
| [VoiceTimeline](https://github.com/fevegit/VoiceTimeline) | Show native join, leave and rejoin notifications and keep a current-session voice timeline. | Dynamic English and Spanish interface. |
| [NoCameraMirror](https://github.com/fevegit/NoCameraMirror) | Remove camera mirroring from your own Discord preview. | Theme with no settings interface. |

## Installation

Each project maintains its own installation, update and removal instructions in its repository.

Custom Vencord userplugins require a source build of Vencord. Clone each plugin into the exact folder documented in its README, rebuild Vencord and reinject it when required by the installation.

NoCameraMirror is installed through Vencord's themes folder and does not require a source build.

## Compatibility checks

The TypeScript plugins are built against Vencord v1.15.20 at commit
`02579c42ad40e2beafe1fdab17e3ddcf81c57401`. Update the pinned Vencord revision
after reviewing a newer upstream release.

## Languages

The plugins with an interface read the locale configured in Discord:

- Spanish is used for `es-*` locales.
- English is used for every other locale.

GitHub documentation, repository descriptions and release notes are maintained in English only.

## Development status

All projects listed above are public and maintained through the Vencord Plugins project board.

## Author

Created and maintained by [feve](https://github.com/fevegit).

## License

Each repository contains its own license file.
