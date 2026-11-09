# Onboarding e Desenvolvimento

> Gerado a partir do [`README.md`](https://github.com/dufelizardo/mais_saude_publica/blob/main/README.md) do repositório; se algo divergir, vale o de lá.

Guia prático para rodar o projeto e entender o fluxo de contribuição. O índice de toda a documentação está em [`docs/README.md`](https://github.com/dufelizardo/mais_saude_publica/blob/main/docs/README.md).

## Rodando localmente

Requer PostgreSQL (ver [ADR-0010](ADR-0010-Fluxo-de-Branches-e-Pipeline) —
o projeto usa Postgres em todos os ambientes, dev incluso).

```bash
# cria o banco local (uma vez só)
createdb -U postgres saudepublica_dev

# roda a aplicação com o profile de dev
./mvnw spring-boot:run -Dspring-boot.run.profiles=dev
```

A aplicação sobe em `http://localhost:8080` por padrão.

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

## Testes

- **JUnit** (`src/test/java`, roda in-process contra a aplicação): `./mvnw test`
- **Robot Framework** (`test/robot/`, roda de fora pra dentro contra a aplicação real, no padrão LKDF):
  testes de aceitação da **API** (via HTTP) e do **frontend** (via navegador, Browser library —
  [ADR-0077](ADR-0077-Testes-De-Frontend-Com-Robot-Framework)). Ver [test/robot/README.md](https://github.com/dufelizardo/mais_saude_publica/blob/main/test/robot/README.md)

## Branches e pipeline de CI/CD

Fluxo de promoção `developer → qaa → homologacao → main` (prod), com gate automatizado (build + JUnit +
suíte Robot Framework) antes de cada promoção — detalhes em
[ADR-0010](ADR-0010-Fluxo-de-Branches-e-Pipeline).

## Como uma entrega acontece

1. **Desenho em texto** do item (domínio ou fatia), aprovado antes do código.
2. **Branch a partir da `developer`**, com a ADR, a migração do Flyway (`ddl-auto=validate`), os testes JUnit (inclusive com a segurança ligada), os testes Robot de API e de tela e a documentação viva ([`STATUS-DOS-DOMINIOS.md`](https://github.com/dufelizardo/mais_saude_publica/blob/main/docs/STATUS-DOS-DOMINIOS.md), [`MAPA-DE-DOMINIOS.md`](https://github.com/dufelizardo/mais_saude_publica/blob/main/docs/MAPA-DE-DOMINIOS.md), [`PENDENCIAS.md`](https://github.com/dufelizardo/mais_saude_publica/blob/main/docs/PENDENCIAS.md), o índice das ADRs e o inventário do esquema).
3. **PR para a `developer`**, com o CI verde (build, JUnit, Robot de interface, CodeQL).
4. **Promoção** `developer → qaa → homologacao → main` só quando a release é pedida, com a versão do `pom.xml` incrementada ([`VERSIONING.md`](https://github.com/dufelizardo/mais_saude_publica/blob/main/VERSIONING.md)); a tag e a release saem sozinhas.
