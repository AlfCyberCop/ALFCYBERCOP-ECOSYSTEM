# ALFCYBERCOP ECOSYSTEM 🛡️

### *Beyond Tools. Into Understanding.*

> **Não é sobre instalar ferramentas. É sobre compreender sistemas, provocar as perguntas certas, detetar problemas e demonstrar as soluções.**

**Uma viagem de engenharia: curiosidade → laboratório → experiências controladas → deteção → correção → evidência → melhoria.**

Este não é um catálogo de software. É o registo da construção de um ecossistema de cibersegurança liderado por **ALFCYBERCOP**, onde uma carreira em sistemas, desenvolvimento e operações se encontra com a investigação prática em segurança. A nossa história inclui decisões acertadas, erros, regressões, noites de troubleshooting e perguntas que ainda não têm resposta.

> **Estado:** documentação viva. Cada projeto indica o que está **feito, testado, documentado ou apenas planeado**.

## Resultados verificáveis

| Resultado | Onde está a prova |
|---|---|
| **Hardening Linux:** Ubuntu 22.04 de 59/100 para **97/100** no Lynis, 0 avisos, regressões investigadas e corrigidas | [NEXUS-LAB-HARDENING](https://github.com/AlfCyberCop/NEXUS-LAB-HARDENING) |
| **Resposta a incidentes móvel:** malware Android com cadeia de *sideload*, `AccessibilityService` abusivo, evidência preservada e remediação validada | [NEXUS-MOBILE · IR-001](https://github.com/AlfCyberCop/NEXUS-MOBILE) |
| **Deteção:** Suricata 8.0.8 (53 603 regras) integrado no Wazuh, validação ponta a ponta 4/4 eventos | [Wazuh + Suricata](PROJECTS/WAZUH-SURICATA.md) |
| **Segurança aplicacional:** labs próprios de SSTI, SSRF e desserialização insegura | [NEXUS-WEBSEC](PROJECTS/NEXUS-WEBSEC.md) |
| **Aplicações com RBAC e auditoria:** Node.js + PostgreSQL | [NEXUS-CUP](https://github.com/AlfCyberCop/NEXUS-CUP) · [Academia_Ciber](https://github.com/AlfCyberCop/Academia_Ciber) |

> **In English:** security portfolio of André Ferreira (AlfCyberCop), ~28 years in enterprise IT/production systems, now specialising in SOC, detection engineering and incident response. Start with the [Linux hardening case study](https://github.com/AlfCyberCop/NEXUS-LAB-HARDENING) and the [Android incident response report](https://github.com/AlfCyberCop/NEXUS-MOBILE).

## Entra por onde quiseres

| Camada | O que vais encontrar | Ler |
|---|---|---|
| **01 · The Journey** | As pessoas, as primeiras perguntas, o nascimento de NEXUS e os capítulos reais | [Começar a história](THE-JOURNEY/README.md) |
| **02 · NEXUS-LAB** | Máquinas, topologias, serviços e evolução do laboratório | [Explorar o LAB](PROJECTS/NEXUS-LAB.md) |
| **03 · Security Engineering** | Hardening, Flint 2 e o futuro NEXUS-HARDENER | [Engenharia](PROJECTS/HARDENING-FLINT2.md) |
| **04 · Security Research** | Testes autorizados, deteção, aplicações vulneráveis e forense | [Investigação](SECURITY-RESEARCH/README.md) |
| **05 · NEXI & The Team** | Colaboração com IA e a futura assistente local | [Conhecer a equipa](TEAM/README.md) |
| **06 · Evidence & Integration** | Provas, rastreabilidade, ligações entre projetos e website | [Integrações](INTEGRATIONS/README.md) |

## A jornada em marcos

```mermaid
flowchart LR
    A[Curiosidade e experiência IT] --> B[AlfCyberCop & NEXUS]
    B --> C[NEXUS-LAB: sistemas e rede]
    C --> D[Experiências e investigação]
    D --> E[Wazuh e Suricata IDS]
    E --> F[Hardening + Flint 2]
    F --> G{Medição e validação}
    G -->|Problemas| H[Troubleshooting documentado]
    H --> G
    G -->|Evidências| I[NEXUS-HARDENER / NEXI / LAB TOP]
```

[Timeline completa](THE-JOURNEY/TIMELINE.md) · [Roadmap técnico](ROADMAP.md) · [Registo de evidências](EVIDENCE/EVIDENCE-REGISTER.md)

## Um exemplo de como pensamos

**O Wi-Fi do Flint 2 ficou pior em algumas divisões.** Não vamos apagar esse episódio. O servidor podia estar mais protegido e, simultaneamente, a experiência de rede da casa ter piorado. O que interessa é medir, diagnosticar, comparar opções e voltar a testar, sem fazer depender a Internet doméstica de uma VM Kali que pode estar desligada.

**O mesmo método aplica-se ao hardening:** o resultado final registado pelo Lynis foi **97/100**, mas a versão de Lynis e as opções de auditoria mudaram durante o processo. Não é uma percentagem de segurança nem uma comparação integralmente homogénea. O troubleshooting e a recuperação dos serviços fazem parte do resultado.

## Quem constrói

- **ALFCYBERCOP:** autor, operador e responsável pelas decisões, execuções e validações.
- **NEXUS · NEXIUS · NEDEX:** papéis de colaboração com IA para arquitetura, engenharia e pesquisa/testes. Não são pessoas nem agentes que operem autonomamente o laboratório.
- **NEXI:** projeto separado de assistente local; beta histórica, evolução por validar. [Ler](PROJECTS/NEXI.md).

**Website:** [alfcybercop.pt](https://www.alfcybercop.pt) · **GitHub:** [perfil AlfCyberCop](https://github.com/AlfCyberCop)

## Compromissos

1. As fontes distinguem **feito, testado, documentado, protótipo e planeado**.
2. Não publicar credenciais, backups, chaves, dados pessoais ou topologias internas completas.
3. Não copiar relatórios académicos integrais nem códigos vulneráveis sem revisão e contextualização.
4. A história explica **porquê**; os projetos descrevem **como**; as evidências demonstram **o que aconteceu**.

**Começar:** [Catálogo de projetos](PROJECTS/README.md) · [THE JOURNEY](THE-JOURNEY/README.md) · [Registo de evidências](EVIDENCE/EVIDENCE-REGISTER.md)
