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
- **[[DER-Atual]]** — modelo de dados clínico proposto (roadmap, não implementado).

## Visão rápida do domínio

A plataforma é organizada em domínios com fronteiras explícitas, cada um dono de uma parte do negócio. A base é a hierarquia das unidades de saúde, uma entidade única autorreferenciada com as esferas de gestão do SUS:

```
Federal → Estadual → Municipal → Regional → Unidade de Saúde
```

Sobre ela vêm a estrutura da rede (Modelo Operacional dos equipamentos, Território e a Gestão da Rede com a PPI), as pessoas (RH, Equipes, Escalas e o Setor Administrativo), a assistência (Paciente, Atendimento, Prontuário, Agenda, Enfermagem, Farmácia, Laboratório, Regulação do acesso e de urgência, Leitos e Documentos), os cuidados (Programas, Saúde Mental, Saúde Bucal, Imunização e Vigilância), a gestão da operação (Estoque, Transporte, Emergências e Desastres, Comunicação e Educação, Indicadores e BI) e a governança (login, perfis com escopo por unidade e auditoria). O que cada um faz e o que falta está no [status dos domínios](https://github.com/dufelizardo/mais_saude_publica/blob/main/docs/STATUS-DOS-DOMINIOS.md).

## Status do projeto

- **Release em produção:** [v1.11.0](https://github.com/dufelizardo/mais_saude_publica/releases/tag/v1.11.0) (2026-11-07), a mesma nos quatro ambientes (`dev`, `qaa`, `homologacao` e `prod`), no home-lab K3s com ArgoCD. O que entrou em cada versão está nas [notas de release](https://github.com/dufelizardo/mais_saude_publica/releases).
- **O que cada domínio já tem e o que falta:** [`docs/STATUS-DOS-DOMINIOS.md`](https://github.com/dufelizardo/mais_saude_publica/blob/main/docs/STATUS-DOS-DOMINIOS.md), o registro vivo, atualizado a cada entrega.
- **O mapa de domínios** (31 itens mais Documentos) está em [`docs/MAPA-DE-DOMINIOS.md`](https://github.com/dufelizardo/mais_saude_publica/blob/main/docs/MAPA-DE-DOMINIOS.md); o mapa está fechado em cobertura funcional ([ADR-0116](ADR-0116-Marco-Mapa-De-Dominios-Fechado)).
- **Pendências e estado dos ambientes:** [`docs/PENDENCIAS.md`](https://github.com/dufelizardo/mais_saude_publica/blob/main/docs/PENDENCIAS.md).
- **Decisões:** 178 ADRs no [[índice|ADR-Index]].
