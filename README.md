# Calculadora Aritmética (Vue 3 + Vite)

Calculadora aritmética simples e reativa, construída com Vue 3 e Vite, como entrega de exercício.

## Funcionalidades

- Dois campos numéricos para inserir os valores;
- Um campo `<select>` para escolher a operação: adição, subtração, multiplicação e divisão;
- Cálculo **reativo**: o resultado é atualizado automaticamente a cada alteração, sem precisar clicar em nenhum botão;
- Tratamento de erro para divisão por zero e campos vazios/inválidos.

## Tecnologias

- [Vue 3](https://vuejs.org/) (Composition API + `<script setup>`)
- [Vite](https://vitejs.dev/)

## Como executar o projeto localmente

Pré-requisitos: [Node.js](https://nodejs.org/) (versão 18 ou superior) instalado.

```bash
# 1. Instalar as dependências
npm install

# 2. Rodar em modo de desenvolvimento
npm run dev
```

Depois, abra no navegador o endereço exibido no terminal (geralmente `http://localhost:5173`).

Para gerar a versão de produção:

```bash
npm run build
npm run preview
```

## Estrutura do projeto

```
calculadora-vue/
├── index.html
├── package.json
├── vite.config.js
├── src/
│   ├── main.js
│   ├── App.vue       # Componente da calculadora
│   └── style.css      # Estilos globais
└── README.md
```

## Como publicar no GitHub

```bash
git init
git add .
git commit -m "Calculadora aritmética com Vue 3"
git branch -M main
git remote add origin https://github.com/SEU-USUARIO/calculadora-vue.git
git push -u origin main
```

Depois, copie o link do repositório (ex: `https://github.com/SEU-USUARIO/calculadora-vue`) e envie pela plataforma.
