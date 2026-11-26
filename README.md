# Dream On – Dashboard

Tela de dashboard da fintech **Dream On** (app de gestão financeira), feita com HTML e Tailwind CSS.

## Como abrir

Dê dois cliques no arquivo `index.html`. Não precisa de internet, servidor nem instalação: o CSS já está compilado em `css/style.css`.

## Estrutura

```
index.html          # estrutura da tela (HTML)
css/style.css       # CSS gerado pelo Tailwind (usado pelo index.html)
src/input.css       # entrada do Tailwind (@tailwind e componentes)
tailwind.config.js  # cores, fontes e identidade visual do Dream On
package.json        # scripts para recompilar o CSS
```

## Tecnologias

- HTML5 semântico
- Tailwind CSS 3 (classes utilitárias, layout responsivo com `sm:`, `md:` e `lg:`)
- Sem JavaScript

## Recompilar o CSS (opcional)

Só é necessário se alterar o HTML ou o `tailwind.config.js`.

```bash
npm install
npm run build
```

## Responsividade

- **Celular:** uma coluna, menu com rolagem horizontal e transações em lista compacta.
- **Tablet:** cartões de resumo lado a lado.
- **Desktop:** três colunas (saldo, transações, categorias e sonho).
