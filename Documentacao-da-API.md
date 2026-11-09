# Documentação da API

A referência da API é o **Swagger da própria aplicação**, gerado do código: com ela no ar, `/swagger-ui.html` (a interface) e `/v3/api-docs` (a especificação OpenAPI). Esta página só orienta a leitura.

## Convenções

- **Base:** todas as rotas ficam em `/api/v1/`; as públicas, sem login, em `/api/v1/publico/`.
- **Autenticação:** login por CPF e senha devolve um JWT, enviado em `Authorization: Bearer <token>` ([ADR-0055](ADR-0055-Primeira-Implementacao-De-Login-Usuario-Jwt-E-Toggle-Por-Ambiente)).
- **Permissão:** cada rota declara as permissões que aceita, e o serviço confere o escopo da unidade ([ADR-0067](ADR-0067-Autorizacao-Aplicada-Nas-Rotas-E-No-Escopo)). A exigência é ligada por ambiente ([`PENDENCIAS.md`](https://github.com/dufelizardo/mais_saude_publica/blob/main/docs/PENDENCIAS.md)).
- **Erros:** 400 para dado inválido, 401 sem login, 403 fora do acesso, 404 para o que não existe, 409 para conflito e 422 para regra de negócio; o corpo traz a mensagem em português.
- **Auditoria:** as leituras de dado de saúde e todas as escritas ficam na trilha de auditoria ([ADR-0070](ADR-0070-Trilha-De-Auditoria)).

## Por domínio

Cada domínio documenta a própria API na seção **API** da sua ADR. O estado de cada um e as ADRs correspondentes estão no [status dos domínios](https://github.com/dufelizardo/mais_saude_publica/blob/main/docs/STATUS-DOS-DOMINIOS.md) e no [[índice de ADRs|ADR-Index]].
