# Documentação da API

> **Desatualizada:** esta página descreve a API da v1.0. A referência atual é o Swagger da aplicação (`/swagger-ui.html`) e as ADRs de cada domínio.

API REST para gestão da hierarquia de unidades de saúde do SUS — Federal, Estadual, Municipal e
Regional —, construída em Spring Boot. Cada esfera expõe CRUD completo (criação, busca, listagem,
atualização de dados de contato/horários e desabilitação) sobre suas próprias instituições.

Para testar interativamente, com a aplicação no ar: `http://localhost:8080/swagger-ui.html`
(spec crua em `/v3/api-docs`).

## Domínio

A hierarquia é modelada como uma única entidade autorreferenciada (`UnidadeDeSaude`, ver
[[ADR-0002-Hierarquia-Autorreferenciada]]), com 4 níveis mapeados às esferas reais de gestão do
SUS (ver [[ADR-0009-Esferas-de-Gestao-do-SUS]]):

| Esfera | Vincula-se a | Campo geográfico próprio |
|---|---|---|
| Federal | — (topo da hierarquia) | — |
| Estadual | Federal | `estado` |
| Municipal | Estadual | `municipio` |
| Regional | Municipal | `regiao` |

Schema real do banco (tabelas, colunas, tipos): [[DER-Atual]].

## Endpoints

Cada domínio expõe o mesmo conjunto de 8 operações em `/api/v1/{federal,estadual,municipal,regional}/`:

| Método | Path | Descrição |
|---|---|---|
| `POST` | `/` | Cria uma instituição |
| `GET` | `/` | Lista todas as instituições do domínio |
| `GET` | `/{nome}` | Busca uma instituição pelo nome |
| `PATCH` | `/{nome}` | Atualiza o nome |
| `PATCH` | `/contato/{nome}` | Atualiza e-mail/telefones |
| `PATCH` | `/horario-de-funcionamento/{nome}` | Atualiza horário de funcionamento |
| `PATCH` | `/horario-de-atendimento/{nome}` | Atualiza horário de atendimento |
| `DELETE` | `/des-habilitar/{nome}` | Desabilita a instituição |

Estadual, Municipal e Regional exigem também `administracaoSuperior` (o `nome` da instituição do
nível acima, à qual essa unidade se vincula) no corpo de criação.

**Exemplo — `POST /api/v1/federal/`:**

```json
{
  "nome": "Ministério da Saúde",
  "tipo": "FEDERAL",
  "email": "contato@saude.gov.br",
  "telefones": ["6134451000"],
  "endereco": {
    "cep": "70058-900",
    "logradouro": "Esplanada dos Ministérios Bloco G",
    "numeroLogradouro": "S/N",
    "bairro": "Zona Cívico-Administrativa",
    "cidade": "Brasília",
    "estado": "DF",
    "ddd": "61"
  },
  "horarioFuncionamento": { "MONDAY": "08:00 - 18:00" },
  "horarioAtendimento": { "MONDAY": "08:00 - 17:00" }
}
```

**Exemplo — `POST /api/v1/estadual/`** (mesma forma para `municipal`/`regional`, trocando o path):

```json
{
  "nome": "Secretaria de Saúde do Estado de São Paulo",
  "tipo": "ESTADUAL",
  "administracaoSuperior": "Ministério da Saúde",
  "email": "contato@saude.sp.gov.br",
  "telefones": ["1130668000"],
  "endereco": { "cidade": "São Paulo", "estado": "SP", "cep": "01310-000", "logradouro": "Av. Paulista", "numeroLogradouro": "1000", "bairro": "Bela Vista", "ddd": "11" },
  "horarioFuncionamento": { "MONDAY": "08:00 - 18:00" },
  "horarioAtendimento": { "MONDAY": "08:00 - 17:00" }
}
```

> **Autenticação:** não implementada nesta versão da API. Existe uma proposta em
> [[ADR-0006-Seguranca-JWT]] (ainda não implementada) para autenticação/autorização via JWT.

## O que ainda não existe

- Autenticação/autorização (JWT) — [[ADR-0006-Seguranca-JWT]] (proposto).
- Domínios clínicos (paciente, profissional, atendimento, consulta, procedimento, agendamento) —
  modelados como roadmap futuro em [[DER-Futuro-Proposto]], nada implementado ainda.
- Nível "Unidade de Saúde" (5º nível hierárquico, abaixo de Municipal) — decisão registrada em
  [[ADR-0009-Esferas-de-Gestao-do-SUS]], implementação pendente.
