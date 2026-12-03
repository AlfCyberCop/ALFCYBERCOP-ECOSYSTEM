# NEXUS-MOBILE — resposta a incidentes em Android

**Estado:** caso IR-001 encerrado, com evidência preservada e validação pós-remediação. **Repositório:** [NEXUS-MOBILE](https://github.com/AlfCyberCop/NEXUS-MOBILE).

## IR-001 em resumo

- **Cadeia confirmada:** `Chrome → Android Package Installer → io.telo.link → dzxl.wpdzac.fnmrmay` (sideload iniciado no browser).
- **Dropper:** `io.telo.link`, com função de downloader e instalador auxiliar.
- **Payload:** `AccessibilityService` abusivo com gestos, ações globais, capturas e overlays; AppOps e UsageStats confirmaram uso efetivo ao longo de vários dias.
- **Sem evidência** de root, bootloader desbloqueado, firmware adulterado ou instalação como aplicação de sistema.
- **Método:** isolar, criar baseline, recolha preferencialmente read-only, hashes, separação entre capacidade estática, evidência runtime e inferência; contenção só depois de preservar a evidência.

## Competências demonstradas

Forense Android via ADB, análise estática com jadx, AppOps/UsageStats, cadeia de custódia, timeline, remediação e validação.

[Catálogo de projetos](README.md)
