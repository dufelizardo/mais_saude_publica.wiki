# Mais Saúde Pública

Plataforma de gestão da saúde pública municipal (SUS): API REST em Spring Boot e frontend em Angular,
organizada em domínios com fronteiras explícitas, da hierarquia das unidades ao cuidado assistencial.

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

A plataforma é organizada em domínios com fronteiras explícitas, cada um dono de uma parte do negócio. A base é a hierarquia das unidades de saúde, uma entidade única autorreferenciada com as esferas de gestão do SUS:

```
Federal → Estadual → Municipal → Regional → Unidade de Saúde
```

Sobre ela vêm o RH, o Setor Administrativo, o Modelo Operacional dos equipamentos (perfis e capacidades), o Paciente, o Atendimento e o Prontuário, a Agenda, a Farmácia, o Laboratório, a Regulação, a Internação e os domínios de cuidado: Programas de Saúde, Saúde Mental, Vigilância, Território e Saúde Bucal. O que cada um faz e o que falta está no [status dos domínios](https://github.com/dufelizardo/mais_saude_publica/blob/main/docs/STATUS-DOS-DOMINIOS.md).

## Status do projeto

- **Release em produção:** [vv1.10.2](https://github.com/dufelizardo/mais_saude_publica/releases/tag/vv1.10.2) (2026-11-07), a mesma nos quatro ambientes (`dev`, `qaa`, `homologacao` e `prod`), no home-lab K3s com ArgoCD.
- **O que cada domínio já tem e o que falta:** [`docs/STATUS-DOS-DOMINIOS.md`](https://github.com/dufelizardo/mais_saude_publica/blob/main/docs/STATUS-DOS-DOMINIOS.md), o registro vivo, atualizado a cada entrega.
- **O mapa de domínios** (31 itens mais Documentos) está em [`docs/MAPA-DE-DOMINIOS.md`](https://github.com/dufelizardo/mais_saude_publica/blob/main/docs/MAPA-DE-DOMINIOS.md); o mapa está fechado em cobertura funcional ([ADR-0116](ADR-0116-Marco-Mapa-De-Dominios-Fechado)).
- **Pendências e estado dos ambientes:** [`docs/PENDENCIAS.md`](https://github.com/dufelizardo/mais_saude_publica/blob/main/docs/PENDENCIAS.md).
- **Decisões:** 169 ADRs no [[índice|ADR-Index]].

Na release vv1.10.2 entraram o Modelo Operacional (MO1), Programas de Saúde (P1 a P4), Saúde Mental (SM1 a SM4), Vigilância em Saúde (V1 e V2), Território e Adscrição (F1 a F4) e Saúde Bucal (SB1 a SB4), com as migrações V11 a V32.
