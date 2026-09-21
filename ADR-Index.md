# Architecture Decision Records (ADR)

Registros de decisões de arquitetura do projeto — o "porquê" por trás de escolhas que têm
trade-offs relevantes e não são óbvias a partir do código sozinho. Espelhado a partir de
[`docs/adr/`](https://github.com/dufelizardo/mais_saude_publica/tree/main/docs/adr) no
repositório principal — se algo divergir, o repositório é a fonte da verdade. **ADRs 0013 em
diante documentam o módulo de RH, que vive na branch `developer` e ainda não foi promovido a
`main`** — os links de referência para `docs/rh/*.md` e `docs/frontend/*.md` dessas páginas
apontam para `developer`, não `main`.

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
| [[ADR-0008-Frontend-Angular]] | Escolha de front-end: Angular + TypeScript | Aceita (parcialmente implementada) |
| [[ADR-0009-Esferas-de-Gestao-do-SUS]] | Renomear a hierarquia genérica (Zero/Um/Dois/Três) para as esferas de gestão do SUS (Federal/Estadual/Municipal/Regional) + criar o nível Unidade de Saúde | Aceita (parcialmente implementada) |
| [[ADR-0010-Fluxo-de-Branches-e-Pipeline]] | Fluxo de branches (developer → qaa → homologacao → main) com pipeline de gate no GitHub Actions + troca de MySQL para PostgreSQL | Aceita |
| [[ADR-0011-Backlog-Fase-2]] | Backlog de melhorias de branching/pipeline (Fase 2): PAT dedicado, feature/fix/hotfix, aprovações obrigatórias, testes de performance | Proposta |
| [[ADR-0012-Infraestrutura-Local-K3s]] | Infraestrutura local (home-lab K3s + ArgoCD) para os 4 ambientes, resolvendo a pendência de URL persistente em QA/Homologação | Proposta |
| [[ADR-0013-Quinto-Nivel-Unidade-Saude]] | Implementar o 5º nível (Unidade de Saúde) e o vínculo de supervisão regional | Aceita |
| [[ADR-0014-Modulo-Profissional-RH]] | Módulo Profissional/RH com vínculo fraco resolvido por reconciliação | Aceita |
| [[ADR-0015-Pin-Imagens-SHA-ArgoCD]] | Pinar imagens por SHA para sincronização automática do ArgoCD (sem SSH/restart manual) | Aceita |
| [[ADR-0016-Deploy-Frontend-Dev]] | Deploy do front-end Angular no ambiente dev, em host separado | Aceita (escopo: dev) |
| [[ADR-0017-Matricula-Automatica-CPF-Nao-Unico]] | Número de matrícula automático e CPF deixa de ser único em Profissional | Aceita |
| [[ADR-0018-App-Shell-Frontend-RH]] | App shell de navegação e decisões de frontend da fatia 1 do módulo de RH | Aceita |
| [[ADR-0019-Vincular-Cargo-Lotacao-Cadastro]] | Vincular cargo e lotação (e portanto salário) no cadastro de profissional | Aceita |
| [[ADR-0020-Tela-Central-Profissional]] | Tela central do Profissional (fatia 2) | Aceita |
| [[ADR-0021-Fluxo-Transferencia-Lotacao]] | Fluxo de transferência de lotação embutido no perfil, sem tela própria (fatia 3) | Aceita |
| [[ADR-0022-Composicao-Remuneratoria]] | Endpoint calculado de composição remuneratória (fatia 4) | Aceita |
| [[ADR-0023-Afastamentos-Licencas-Perfil]] | Afastamentos e Licenças no perfil (fatia 5) | Aceita |
| [[ADR-0024-Ponto-Filtro-Periodo]] | Ponto com filtro de período (fatia 6a) | Aceita |
| [[ADR-0025-Folha-Pagamento-Competencia]] | Folha de pagamento por competência (fatia 6b, fecha a fatia 6) | Aceita |
| [[ADR-0026-Historico-Funcional-Consolidado]] | Histórico funcional consolidado (fatia 7) | Aceita |
| [[ADR-0027-Fatia-8-Treinamento-Avaliacao-SST-Recrutamento]] | Fatia 8: Treinamento, Avaliação, SST, Recrutamento | Aceita |
| [[ADR-0028-Fatia-9-Beneficios]] | Fatia 9: Benefícios (+ endpoint `encerrar` de AdesaoBeneficio) | Aceita |
| [[ADR-0029-Listagem-Edicao-Contato-Profissional]] | Listagem de profissionais e edição de contato | Aceita |
| [[ADR-0030-Setor-Administrativo]] | Setor Administrativo e relação com Unidade de Saúde | Proposta |
| [[ADR-0031-Perfil-Administrativo]] | Perfil Administrativo por tipo de unidade | Proposta |
| [[ADR-0032-Catalogo-Capacidades-Administrativas]] | Catálogo de capacidades administrativas | Proposta |
| [[ADR-0033-Processos-Administrativos]] | Processos administrativos por capacidade | Proposta |
| [[ADR-0034-Integracao-Administrativo-RH]] | Integração Administrativo ↔ RH sem duplicar Profissional | Proposta |
| [[ADR-0035-Responsabilidade-Administrativa]] | Responsabilidade administrativa separada da lotação | Proposta |
| [[ADR-0036-Necessidade-de-Pessoal]] | Necessidade de pessoal encaminhada ao RH | Proposta |
| [[ADR-0037-Criterio-Especializacao-Administrativa]] | Critério para especialização administrativa | Proposta |

As ADRs 0003 a 0008 formam um roadmap de arquitetura futura (não implementado) — ver notas de
reconciliação em cada página. Prioridade de implementação combinada: 0003 (arquitetura), 0006
(segurança) e 0007 (deploy) antes de novos domínios de negócio; 0008 (front-end) é a de menor
prioridade.

As ADRs 0013 a 0029 documentam o módulo de RH (backend Fases 0-9 + frontend fatias 1-9), construído
inteiro na branch `developer` e ainda não promovido a `qaa`/`homologacao`/`main`. Rastreado também
no Jira sob o épico AQUAQE-274 ("Módulo de RH").

As ADRs 0030 a 0037 documentam o Setor Administrativo Adaptativo — um núcleo administrativo único
e configurável (Setor → Perfil → Capacidade → Processo), reutilizável por qualquer tipo de unidade
de saúde sem duplicar entidades do RH. Nenhuma fase implementada ainda; vivem também na branch
`developer`. Sem épico Jira próprio até o momento — ver
[ESCOPO-ADMINISTRATIVO.md](https://github.com/dufelizardo/mais_saude_publica/blob/developer/docs/administrativo/ESCOPO-ADMINISTRATIVO.md)
para o roadmap completo.

Ver também [[DER-Atual]] (schema real implementado hoje) e [[DER-Futuro-Proposto]] (modelo de
dados clínico futuro/proposto).
