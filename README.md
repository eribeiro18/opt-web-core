# opt-web-core

Lib web compartilhada das APIs Optimus: validação JWT, CORS, OpenAPI, `Response`/`ErrorDto` e tratamento de erros. **Tipo: lib.**

## Stack
Java 25 · Spring Boot 3.5.7 (web, security) · jjwt 0.12.5 · springdoc 2.8.14 · Maven · `br.com.optimus:opt-web-core:0.0.2-SNAPSHOT`.

## Pré-requisitos
JDK 25 e Maven. Sem Mongo/Kafka/Node.

## Configuração
A API consumidora deve ter component scan de `br.com.optimus` e definir `spring.application.name` e `spring.application.description`. Opcional: env `titleApi`. O segredo JWT é hardcoded na lib (irregularidade crítica registrada em `docs/PROJECT.md`).

## Build e testes
```bash
mvn clean install   # sem testes automatizados
```

## Porta e Swagger
N/A na lib; nas APIs: `/swagger-ui.html` e `/v3/api-docs` (esquema `bearer-jwt`).

## Dependências internas e interações
- Não depende de libs `opt-*`.
- Usada por todas as APIs; valida tokens emitidos por `/v1/login` (`opt-config-api`).

## Documentação
Veja [docs/PROJECT.md](docs/PROJECT.md).
