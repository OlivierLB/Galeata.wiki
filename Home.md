# Galeata

[![M8ven Score](https://m8ven.ai/badge/mcp/olivierlb-galeata-snaxau)](https://m8ven.ai/mcp/olivierlb-galeata-snaxau?s=readme)

[English](EN-Home) · [Français](FR-Home) · [Español](ES-Home) · [Português (Brasil)](PT-BR-Home) · [Deutsch](DE-Home)

A local IDE for developing with Codex and Claude Code: files, code, terminal, Git and a live plan in one workspace.

[Website](https://olivierlb.github.io/Galeata/en/) · [Site en français](https://olivierlb.github.io/Galeata/fr/) · [Sitio en español](https://olivierlb.github.io/Galeata/es/) · [Site em português](https://olivierlb.github.io/Galeata/pt-BR/) · [Website auf Deutsch](https://olivierlb.github.io/Galeata/de/)

**Linux x86_64 · Release 0.2.0.**

Version 0.2.0 adds local missions with explicit pilot integration, project memory, Markdown preview and a shared agent conversation. Missions preserve unchanged preexisting large files. The public website presents documentation in all five languages. Packages and release notes are published on the [0.2.0 release page](https://github.com/OlivierLB/Galeata/releases/tag/v0.2.0) after the release pipeline succeeds.

## Installation

```sh
curl -fsSL https://raw.githubusercontent.com/OlivierLB/Galeata/main/install.sh | sh
```

No sudo required. Claude Code or Codex is required to use agents. The interface defaults to English. Choose French, Spanish, Brazilian Portuguese or German globally or by domain in **Preferences → General → Language**.

## Documentation

| | English | Français | Español | Português (Brasil) | Deutsch |
| --- | --- | --- | --- | --- | --- |
| Documentation | [Home](EN-Home) | [Home](FR-Home) | [Home](ES-Home) | [Home](PT-BR-Home) | [Home](DE-Home) |
| Installation | [Guide](EN-installation) | [Guide](FR-installation) | [Guide](ES-installation) | [Guide](PT-BR-installation) | [Guide](DE-installation) |
| Development | [Guide](EN-development) | [Guide](FR-development) | [Guide](ES-development) | [Guide](PT-BR-development) | [Guide](DE-development) |
| Validation | [Guide](EN-validation) | [Guide](FR-validation) | [Guide](ES-validation) | [Guide](PT-BR-validation) | [Guide](DE-validation) |
| Contributing | [Guide](EN-contributing) | [Guide](FR-contributing) | [Guide](ES-contributing) | [Guide](PT-BR-contributing) | [Guide](DE-contributing) |
| Security | [Guide](EN-security) | [Guide](FR-security) | [Guide](ES-security) | [Guide](PT-BR-security) | [Guide](DE-security) |

Isolated work stays in the agent conversation: the pilot delegates to one sequential executor, verifies the result and explicitly declares completion to trigger automatic integration. Reviewing the diff is optional. See the [mission guide](EN-missions) ([français](FR-missions)) for conflict recovery, unsaved-buffer protection and execution limits.

## License

[PolyForm Shield 1.0.0](https://github.com/OlivierLB/Galeata/blob/main/LICENSE). Source available; this is not an OSI-approved open source license. The official license text governs.

---
> Generated from [`README.md`](https://github.com/OlivierLB/Galeata/blob/main/README.md). Edit this file in the repository; do not edit the wiki.
