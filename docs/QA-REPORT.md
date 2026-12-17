# Relatório de Controle de Qualidade por Evidências (v2.1 → v2.2)

**Implementador:** Antigravity  
**Baseline publicado em `main`:** `3fb639b860c3448f9952559c8e9ac70060d43994` (PR `#2`)  
**Revisão independente pré-merge (PR #2):** **NÃO EXECUTADA** (nenhuma revisão externa registrada no GitHub antes do merge; o diff do PR `#2` e o commit `3fb639b` permanecem disponíveis para **revisão retrospectiva** do Claude Code)  
**Data de atualização:** 2026-12-17

> **Nota de governança:** revisão retrospectiva (pós-merge) não substitui revisão preventiva (pré-merge). Seu objetivo é identificar achados residuais e gerar correções em novas branches, sem reescrever o histórico publicado.

| ID | Objetivo | Ambiente | Método | Resultado esperado | Resultado observado | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| QA-01 | Preservação da v1.1 (`HEAD`) antes da v2.1 | GitHub API (`main`) | Leitura do SHA de `main` | `533283f8cf88b3f87ee399f655371d2eb1a7b2c1` | `533283f8cf88b3f87ee399f655371d2eb1a7b2c1` confirmado | **APROVADO** |
| QA-02 | Integridade e segurança de `assets/banner.svg` | Local (Python XML/Regex) | Parser XML + varredura de scripts/URLs | XML válido, zero scripts/eventos/links externos | Validado em execução automatizada | **APROVADO** |
| QA-03 | Privacidade em `README.md`, `README.en.md` e `docs/` | Local (Python Regex) | Varredura de e-mails, telefones, tokens e `avatar.jpg` | Zero vazamentos | Validado em execução automatizada | **APROVADO** |
| QA-04 | Links externos e internos (PT e EN) | Rede / HTTP | Requisição HTTP em todas as URLs | HTTP 200 nos destinos públicos (LinkedIn 999 esperado) | 16/16 destinos HTTP 200 + LinkedIn 999 | **APROVADO** |
| QA-05 | Renderização visual na branch/PR `feat/professional-profile-v2.1` | Chrome / GitHub UI | Inspeção visual PT/EN, banner clicável, contraste e mobile | Renderização íntegra sem overflow ou links quebrados | Validado no PR `#2` | **APROVADO** |
| QA-06 | Revisão independente pré-merge (Gate 6 do PR #2) | Pull Request `#2` | Revisão externa (Claude Code) | Parecer independente registrado antes do merge | Não registrada no GitHub antes do merge; encaminhada para revisão retrospectiva | **NÃO EXECUTADO** |
| QA-07 | Validação pós-publicação da v2.1 (Gate 10) | `https://github.com/5734Elias` | Inspeção após merge `3fb639b` (desktop + mobile `390×844`) | Perfil público refletindo v2.1, PT/EN, banner clicável, `docs/`, avatar e 6 pins na ordem | Confirmado ao vivo após merge `3fb639b` | **APROVADO** |
| QA-08 | Auditoria estática de código dos 6 projetos fixados (Fase 1 v2.2) | Clones locais (`--depth 1`, leitura) | Inspeção de arquivos de teste, `package.json`, `pom.xml` e configurações | Coerência entre competências declaradas e código real | Identificou 0 arquivos de teste em `SISTEMA_DE_FINAN-AS_PESSOAIS` e `CRUD_springboot`; corrigido na matriz e nos READMEs | **APROVADO** |
