# Matriz de Evidências Profissionais

**Referência:** dezembro/2026  
**Escopo:** tecnologias e competências apresentadas no perfil público `5734Elias/5734Elias`.  
**Nota de transparência:** a presença de uma dependência isolada não comprova implementação funcional nem nível avançado, assim como a ausência em repositórios públicos não invalida experiência profissional privada. Este documento separa claramente o que já está **IMPLEMENTADO E PUBLICADO** na `main` do que está **EM MODERNIZAÇÃO** em Pull Requests abertos.

## 1. Implementado e Publicado (`main`)

| Competência | Evidência verificada (repositório, caminho, commit e CI) | Origem | Classificação | Status |
| :--- | :--- | :--- | :--- | :--- |
| React | `Curr-culo-v.2.0` (`cac6935`), `SISTEMA_DE_FINAN-AS_PESSOAIS` (`08cd3b1`), `Loja-de-doces-delicias` (`73219bf`), `Web_Tatoagem` (`9ebdec9`) | Código-fonte | Experiência prática demonstrada | **Publicado** |
| Next.js & TypeScript | `Currículo/frontend/next.config.ts` (`next@16.5.0`) e `tsconfig.json` em `Curr-culo-v.2.0` (`cac6935`) | Código-fonte | Experiência prática demonstrada | **Publicado** |
| JavaScript (ES6+) & Sass | `SISTEMA_DE_FINAN-AS_PESSOAIS` (`08cd3b1`), `Loja-de-doces-delicias`, `Web_Tatoagem` | Código-fonte | Experiência prática demonstrada | **Publicado** |
| Playwright & Axe (E2E / WCAG) | `Currículo/frontend/e2e/portfolio.spec.ts` e `.github/workflows/ci.yml` em `Curr-culo-v.2.0` ([CI pós-merge](https://github.com/5734Elias/Curr-culo-v.2.0/actions/runs/50307262493)) | Código-fonte / CI | Experiência prática demonstrada | **Publicado** |
| Vitest & Testing Library | 5 suítes com **23 testes aprovados** em `SISTEMA_DE_FINAN-AS_PESSOAIS/src/__tests__/` (`08cd3b1`, [CI pós-merge](https://github.com/5734Elias/SISTEMA_DE_FINAN-AS_PESSOAIS/actions/runs/50307348634)) | Código-fonte / CI | Experiência prática demonstrada | **Publicado** |
| Auditoria de Dependências (npm) | `npm audit --audit-level=high` e `npm audit --omit=dev --audit-level=high` com **0 vulnerabilidades** em `SISTEMA_DE_FINAN-AS_PESSOAIS/.github/workflows/ci.yml` (`08cd3b1`) | CI / AppSec | Prática aplicada em CI | **Publicado** |
| Java & Spring Boot (Baseline) | 21 arquivos `.java` e `crud-springboot/pom.xml` em `CRUD_springboot` (`77b0f2b`) | Código-fonte | Experiência prática demonstrada | **Publicado** |
| Spring Security & Hardening JWT | `JwtService.java` com `APP_JWT_SECRET` obrigatório (sem segredo fixo) e validação na inicialização em `CRUD_springboot` (`77b0f2b`, [CI](https://github.com/5734Elias/CRUD_springboot/actions/runs/50132513552)) | Código-fonte / AppSec | Experiência prática demonstrada | **Publicado** |
| JUnit & Spring Boot Test | `JwtServiceTest.java` e `SecurityIntegrationTest.java` (**8 testes aprovados** na `main` em `CRUD_springboot`, `77b0f2b`) | Código-fonte / CI | Experiência prática demonstrada | **Publicado** |
| GitHub Actions & Vercel | Workflows ativos em `Curr-culo-v.2.0`, `SISTEMA_DE_FINAN-AS_PESSOAIS` e `CRUD_springboot`; deploy automático Vercel em `Curr-culo-v.2.0` (`cac6935`) | CI/CD / Deploy | Ferramenta utilizada | **Publicado** |
| Python | 3 scripts em `automacao-outlook-python-main` (`de8ef90`), curso SENAI (60h), FapUnifesp | Código-fonte / Portfólio | Experiência prática demonstrada | **Publicado** |
| SQL Server / MySQL / PostgreSQL / Linux | Experiência declarada na FapUnifesp + curso Banco de Dados (SENAI, 120h) | Portfólio / Formação | Experiência profissional declarada | **Confirmado** |
| Fortinet (FCA 7.4 / FCF) | Certificações Fortinet Training Institute / SENAI | Portfólio | Certificação profissional | **Confirmado** |

## 2. Em Modernização (Pull Requests Abertos — Não Publicados na `main`)

| Repositório / PR | Tecnologias e Evoluções em Andamento | Status |
| :--- | :--- | :--- |
| `CRUD_springboot` ([PR #2](https://github.com/5734Elias/CRUD_springboot/pull/2)) | Atualização para **Java 21 LTS**, **Spring Boot 4.2.1**, **SpringDoc 3.3.0**, **Spring Boot Actuator** restrito, **JaCoCo**, console H2 desabilitado por padrão e testes complementares de segurança | **Em revisão (PR aberto)** |
