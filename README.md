# 📚 Estante Solidária

Site para **troca e doação de livros didáticos entre alunos** do Colégio Júlio Mesquita.
Projeto do Curso Técnico em Desenvolvimento de Sistemas (2026).

**Equipe:** João Victor, Miguel, Kauã e João Matheus.

## O problema

Todo ano muitos alunos compram livros didáticos que outros colegas já usaram e deixaram parados em casa.
Não existe um lugar simples na escola para saber quem tem o livro que você precisa.
A Estante Solidária reúne esses anúncios em um só lugar.

## Funcionalidades

| # | Funcionalidade | Situação |
|---|----------------|----------|
| 1 | Anunciar livro para doação ou troca (com validação dos campos) | ✅ Implementada |
| 2 | Buscar e filtrar livros por texto, disciplina, série e tipo | ✅ Implementada |
| 3 | Demonstrar interesse em um livro ("Quero este livro") | ✅ Implementada |
| 4 | Código de 4 números para o dono ver interessados, marcar como entregue ou remover | ✅ Implementada |
| 5 | Painel com números (anunciados, doações, trocas, entregues) | ✅ Implementada |
| 6 | Dados salvos no navegador (continuam após recarregar a página) | ✅ Implementada |

## Como executar

1. Baixe ou clone este repositório.
2. Abra o arquivo **`index.html`** em um navegador (Chrome, Edge ou Firefox).
3. Pronto! Não precisa instalar nada nem ter internet.

Para ver os testes automáticos, abra **`testes/testes.html`** no navegador.
(Opcional, com Node.js instalado: `node testes/testes.js`.)

Para voltar aos dados de exemplo: aba **Como funciona → Restaurar dados de exemplo**.

> Todos os nomes e anúncios de exemplo são **fictícios**.

## Tecnologias

- **HTML5**: estrutura das telas
- **CSS3**: visual e versão para celular (responsivo)
- **JavaScript** (sem bibliotecas): regras e interação
- **localStorage**: armazenamento dos dados no navegador

## Organização do código

```
estante_solidaria/
├── index.html          → página única com as 3 telas
├── css/style.css       → estilos (cores, layout, celular)
├── js/regras.js        → regras do sistema (validar, filtrar, pedidos, código)
├── js/dados.js         → salvar/carregar no navegador + dados fictícios
├── js/app.js           → controla a tela (menus, formulários, janela)
├── testes/
│   ├── testes.html     → abre os testes no navegador
│   └── testes.js       → 11 testes automáticos das regras
└── docs/
    ├── fluxograma.png  → fluxograma de navegação
    └── telas/          → capturas das telas
```

## Limites do projeto

- Não tem login: a segurança do anúncio é o código de 4 números.
- Os dados ficam só no navegador do computador usado (não há servidor).
- O site não envia mensagens; a entrega é combinada pessoalmente na escola.
