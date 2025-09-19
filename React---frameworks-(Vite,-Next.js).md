# React e Vite

## 1. O que é o React?
O **React** é uma biblioteca JavaScript criada pelo Facebook para construir interfaces de usuário.  
👉 Ele é só **código JavaScript** – não vem com nada pronto para rodar no navegador além da própria biblioteca.

Se você pegar o React puro e colocar em uma página HTML com um `<script>` (importando via CDN), ele funciona.  
Só que você perde várias coisas modernas, como:

- **Import/export (ES Modules)**
- **JSX** (a sintaxe parecida com HTML que o React usa)
- **Hot Reloading** (atualizar a tela sem recarregar a página toda)
- **Otimizações de build** (para deixar o código rápido em produção)

Por isso entram ferramentas como o **Vite**.

---

## 2. O que é o Vite?
O **Vite** é um **bundler + dev server** moderno. Ele serve para:

- Rodar um **servidor local** rápido, que compila o React em tempo real.  
- Converter **JSX** em código JavaScript puro.  
- **Empacotar** todos os seus arquivos (HTML, CSS, JS, imagens) em um código otimizado para produção.  
- Usar recursos modernos como **importações dinâmicas** e **TypeScript** sem dor de cabeça.  

⚡ Em resumo: o **Vite** é uma ferramenta que deixa o React usável de forma profissional e produtiva.

---

## 3. Quais as alternativas ao Vite?

### 🔹 Clássicas (mais antigas):
- **Webpack** → O mais famoso e usado por muito tempo. Muito poderoso, mas mais difícil de configurar.  
- **Parcel** → Zero configuração, parecido com o Vite, mas menos popular hoje.  
- **Create React App (CRA)** → Era o padrão oficial para iniciar projetos React, mas hoje está meio “aposentado” porque é mais lento e menos flexível.  

### 🔹 Mais modernas / frameworks completos:
- **Next.js** → Framework baseado em React, focado em aplicações web completas (SSR, rotas, API junto).  
- **Remix** → Concorrente do Next.js, com foco em renderização no servidor.  
- **Astro** → Não é exclusivo do React, mas permite usar React dentro dele junto com outros frameworks.  

---

## 4. Preciso sempre usar Vite ou similares?
Não. Você pode:
- Rodar React direto no navegador via  
  ```html
  <script src="https://unpkg.com/react/umd/react.development.js"></script>
