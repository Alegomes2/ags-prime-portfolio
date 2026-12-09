# Portfólio — Alexandre Gomes

Portfólio profissional de desenvolvimento Full Stack, automações e agentes de IA, com projetos em React, Node.js, TypeScript e n8n.

**Site ao vivo:** https://ags-prime-portfolio.vercel.app/

**GitHub:** https://github.com/Alegomes2

## O que é

Este repositório é o código do meu portfólio pessoal: uma página que apresenta meus principais projetos, com descrição, tecnologias, imagens, links para o repositório e para a demonstração de cada um. O formulário de contato usa EmailJS.

## Projetos em destaque

### DevBurguer

Aplicação Full Stack de hamburgueria: cardápio, carrinho, autenticação, pedidos e painel administrativo.

- Frontend: https://github.com/Alegomes2/devburguer-interface
- Backend: https://github.com/Alegomes2/DevBurguer-Api
- Demo: https://devburguer-interface-lovat.vercel.app/
- Stack: React 19, Node.js, Express, PostgreSQL, Sequelize

### Gestiva

Plataforma SaaS de gestão e automação inteligente, em desenvolvimento. Anteriormente chamada FlowAI SaaS.

- Repositório: https://github.com/Alegomes2/gestiva
- Stack: React 19, TypeScript, Vite, Tailwind CSS, shadcn/ui, TanStack Query, Zod
- Status: pausado — interrompido para focar no sistema de agendamento (AGS Barbearia), o primeiro produto comercial

### AGS Barbearia

Sistema fullstack de agendamentos para barbearia: site público com fluxo de agendamento, painel administrativo (agenda, clientes/planos, relatórios) e API REST em Node.js/Express + Firebase/Firestore, com reserva transacional sem conflitos e autenticação por papel.

- API (pública): https://github.com/Alegomes2/ags-barbearia-api
- Site e painel administrativo: repositórios privados (`ags-barbearia-site` e `ags-barbearia-admin`)
- Stack: Node.js, Express, Firebase/Firestore, Firebase Auth, HTML/CSS/JavaScript

### TaskFlow

Aplicação de gestão de tarefas com autenticação: cadastro/login, CRUD de tarefas por usuário e rotas protegidas.

- Frontend: https://github.com/Alegomes2/taskflow-frontend
- API: https://github.com/Alegomes2/taskflow-api
- Stack: React 19, Node.js, Express, MongoDB, Mongoose, JWT

### n8n-lead-capture-ai

Automação de captação de leads com IA: busca estabelecimentos no Google Maps, padroniza e deduplica os dados, qualifica com IA e cadastra no CRM do Notion.

- Repositório: https://github.com/Alegomes2/n8n-lead-capture-ai
- Stack: n8n, HasData, Groq AI, Notion API

## Stack

Verificada em `package.json`:

- React 19
- Vite 7
- Tailwind CSS 3.4
- Framer Motion
- Three.js, tsparticles e Vanta
- Lucide React e React Icons
- EmailJS (formulário de contato)

## Como rodar

```bash
npm install
npm run dev
```

Outros scripts verificados em `package.json`:

```bash
npm run build    # vite build
npm run lint     # eslint .
npm run preview  # vite preview
```

Não há script de testes neste projeto. O formulário de contato depende da configuração do EmailJS — os dados dessa configuração não estão documentados neste README.

## Status — o que ainda falta confirmar

- **Atualização do site:** o site ao vivo ainda apresenta o projeto como "FlowAI SaaS" (`src/data/projects.js`, imagens em `public/projects/flowai/` com arquivos `flowia-*.png`). É preciso trocar o nome para Gestiva e corrigir as imagens antes de divulgar o portfólio como atualizado.
- **Nome do pacote:** o `package.json` ainda tem `"name": "dev-lab"` — vale corrigir para `ags-prime-portfolio`.
- **Configuração do EmailJS:** quais variáveis/serviço são necessários para o formulário de contato funcionar.

---
