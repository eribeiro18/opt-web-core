# opt-web-core — Documentação do projeto

> Documento único do projeto (substitui `docs/PROJECT_OVERVIEW.md`). Idioma: pt-BR. Conferido contra o código. Visão cruzada do ecossistema: `ARCHITECTURE.md` (repositório `opt-docs`).

## 1. Visão geral
Lib web compartilhada pelas APIs Optimus: **segurança JWT stateless**, CORS, OpenAPI/Swagger, envelope de resposta (`Response`/`ErrorDto`), DTOs utilitários e tratamento de erros.

- Tipo: lib (jar, com uma auto-configuração parcial). Posição: camada web/segurança de todas as APIs (`opt-config-api`, `opt-finance-api`, `opt-stock-api`, `opt-commerce-api`, `demo-api`). O token é emitido pela API de login (`/v1/login`, em `opt-config-api`); esta lib apenas **valida**.

## 2. Stack e dependências
| Item | Valor |
|---|---|
| Java | 25 |
| Spring Boot | 3.5.7 (`spring-boot-starter-parent`) |
| Coordenadas | `br.com.optimus:opt-web-core:0.0.2-SNAPSHOT` (**SNAPSHOT**) |
| Libs internas | nenhuma |
| Principais | `spring-boot-starter-web`, `spring-boot-starter-security`, `jjwt-api/impl/jackson` 0.12.5, `springdoc-openapi-starter-webmvc-ui` 2.8.14, `lombok`, `spring-boot-starter-test` |

## 3. Estrutura de pacotes/pastas
```
src/main/java/br/com/optimus/web/
├── config/
│   ├── WebSecurityConfig            # SecurityFilterChain (stateless, CSRF off)
│   ├── JWTAuthenticationFilter      # GenericFilterBean antes do UsernamePasswordAuthenticationFilter
│   ├── JwtTokenProvider             # parse/validação do JWT (HS), KEY, constantes de header
│   ├── commons/JsonUserProvider     # JWT → UserJwtDto (usado por CommonsController)
│   ├── CorsConfig                   # bean UrlBasedCorsConfigurationSource
│   ├── OpenApiConfig                # springdoc: esquema bearer-jwt, GroupedOpenApi
│   ├── PasswordEncoderConfig        # BCryptPasswordEncoder
│   └── OptimusWebAutoConfiguration  # registra só WebControllerAdvice
├── controller/
│   ├── CommonsController            # @Component: buildResponse(...), validateUser(auth)
│   └── advice/WebControllerAdvice   # @RestControllerAdvice
├── exception/ ValidationException, UnauthorizedException
├── record/ Response, ErrorDto, UserJwtDto
│   └── response/ StatusCardResponseDto, UniquenessResponseDto
└── util/EmailValidator
```

## 4. Padrões e convenções
- **Resposta padrão** `Response(List<?> response, Integer totalPages, Long totalRecords, List<ErrorDto> errors)`; item de erro `ErrorDto(String error)`. Resultado único é embrulhado em lista.
- `CommonsController.buildResponse(HttpStatus, Optional<?>)`, `buildResponse(HttpStatus, Optional<?>, totalPages, totalRecords)` (paginação) e `buildResponse(HttpStatus)` (corpo vazio). `Optional` vazio lança `ClassNotFoundException` (usado como "não encontrado").
- DTOs utilitários: `StatusCardResponseDto(total, active, inactive)` (cards de status; base do soft delete `active`) e `UniquenessResponseDto(available, message)` (checagem de unicidade).
- Exceções: `ValidationException` → 400; `UnauthorizedException` → 401 (ambas em `br.com.optimus.web.exception`).
- Records para DTOs; configuração por classes `@Configuration`; mistura de tabs/espaços no código.

### Como usar a lib numa API
1. Dependência: `br.com.optimus:opt-web-core:0.0.2-SNAPSHOT` (instalar localmente com `mvn install`).
2. Component scan de `br.com.optimus` na aplicação (necessário para `WebSecurityConfig`, `CorsConfig`, `OpenApiConfig`, `CommonsController`, `JsonUserProvider`, pois só `WebControllerAdvice` está auto-configurado).
3. **Obrigatório** em `application.yml`: `spring.application.name` e `spring.application.description` (lidos por `OpenApiConfig` sem default → falha na subida se ausentes). Opcional: variável de ambiente `titleApi` (título do Swagger).
4. Controllers em `br.com.optimus.api.controller` e rotas `/v1/**` (o `GroupedOpenApi` só varre esse pacote/prefixo).
5. Exemplo de controller:
```java
@RestController @RequestMapping("/v1/products")
class ProductController {
  private final CommonsController commons; private final ProductService service;
  @GetMapping("/{id}") @PreAuthorize("hasAuthority('STOCK_ROLE_READ')")
  ResponseEntity<Response> get(@PathVariable String id,
                               @RequestHeader("Authorization") String auth) throws Exception {
    UserJwtDto user = commons.validateUser(auth);          // idUser, idUnitOrg, idCompanyDefault
    return commons.buildResponse(HttpStatus.OK, service.find(id, user.idCompanyDefault()));
  }
}
```
6. Para erros de negócio: `throw new ValidationException("mensagem")` → `400 {"response":[{"error":"..."}]}`. `@Valid` falho → 400 com **lista crua** de `ErrorDto`.

