# EbookHub

Loja virtual de e-books criada com React, TypeScript e Vite.

## Publicar no GitHub Pages

Este projeto já está configurado para um repositório chamado **EbookHub**.

1. Crie um repositório público no GitHub com o nome `EbookHub`.
2. Extraia este ZIP e envie todos os arquivos e pastas para a branch `main` do repositório.
3. No GitHub, abra **Settings → Pages**.
4. Em **Build and deployment → Source**, selecione **GitHub Actions**.
5. Acesse a aba **Actions** e aguarde o workflow `Deploy EbookHub` terminar com sucesso.
6. O site ficará disponível em:

   `https://SEU-USUARIO.github.io/EbookHub/`

### Se o repositório tiver outro nome

Abra `vite.config.ts` e altere:

```ts
base: '/EbookHub/',
```

para o nome exato do seu repositório, por exemplo:

```ts
base: '/minha-loja/',
```

Se estiver publicando em um repositório especial de domínio pessoal (`SEU-USUARIO.github.io`), use `base: '/'`.

## Executar localmente

Requer Node.js instalado.

```bash
npm install
npm run dev
```

Para gerar a versão de produção:

```bash
npm run build
```

## Antes de colocar a loja no ar

- Substitua os links de checkout de demonstração pelos links reais de cada produto na Kiwify.
- Revise nomes, descrições, preços, capas e demais informações dos e-books.
- O carrinho e os favoritos deste protótipo funcionam apenas no navegador e não possuem banco de dados.
- O checkout e a entrega dos e-books são feitos pela Kiwify; o site não processa pagamentos.
- O painel administrativo, login e integração com Supabase ainda precisam ser desenvolvidos.

## Tecnologias

- React
- TypeScript
- Vite
- CSS
- GitHub Actions / GitHub Pages
- Kiwify (links de checkout)
