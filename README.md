# Inventário Simples – Leitor de Código de Barras

Este é um **aplicativo web (PWA)** simples para realizar inventário de estoque usando a câmera do celular para leitura de código de barras.

## 🚀 Funcionalidades
- Leitura de código de barras (EAN/UPC/Code128/Code39) via câmera.
- Inserção de quantidade e custo unitário.
- Cálculo automático do valor total.
- Armazenamento local (localStorage).
- Exportação para CSV com colunas: `sku, ean, deposito, quantidade, custo_unit, total, data_ref, obs`.
- Pode ser adicionado à tela inicial do celular e usado como app.

---

## 📱 Como usar no celular
1. Acesse o link do GitHub Pages gerado pelo repositório.
2. Abra no navegador do celular (Chrome ou Safari).
3. Toque em **“Adicionar à tela inicial”**.
4. O app ficará disponível como um ícone na tela inicial.

---

## 🔧 Como hospedar no GitHub Pages

### 1. Criar um repositório
- Vá em [https://github.com](https://github.com) → **New Repository**.
- Nomeie (ex.: `inventario-estoque`) e deixe como **Public**.

### 2. Enviar o arquivo
- Clique em **Add file > Upload files** e envie o `inventario.html`.

### 3. Ativar o GitHub Pages
- Vá em **Settings > Pages**.
- Em **Branch**, escolha: `main` e pasta `/ (root)`.
- Clique em **Save**.

### 4. Acessar o link
- O GitHub gera um link como:
  ```
  https://SEU_USUARIO.github.io/inventario-estoque/inventario.html
  ```
- Esse será o link do app.

---

## 📂 Estrutura do repositório
```
📦 inventario-estoque
 ┣ 📜 inventario.html   ← código principal do app
 ┣ 📜 README.md         ← este guia
```

---

## 💡 Dica
- Se quiser usar com o **Bling**, exporte o CSV e importe no módulo **Importar saldos de estoque**.
- Para vários usuários, basta compartilhar o link do GitHub Pages.

---

Feito com ❤️ para facilitar seu inventário de estoque.
