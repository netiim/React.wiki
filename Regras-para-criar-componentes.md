# 📌 Regras básicas para criar componentes React

Quando trabalhamos com **React**, existem algumas regras simples que ajudam a evitar erros e manter o código limpo.  
Aqui estão as 3 principais:

---

## 1. Sempre retornar um único elemento
Todo componente React precisa **retornar apenas um elemento raiz**.  
Isso significa que você não pode devolver dois elementos irmãos soltos.

✅ Exemplo correto:
```jsx
function App() {
  return (
    <div>
      <h1>Olá!</h1>
      <p>Bem-vindo ao meu app.</p>
    </div>
  );
}
```
❌ Exemplo errado:
```jsx
function App() {
  return (
    <h1>Olá!</h1>
    <p>Bem-vindo ao meu app.</p>
  );
}

```
🚨 **Erro que aparece se não seguir:**  
`Adjacent JSX elements must be wrapped in an enclosing tag`

---

## 2. Fechar todas as tags
No JSX, **toda tag precisa ser fechada**.  
Mesmo as que no HTML podem ficar abertas (ex: `<img>`, `<input>`), no React devem terminar com `/`.

✅ Exemplo correto:
```jsx
<img src="logo.png" alt="Logo" />
<input type="text" />
```
❌ Exemplo errado:
```jsx
<img src="logo.png">
<input type="text">
```
🚨 **Erro que aparece se não seguir:**  
`Expected corresponding JSX closing tag for...`

---

## 3. Usar camelCase na maioria das coisas
Em JSX, atributos seguem a convenção **camelCase**.  
Isso vale para propriedades de estilo e eventos.

✅ Exemplo correto:
```jsx
<button onClick={handleClick} style={{ backgroundColor: "blue" }}>
  Clique aqui
</button>
```
❌ Exemplo errado:
```jsx
<button onclick={handleClick} style={{ background-color: "blue" }}>
  Clique aqui
</button>
```
# 🚨 Erro que aparece se não seguir:
- **O React ignora o atributo ou gera aviso no console.
- **O estilo não é aplicado ou o evento não funciona.
# ✅ Resumindo
- **Retorne sempre um único elemento** → use `<div>` ou `<>...</>` (fragmentos) para agrupar.  
- **Feche todas as tags** → JSX é mais rígido que HTML.  
- **Use camelCase** para atributos → `onClick`, `backgroundColor`, `className`.  
