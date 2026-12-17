# Política de Segurança, Privacidade e Rollback do Perfil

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

## 5. Procedimento de Rollback (Distinção por Camada)
Um rollback seguro no GitHub exige distinguir o que é versionado no Git do que é configuração da plataforma, sempre inspecionando o histórico atual antes de agir:

1. **Reversão de Pull Request:** utilizar **Revert** na interface do PR ou `git revert -m 1 <merge_commit_sha>` em uma nova branch + PR, preservando o histórico sem `force push`.
2. **Restauração pontual de arquivos:** quando apenas um arquivo precisa retornar a uma versão anterior sem desfazer commits posteriores, usar `git checkout <commit_sha> -- <caminho_do_arquivo>` em branch isolada.
3. **Reversão de metadados de repositórios (`Description`, `Homepage`, `Topics`):** não são rastreados pelo Git; exigem restauração manual na aba *About* ou via GitHub CLI/API com base na tabela antes/depois registrada.
4. **Restauração da ordem dos projetos fixados (Pins) e perfil (`Bio`, `Avatar`, `Social`):** configurações da conta GitHub fora do Git; devem ser restauradas manualmente em `https://github.com/5734Elias` e `https://github.com/settings/profile`.
5. **Alterações posteriores ao commit original:** nunca prometer retorno exato ao estado anterior sem verificar commits e configurações aplicadas após o marco de referência.
