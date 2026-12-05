# FinTech · Resumo do mês

Tela **Resumo do mês** do projeto **Fintech** (FIAP · ADS · Fase 4 "View"), feita com **HTML** e **Tailwind CSS**.

A tela mostra o saldo do mês, o cartão do usuário, os indicadores (recebimentos, gastos, investido e último gasto), o gráfico de gastos por semana, as últimas movimentações e a meta em destaque. O layout é responsivo: no celular o menu vira uma barra no topo e os cards ficam em uma coluna.

## Destaques da interface

- Botão de **olho** para ocultar/mostrar os valores, como nos apps de banco (feito só com HTML + Tailwind, usando uma variante própria `oculto:` criada com `@custom-variant`)
- **Notificações** no sino, abrindo com a tag `<details>` (sem JavaScript)
- **Calendário de meses** no seletor de mês (no celular aparece só o botão do calendário, do lado do sino): ele abre os 12 meses do ano, com bolinha verde/vermelha mostrando se o mês fechou no azul ou no vermelho. O calendário e o sino usam `<details name="painel-topo">`, então abrir um fecha o outro (sem JavaScript)
- **Atalhos rápidos**, **dica do mês** e **extrato** com ícones por categoria
- Cartão que **abre em leque** e ganha um **brilho** ao passar o mouse (`group-hover:`)
- **Animações** de entrada, barras do gráfico que crescem e anel da meta que se desenha (`@keyframes` no `@theme`), desligadas para quem prefere menos movimento (`motion-reduce:`)
- No celular, **barra de navegação inferior** igual a app de banco e seção **Meus cartões** com cartão que vira (frente e verso, efeito 3D)
- O **olho fica sempre à mão**: no computador ele fica no cabeçalho, do lado do sininho; no celular fica na barra do topo e, quando a página rola, o fundo verde some e só ficam flutuando o símbolo com o nome FinTech (numa pílula de vidro transparente) e as bolinhas douradas do olho e do GP (*scroll-driven animation* no `input.css`)

## Como abrir

Abra o arquivo **`dist/index.html`** no navegador (duplo clique).
O `index.html` da raiz também abre a tela automaticamente.

## Tecnologias

- HTML5 semântico
- Tailwind CSS v4 (Tailwind CLI)
- Identidade visual própria definida no `@theme` do arquivo `src/input.css` (cores, fonte, arredondamento e sombra)

## Estrutura

```
fintech-fase4/
├── src/
│   └── input.css        → arquivo de entrada do Tailwind (identidade visual)
├── dist/                → site final
│   ├── index.html       → a tela Resumo do mês
│   ├── css/styles.css   → CSS gerado pelo Tailwind
│   └── images/logo.svg  → logo da FinTech
├── index.html           → atalho que abre dist/index.html
└── package.json         → Tailwind usado no projeto + script de build
```

## Como rodar o Tailwind (para editar)

Não precisa disso para **ver** a tela (o CSS já está pronto em `dist/css/styles.css`). Só para **mudar** o visual:

```
npm install
npm run build
```

O `npm install` baixa o Tailwind listado no `package.json` (cria a pasta `node_modules`, que não vai para o GitHub). O `npm run build` fica observando o HTML e atualiza o `dist/css/styles.css` a cada alteração.

## Autor

Gustavo Pereira · 1TDS · FIAP 2026
