# Política de Segurança e Privacidade do Perfil

**Referência:** dezembro/2026

## 1. Privacidade e Dados Pessoais
- Nenhuma credencial, token, chave de API, endereço residencial, telefone pessoal, documento ou e-mail privado é versionado neste repositório.
- O arquivo `avatar.jpg` é mantido exclusivamente nas configurações do perfil do GitHub (não versionado no repositório público) e foi auditado previamente sem metadados EXIF/XMP/IPTC/GPS.
- Repositórios privados e informações internas corporativas não são expostos nem referenciados.

## 2. Segurança de Ativos Visuais (`assets/banner.svg`)
- XML estático e UTF-8.
- Sem tags `<script>`, manipuladores de evento (`onload`, `onclick`, etc.), `<foreignObject>` ou referências a URLs externas.

## 3. Recursos Externos
- Badges (`img.shields.io`) e cards de estatísticas (`github-readme-stats.vercel.app`) são servidos via proxy Camo do GitHub.
- Os recursos nativos do GitHub permanecem como fonte oficial em caso de indisponibilidade ou defasagem de cache dos cards externos.

## 4. Segurança Operacional de Versionamento
- Alterações seguem fluxo de branch isolada e Pull Request, sem `force push` na branch `main`.
- Verificação TLS (`http.sslVerify`) nunca é desabilitada.
