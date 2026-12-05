# EbookHub — Marketplace de E-books

Projeto inicial em React + TypeScript + Vite, com interface responsiva e identidade visual própria.

## Funcionalidades implementadas
- Página inicial e apresentação da marca
- Catálogo com cards de produtos
- Busca por nome, descrição e categoria
- Filtro por categoria
- Ordenação por preço
- Lista de favoritos (estado local durante a sessão)
- Sacola de compras (estado local durante a sessão)
- Botões de compra preparados para checkout individual da Kiwify
- Layout responsivo para desktop e celular

## Como executar
1. Instale o Node.js (versão LTS).
2. Extraia o ZIP e abra a pasta `ebookhub` no VS Code.
3. No terminal, execute:

```bash
npm install
npm run dev
```

4. Abra o endereço local informado pelo Vite.

## Configurar os links da Kiwify
Abra `src/App.tsx` e localize o array `products`. Em cada produto, substitua o valor `checkout` pelo link real do checkout correspondente, copiado da Kiwify.

Exemplo:
```ts
checkout: 'https://pay.kiwify.com.br/SEU_LINK_REAL'
```

Os links dos produtos 5 e 6 estão como `#` (demonstração) e devem ser substituídos quando esses produtos existirem.

## Importante
- Os preços e avaliações exibidos são demonstrativos. Atualize-os com os dados reais dos seus produtos.
- As imagens são referências ilustrativas carregadas do Unsplash; substitua pelas capas oficiais dos seus e-books.
- A sacola e os favoritos são apenas interações de demonstração e não persistem após recarregar a página.
- A finalização de cada compra deve ocorrer no checkout individual da Kiwify. A sacola não realiza pagamento combinado.
- Este projeto ainda não possui backend, autenticação ou painel administrativo conectado a banco de dados.
- Antes de publicar, revise os textos comerciais, políticas de privacidade, termos de uso e informações de contato.
