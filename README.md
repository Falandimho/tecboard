# 🎟️ Tecboard

Aplicação front-end em **React** para cadastrar e visualizar eventos de tecnologia, organizados por tema.

🔗 **Deploy:** https://anthony-tecboard.vercel.app/

## ✨ Funcionalidades

- Formulário para criar um evento com nome, imagem de capa, data e tema
- Eventos agrupados por tema: front-end, back-end, devops, inteligência artificial, data science e cloud
- Um tema só aparece na tela quando tem pelo menos um evento cadastrado
- Cards de evento com capa, tema, data, título e descrição

## 🧰 Tecnologias

- React 19 (componentes funcionais e `useState`)
- JavaScript (ES6+)
- Vite
- CSS
- ESLint
- Deploy na Vercel

## 🧱 Estrutura

```
src/
├── components/   # Banner, FormularioDeEvento, CardEvento, Tema e campos do formulário
├── App.jsx       # estado dos eventos, lista de temas e agrupamento por tema
└── main.jsx      # ponto de entrada
```

## 🚀 Como rodar

Pré-requisito: Node.js 20 ou mais recente.

```bash
git clone https://github.com/Falandimho/tecboard.git
cd tecboard
npm install
npm run dev
```

A aplicação abre em http://localhost:5173.

## 📚 O que pratiquei

- Componentização e reaproveitamento de componentes
- Comunicação entre componentes via props e callbacks
- Estado com `useState` e renderização de listas com `map` e `filter`
- Formulários controlados
- Deploy contínuo na Vercel

Projeto desenvolvido durante a formação React da Alura.

---

👨‍💻 **Anthony Emanuel Lacerda** · [LinkedIn](https://www.linkedin.com/in/anthony-lacerda) · [GitHub](https://github.com/Falandimho)
