# Onboarding e Desenvolvimento

Guia prático para rodar o projeto localmente e entender o fluxo de contribuição.

## Stack

- **Java 17+ / Spring Boot 4.0.3**, Maven (`mvnw`/`mvnw.cmd` — não precisa Maven instalado à parte)
- **PostgreSQL** em todos os ambientes (dev, testes, prod) — ver [[ADR-0010-Fluxo-de-Branches-e-Pipeline]]
- Pacote raiz: `com.edufelizardo.maissaudepublica`
- Profiles Spring: `dev`, `test`, `prod` (`application-{profile}.properties`)

## Rodando localmente

```bash
# cria o banco local (uma vez só)
createdb -U postgres saudepublica_dev

# roda a aplicação com o profile de dev
./mvnw spring-boot:run -Dspring-boot.run.profiles=dev
```

A aplicação sobe em `http://localhost:8080`.

## Rodando com Docker

```bash
docker build -t msp-app .
docker run -p 8080:8080 \
  -e SPRING_PROFILES_ACTIVE=prod \
  -e DATABASE_URL=jdbc:postgresql://<host>:5432/<banco> \
  -e DATABASE_USERNAME=<usuario> \
  -e DATABASE_PASSWORD=<senha> \
  msp-app
```

## Documentação interativa (Swagger)

Com a aplicação no ar: `http://localhost:8080/swagger-ui.html` (UI) e
`http://localhost:8080/v3/api-docs` (spec OpenAPI cru).

## Testes

| Suíte | Local | Como rodar |
|---|---|---|
| **JUnit** | `src/test/java` — roda in-process, sem precisar da aplicação de pé | `./mvnw test` |
| **Robot Framework** | `test/robot/` — 118 casos de aceitação, roda de fora pra dentro via HTTP contra a aplicação real | ver `test/robot/README.md` |

Os dois rodam automaticamente na pipeline em qualquer PR para `qaa`, `homologacao` ou `main` (ver
seção seguinte) — não é preciso rodar manualmente antes de abrir o PR, mas rodar localmente
primeiro economiza um ciclo de CI se algo estiver quebrado.

## Fluxo de branches e pipeline de CI/CD

Fluxo de promoção linear: **`developer` → `qaa` → `homologacao` → `main`** (prod). Detalhes
completos e o histórico da decisão em [[ADR-0010-Fluxo-de-Branches-e-Pipeline]]; melhorias
futuras em avaliação em [[ADR-0011-Backlog-Fase-2]].

- **`developer`**: branch de trabalho. Todo `push` roda o gate rápido (build + JUnit).
- **PR para `qaa`, `homologacao` ou `main`**: roda o gate completo — build + JUnit +  imagem
  Docker real sobe junto de um PostgreSQL efêmero + suíte Robot Framework (118 casos) contra a
  aplicação de pé. Só depois disso o PR pode ser mergeado.
- **Proteção de branch**: `qaa`, `homologacao` e `main` exigem os checks `test` e
  `robot-acceptance` passando, sem exceção — nem para o dono do repositório
  (`enforce_admins: true`).
- **Aprovação obrigatória para terceiros**: qualquer PR de alguém que não seja o dono do
  repositório também precisa de 1 aprovação humana, nas 4 branches (`developer` incluída).
- **Auto-merge**: uma vez aberto o PR, `gh pr merge --auto` liga o merge automático assim que os
  checks obrigatórios passarem — não precisa ficar clicando "Merge".
- **Deploy real** (Render) só dispara em push/merge direto na `main` — nunca em PR ainda não
  mergeado.

### Passo a passo para contribuir

1. Parta de `developer` atualizada.
2. Faça as alterações, rode `./mvnw test` localmente.
3. Abra PR para `qaa` (ou direto para a branch de destino da mudança).
4. Aguarde o gate (`test` + `robot-acceptance`) passar — acompanhe na aba Actions do GitHub.
5. Merge (automático, se `--auto` estiver ligado, ou manual depois que os checks passarem).
6. Repita o PR na sequência `qaa` → `homologacao` → `main` para promover a mudança até produção.

## Mais documentação

- [[ADR-Index|Decisões de arquitetura (ADRs)]]
- [[Documentacao-da-API]]
- [[DER-Atual]] — schema real do banco hoje
- [[DER-Futuro-Proposto]] — modelo de dados clínico proposto (roadmap)
