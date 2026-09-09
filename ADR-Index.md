# Architecture Decision Records (ADR)

Registros de decisões de arquitetura do projeto — o "porquê" por trás de escolhas que têm
trade-offs relevantes e não são óbvias a partir do código sozinho. Espelhado a partir de
[`docs/adr/`](https://github.com/dufelizardo/mais_saude_publica/tree/main/docs/adr) no
repositório principal — se algo divergir, o repositório é a fonte da verdade.

Cada ADR segue o formato leve de Michael Nygard:

- **Status** — Proposta, Aceita, Rejeitada, Substituída (por qual ADR) ou Obsoleta.
- **Contexto** — o problema, restrição ou situação que motivou a decisão.
- **Decisão** — o que foi decidido.
- **Trade-offs considerados** — as alternativas avaliadas e por que a escolhida venceu.
- **Consequências** — o que essa decisão traz de bom, e o que ela deixa como dívida ou pendência conhecida.

## Índice

| ADR | Título | Status |
|---|---|---|
| [[ADR-0001-Restaurar-e-Refatorar]] | Restaurar e refatorar o código apagado, em vez de reescrever do zero | Aceita |
| [[ADR-0002-Hierarquia-Autorreferenciada]] | Modelar a hierarquia de 4 níveis como entidade única autorreferenciada | Aceita |
| [[ADR-0003-Clean-Architecture]] | Adoção de Clean Architecture | Proposto |
| [[ADR-0004-Padroes-de-Projeto]] | Adoção de padrões de projeto (Factory, Builder, Strategy, Repository) | Proposto |
| [[ADR-0005-Separacao-Dominio-JPA]] | Separação entre entidades de domínio e entidades JPA | Proposto |
| [[ADR-0006-Seguranca-JWT]] | Estratégia de segurança e autenticação com JWT | Proposto |
| [[ADR-0007-Deploy-Docker]] | Estratégia de deploy com Docker e CI/CD | Proposto |
| [[ADR-0008-Frontend-Angular]] | Escolha de front-end: Angular + TypeScript | Proposto |
| [[ADR-0009-Esferas-de-Gestao-do-SUS]] | Renomear a hierarquia genérica (Zero/Um/Dois/Três) para as esferas de gestão do SUS (Federal/Estadual/Municipal/Regional) + criar o nível Unidade de Saúde | Proposta |
| [[ADR-0010-Fluxo-de-Branches-e-Pipeline]] | Fluxo de branches (developer → qaa → homologacao → main) com pipeline de gate no GitHub Actions + troca de MySQL para PostgreSQL | Aceita |
| [[ADR-0011-Backlog-Fase-2]] | Backlog de melhorias de branching/pipeline (Fase 2): PAT dedicado, feature/fix/hotfix, aprovações obrigatórias, testes de performance | Proposta |
| [[ADR-0012-Infraestrutura-Local-K3s]] | Infraestrutura local (home-lab K3s + ArgoCD) para os 4 ambientes, resolvendo a pendência de URL persistente em QA/Homologação | Proposta |

As ADRs 0003 a 0008 formam um roadmap de arquitetura futura (não implementado) — ver notas de
reconciliação em cada página. Prioridade de implementação combinada: 0003 (arquitetura), 0006
(segurança) e 0007 (deploy) antes de novos domínios de negócio; 0008 (front-end) é a de menor
prioridade.

Ver também [[DER-Atual]] (schema real implementado hoje) e [[DER-Futuro-Proposto]] (modelo de
dados clínico futuro/proposto).
