# Assinatura de Email Nexu

Este pacote publica um gerador de assinatura para GitHub Pages e Gmail.

## O que enviar para o GitHub

Envie estes itens:

- `index.html`
- `.nojekyll`
- pasta `assets`

Nao envie:

- `.chrome-profile`
- `Nexu-Designer-Pacote`
- arquivos `preview-*`

## Como publicar no GitHub Pages

1. Entre em https://github.com e crie um repositorio publico chamado `assinatura-nexu5`.
2. Clique em `Add file` > `Upload files`.
3. Envie `index.html`, `.nojekyll` e a pasta `assets`.
4. Clique em `Commit changes`.
5. Abra `Settings` > `Pages`.
6. Em `Build and deployment`, escolha `Deploy from a branch`.
7. Em `Branch`, selecione `main` e `/root`.
8. Clique em `Save`.

A URL ficara parecida com:

`https://SEU-USUARIO.github.io/assinatura-nexu5/`

## Como aplicar no Gmail

1. Abra a URL publicada no GitHub Pages.
2. Edite nome, funcao e telefone.
3. No campo `URL base dos assets`, coloque:

`https://SEU-USUARIO.github.io/assinatura-nexu5/assets`

4. Clique em `Copiar para Gmail`.
5. No Gmail, abra `Configuracoes` > `Ver todas as configuracoes` > `Geral` > `Assinatura`.
6. Crie uma assinatura nova ou edite a existente.
7. Cole com `Ctrl + V`.
8. Salve as alteracoes no fim da pagina.

## Links configurados

- Site: https://www.nexuconsultoria.com.br
- Endereco: Alphaville, Barueri - SP
- WhatsApp: gerado pelo telefone informado
- LinkedIn: https://www.linkedin.com/company/nexu-consultoria/posts/?feedView=all
- Instagram: https://www.instagram.com/nexuconsultoria/
- Facebook: https://www.facebook.com/nexuconsultoria/?locale=pt_BR

## Observacao sobre Gmail

O Gmail costuma remover imagens usadas como `background` e baguncar elementos posicionados por CSS. Por isso, a versao atual renderiza a assinatura como imagem fatiada em `860 x 250 px`, usando o layout aprovado visualmente: o fundo trabalhado fica preservado e telefone, site, endereco, redes e wordmark continuam clicaveis. Todas as linhas usam a mesma grade de colunas para evitar espacos brancos.

Importante: publique no GitHub Pages antes de copiar para o Gmail. A assinatura usa imagens hospedadas em `assets/slices`, porque imagens embutidas em base64 deixam a assinatura longa demais para o Gmail.
