# TOTVS Leste | Templates de e-mail

HTMLs de e-mail marketing usados no RD Station Marketing, publicados com o GitHub Pages.

- Página inicial: https://gustavocasagrandetotvs.github.io/totvs-leste-email-templates/
- Exemplo de e-mail: https://gustavocasagrandetotvs.github.io/totvs-leste-email-templates/campanhas/2026-12/criacao-01/

## Estrutura

```
index.html                        página inicial com os e-mails separados por mês
campanhas/ANO-MES/NOME/index.html   um e-mail por pasta, ex.: campanhas/2026-12/criacao-01/
assets/images/                    imagens
assets/css/                       estilos
assets/fonts/                     fontes
```

## Adicionar uma campanha

1. Abra https://github.com/gustavocasagrandetotvs/totvs-leste-email-templates/new/main
2. No nome do arquivo, digite `campanhas/2026-12/criacao-05/index.html`, trocando o ano, o mês e o nome. Cada barra cria uma pasta.
3. Cole o HTML do e-mail.
4. Clique em **Commit changes** e confirme na branch `main`.
5. Aguarde alguns minutos e abra:
   `https://gustavocasagrandetotvs.github.io/totvs-leste-email-templates/campanhas/2026-12/criacao-05/`

Use letras minúsculas, números e hífens no nome da pasta, sem espaços nem acentos. O mês vai sempre com dois números (`2027-01`). A página inicial cria o mês e lista os e-mails novos automaticamente.

As pastas `campanhas/campanha-01` e `campanhas/campanha-02` só redirecionam os links antigos para `2026-12`.

## Imagens

Envie as imagens para `assets/images/` e use sempre o endereço completo no HTML, porque caminhos relativos não funcionam dentro de um e-mail:

```html
<img src="https://gustavocasagrandetotvs.github.io/totvs-leste-email-templates/assets/images/banner.png" alt="Descrição da imagem" width="600">
```

Prefira estilos dentro do próprio HTML (inline), já que muitos programas de e-mail ignoram CSS externo.

## Atenção

Este repositório é público. Não inclua listas de contatos, senhas, chaves de API ou informações confidenciais.
