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

- **Implementado e em produção**: CRUD das 4 esferas hierárquicas, fluxo de branches
  `developer → qaa → homologacao → main` com gate automatizado (JUnit + Robot Framework),
  PostgreSQL em todos os ambientes.
- **Proposto, não implementado**: Clean Architecture, autenticação JWT, deploy Docker Compose
  completo, front-end Angular, domínios clínicos (paciente/profissional/atendimento) — ver
  [[índice de ADRs|ADR-Index]] para o roadmap completo.
