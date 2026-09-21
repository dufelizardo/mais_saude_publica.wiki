# Mais Saúde Pública

API REST para gestão da hierarquia de unidades de saúde do SUS — Federal, Estadual, Municipal e
Regional —, construída em Spring Boot.

Esta wiki espelha e complementa a documentação que já vive no repositório
([`README.md`](https://github.com/dufelizardo/mais_saude_publica/blob/main/README.md),
[`docs/adr/`](https://github.com/dufelizardo/mais_saude_publica/tree/main/docs/adr)) — se algo
divergir, o repositório é sempre a fonte da verdade.

## Por onde começar

- **[[Onboarding-e-Desenvolvimento]]** — como rodar o projeto localmente, rodar os testes, e como
  funciona o fluxo de branches/PR/CI.
- **[[Documentacao-da-API]]** — domínio, endpoints e exemplos de request/response.
- **[[Decisões de arquitetura (ADRs)|ADR-Index]]** — o "porquê" por trás das escolhas técnicas já
  tomadas e das propostas em avaliação.
- **[[DER-Atual]]** — schema do banco de dados realmente implementado hoje.
- **[[DER-Futuro-Proposto]]** — modelo de dados clínico proposto (roadmap, não implementado).

## Visão rápida do domínio

A hierarquia de unidades de saúde é modelada como uma única entidade autorreferenciada
(`UnidadeDeSaude`), com 4 níveis mapeados às esferas reais de gestão do SUS:

```
Federal → Estadual → Municipal → Regional
```

Cada esfera expõe o mesmo conjunto de 8 operações CRUD em `/api/v1/{esfera}/`. Detalhes completos
em [[Documentacao-da-API]].

## Status do projeto

- **Implementado e em produção**: CRUD das 4 esferas hierárquicas + Unidade de Saúde (5º nível),
  fluxo de branches `developer → qaa → homologacao → main` com gate automatizado (JUnit + Robot
  Framework), PostgreSQL em todos os ambientes, infraestrutura home-lab K3s + ArgoCD (GitOps) para
  os 4 ambientes.
- **Implementado só em `developer` (não promovido ainda)**: o módulo de RH inteiro — backend
  (Fases 0-9: Profissional, Lotação, Cargo/Salário, Benefícios, Afastamentos/Licenças, Ponto,
  Folha de pagamento, Histórico funcional, Treinamento/Avaliação/SST/Recrutamento) e o frontend
  Angular correspondente (fatias 1-9, ver ADRs 0013 a 0029). Rastreado no Jira sob o épico
  AQUAQE-274.
- **Proposto, não implementado**: Clean Architecture, autenticação JWT, deploy Docker Compose
  completo, domínios clínicos (paciente/atendimento) fora do escopo de RH, e o **Setor
  Administrativo Adaptativo** — um núcleo administrativo único e configurável (Setor → Perfil →
  Capacidade → Processo) reutilizável por qualquer tipo de unidade sem duplicar entidades do RH
  (ver ADRs 0030 a 0037) — ver [[índice de ADRs|ADR-Index]] para o roadmap completo.
