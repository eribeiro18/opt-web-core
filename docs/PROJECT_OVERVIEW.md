# opt-web-core

Lib web compartilhada pelas APIs: segurança JWT, CORS, OpenAPI, respostas e tratamento de erros.

## Componentes
- `WebSecurityConfig`: stateless, CSRF off, `swagger`/`actuator` liberados, demais exigem autenticação; `JWTAuthenticationFilter` antes do `UsernamePasswordAuthenticationFilter`.
- `JwtTokenProvider` / `JsonUserProvider`: valida JWT HS (claims `idUser`, `idUnitOrg`, `idCompanyDefault`, `privileges`) → `UserJwtDto`; privileges viram authorities (`@PreAuthorize`).
- `CommonsController`: `buildResponse(...)`, `validateUser(auth)`.
- `WebControllerAdvice`, `Response`, `ErrorDto`, `StatusCardResponseDto`, `UniquenessResponseDto`, `CorsConfig`, `OpenApiConfig`, `PasswordEncoderConfig`, `EmailValidator`.
- Auto-config registrada apenas para `WebControllerAdvice` (`OptimusWebAutoConfiguration`); o resto depende de component scan `br.com.optimus` das APIs.

## Irregularidades encontradas
| Sev. | Onde | Problema | Sugestão |
|---|---|---|---|
| **Crítica** | `JwtTokenProvider.SECRET` | Segredo JWT **hardcoded** em código (`public static final`) e versionado. Qualquer um forja token com qualquer privilégio. | Ler de env/secret manager (`optimus.jwt.secret`), rotacionar o atual. |
| Alta | `CorsConfig` | `allowedOriginPattern("*")` + `allowCredentials(true)`; o bean `UrlBasedCorsConfigurationSource` não é ligado ao `http.cors(...)` no `SecurityFilterChain`. | Origens por propriedade; chamar `.cors(withDefaults())`. |
| Alta | `WebSecurityConfig` | `/actuator/**` totalmente público. | Liberar só `health`/`info`. |
| Média | `JWTAuthenticationFilter` | Exceção de token inválido só vai pra `debug`; resposta vira 403 genérica sem corpo. Filtro ignora `/swagger-ui` por prefixo. | `AuthenticationEntryPoint` com 401 padronizado. |
| Média | `JsonUserProvider` | `throw new RuntimeException()` sem causa/mensagem; `CommonsController.validateUser` lança `jakarta.validation.ValidationException` (≠ `br.com.optimus.web.exception.ValidationException` tratado no advice) → vira 500. | Unificar exceções; lançar `UnauthorizedException`. |
| Média | `WebControllerAdvice` | `handleMethodArgumentNotValid` devolve lista crua (formato diferente de `Response`); não há handler genérico (`Exception`, `AccessDenied`→403, `ClassNotFoundException` usado como "not found" em `buildResponse`). | Handler padronizado; `NotFoundException`. |
| Média | Tokens | Sem `exp` verificado explicitamente além do parser, sem `iss/aud`; token é decodificado 2× por request (filtro + `validateUser`). | Usar `SecurityContext` (`@AuthenticationPrincipal UserJwtDto`) em vez de reparsear header. |
| Baixa | Geral | `EmailValidator` regex simples; `PasswordEncoderConfig` na lib mesmo sem login; sem testes; README vazio; mistura de tabs/espaços. | |