## 5. Segurança
- Cadeia: sessão `STATELESS`, CSRF desabilitado; `permitAll` em `/swagger-ui/**`, `/swagger-ui.html`, `/v3/api-docs/**`, `/swagger-resources/**`, `/webjars/**` e **`/actuator/**`**; qualquer outra rota exige autenticação. `JWTAuthenticationFilter` roda antes de `UsernamePasswordAuthenticationFilter`.
- JWT: header `Authorization: Bearer <token>`, assinatura HMAC (`Keys.hmacShaKeyFor`, jjwt 0.12.5, `verifyWith`). **O segredo está hardcoded** como constante pública em `JwtTokenProvider` e versionado (valor não reproduzido neste documento).
- Claims lidas: `sub` (username), `idUser`, `idUnitOrg`, `idCompanyDefault`, `privileges` (lista de strings) → `UserJwtDto(username, idUser, idUnitOrg, idCompanyDefault, roles)`. Cada privilégio vira `SimpleGrantedAuthority` (sem prefixo adicional) → uso com `@PreAuthorize("hasAuthority('...')")`.
- Convenção de privilégios: `<MÓDULO>_ROLE_<AÇÃO>`, além de `ROLE_SYSTEM_ADMIN` e `ROLE_UNIT_MANAGER` (definidos nas APIs/emissor do token).
- Escopo por empresa: a API deve filtrar por `idCompanyDefault` obtido de `validateUser`; a lib não impõe.
- Falha de token: o filtro apenas loga em `debug`, limpa o contexto e segue; rotas protegidas respondem 403 sem corpo padronizado.
- `PasswordEncoderConfig` expõe `BCryptPasswordEncoder` (para a API de login/usuários).

## 6. Kafka
N/A.

## 7. Persistência
N/A.

## 8. API
Sem endpoints próprios. Swagger/OpenAPI das APIs: `/swagger-ui.html`, `/v3/api-docs` (esquema `bearer-jwt`; todas as operações recebem descrição "Protected path..." e respostas padrão).

## 9. Regras de negócio
N/A (apenas validação de e-mail por regex simples em `EmailValidator`).

## 10. Configuração
| Chave | Obrigatória | Uso |
|---|---|---|
| `spring.application.name` | sim | nome do grupo OpenAPI |
| `spring.application.description` | sim | descrição do OpenAPI |
| env `titleApi` | não | título (default "Optimus API") |
Não há propriedade para o segredo JWT, CORS ou rotas públicas (tudo hardcoded).

## 11. Build, execução e testes
```bash
mvn clean install
```
JDK 25 + Maven. Dependência `spring-boot-starter-test` presente, mas **sem testes**. Build não executado nesta documentação.

## 12. Estado atual e pendências
Implementado: validação JWT, advice, respostas padrão, Swagger. Pendente: segredo externalizado, CORS efetivo, entry point 401, handlers genéricos, testes.

## 13. Irregularidades conhecidas
| # | Severidade | Local | Problema | Correção sugerida | Status |
|---|---|---|---|---|---|
| 1 | **Crítica** | `JwtTokenProvider.SECRET` | Segredo JWT hardcoded (`public static final`) e versionado; qualquer pessoa forja token com qualquer privilégio | Ler de env/secret manager (`optimus.jwt.secret`); rotacionar o atual | aberto |
| 2 | Alta | `CorsConfig` | `allowedOriginPattern("*")` + `allowCredentials(true)`; o bean não é ligado ao `http.cors(...)` | Origens por propriedade; `.cors(withDefaults())` | aberto |
| 3 | Alta | `WebSecurityConfig` | `/actuator/**` totalmente público | Liberar só `health`/`info` | aberto |
| 4 | Média | `JWTAuthenticationFilter` | Erro de token só em `debug`; resposta 403 genérica sem corpo; ignora `/swagger-ui` e `/v3/api-docs` por prefixo | `AuthenticationEntryPoint` 401 padronizado | aberto |
| 5 | Média | `JsonUserProvider` / `CommonsController` | `throw new RuntimeException()` sem causa; `validateUser` lança `jakarta.validation.ValidationException` (≠ `br.com.optimus.web.exception.ValidationException` do advice; ainda por cima usando construtor `(msg, cause)`) → 500 | Unificar; lançar `UnauthorizedException` | aberto |
| 6 | Média | `WebControllerAdvice` | `handleMethodArgumentNotValid` devolve lista crua (≠ `Response`); sem handler genérico (`Exception`, `AccessDeniedException`→403); `ClassNotFoundException` usado como "não encontrado" | Handler padronizado; `NotFoundException` | aberto |
| 7 | Média | Tokens | Sem checagem explícita de `exp` além do parser, sem `iss/aud`; token parseado 2× por request (filtro + `validateUser`) | Usar `SecurityContext`/`@AuthenticationPrincipal` | aberto |
| 8 | Média | `OpenApiConfig` | `@Value` sem default para `spring.application.*` → falha de startup; `externalDocs` com e-mail pessoal fixo | Defaults; externalizar | aberto |
| 9 | Baixa | Geral | `EmailValidator` regex simples; `PasswordEncoderConfig` na lib; sem testes; auto-configuração parcial (resto via component scan); versão SNAPSHOT | Consolidar auto-config; testes | aberto |

## 14. Histórico/decisões e glossário
- Decisão: segurança e formato de resposta centralizados numa lib para uniformizar as APIs; autorização por privilégios no JWT (sem consulta ao banco a cada request).
- Glossário: **privileges/roles** = authorities do JWT; **idUnitOrg** = unidade organizacional; **idCompanyDefault** = empresa padrão do usuário (escopo de dados).
