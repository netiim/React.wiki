# Comparação: display no CSS

| Valor de `display` | Como funciona | Exemplos típicos | Quando usar |
|---------------------|---------------|------------------|-------------|
| **block**           | Ocupa toda a largura disponível e força quebra de linha. | `<div>`, `<p>`, `<h1>` | Quando quiser um elemento que separe seções e ocupe a linha inteira. |
| **inline**          | Ocupa apenas o espaço do conteúdo e não força quebra de linha. | `<span>`, `<a>`, `<strong>` | Quando quiser destacar texto ou manter elementos na mesma linha. |
| **flex**            | Cria um *flex container* que organiza os filhos em linha ou coluna, com alinhamento fácil. | Layouts de menus, cards lado a lado, barra de navegação. | Quando precisar alinhar ou distribuir elementos em 1 dimensão (linha **ou** coluna). |
| **grid**            | Cria um *grid container* que organiza os filhos em linhas **e** colunas. | Layouts de páginas, dashboards, galerias. | Quando precisar de layouts em 2 dimensões (linhas **e** colunas ao mesmo tempo). |

---

## 📌 Resumindo
- Use **block** para estrutura simples (parágrafos, seções).  
- Use **inline** para texto e elementos pequenos na mesma linha.  
- Use **flex** para alinhar facilmente elementos em linha ou coluna.  
- Use **grid** para criar layouts complexos com linhas e colunas.  