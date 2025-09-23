# Mapa Mental: React, Vite, Next.js e Ferramentas Relacionadas
- **React** 🧩
  - Biblioteca para construir interfaces de usuário.
  - Precisa de ferramentas extras para compilar JSX e organizar o projeto.

    - **JSX** ✨
      - Sintaxe que mistura JavaScript + HTML.
      - Convertido para `React.createElement` por ferramentas de build.

- **Ferramentas de Build** ⚡
  - Servem para compilar JSX/TS, empacotar arquivos e rodar servidor local.
  - Exemplos:
    - **Vite** 🚀
      - Rápido, simples, moderno.
      - Suporta React, Vue, Svelte etc.
    - **Webpack** 🛠️
      - Muito configurável, mas mais complexo.
    - **Parcel**
      - Zero configuração, menos popular hoje.
    - **CRA (Create React App)**
      - Era o padrão oficial do React, hoje desatualizado.

- **Frameworks em cima do React** 🏗️
  - Organizam o projeto com rotas, SSR, otimizações etc.
  - Exemplos:
    - **Next.js** 🌐
      - Framework completo para React.
      - Rotas automáticas, renderização no servidor, APIs integradas.
      - Usa **Webpack** (e migrando para Turbopack), não Vite.
    - **Remix**
      - Concorrente do Next.js, foca em renderização no servidor.
    - **Astro**
      - Não é exclusivo do React, mas permite usá-lo junto com outros frameworks.

---

## 📌 Analogia com .NET e C#
- **C#** → Linguagem.  
- **.NET** → Framework que roda C#.  
- **React** → Biblioteca (como o C#).  
- **Next.js** → Framework em cima do React (como o .NET em cima do C#).  
- **Vite/Webpack** → Ferramentas de build/compiladores (como MSBuild ou Roslyn no .NET).  

