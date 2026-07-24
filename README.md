# 🎯 Sistema de Help Desk

> **Versão:** 1.0.0  
> **Status:** Em Desenvolvimento  
> **Data:** 27 de Julho de 2026

---

## 📖 Sobre o Projeto

Sistema de Help Desk que integra **3 endpoints** (Chamados, Técnicos e Interações) em um frontend único. O sistema permite que usuários comuns abram chamados de suporte e que o time de TI gerencie, responda e resolva esses chamados.

### 🔥 Diferencial: Propriedade Derivada

A **prioridade do chamado** é calculada automaticamente com base no tempo desde a última interação:

| Tempo sem resposta | Prioridade |
|-------------------|------------|
| `< 24h` | Normal |
| `24h – 72h` | Atenção |
| `> 72h` | Crítico |

**A prioridade NUNCA é editada manualmente!** Ela é sempre recalculada automaticamente pelo sistema.

---

## 📁 Estrutura do Projeto
sistema-helpdesk/
├── backend/
│ └── db.json # Banco de dados (JSON Server)
├── frontend/
│ ├── css/
│ │ └── style.css # Estilos globais (tema escuro)
│ ├── html/
│ │ ├── index.html # Listagem de chamados (solicitante)
│ │ ├── admin.html # Administração (time de TI)
│ │ └── tecnicos.html # CRUD de técnicos
│ └── js/
│ ├── api.js # Requisições HTTP + calcularPrioridade()
│ ├── chamados.js # Lógica de chamados
│ ├── admin.js # Lógica administrativa
│ └── tecnicos.js # CRUD de técnicos
├── .gitignore
├── package.json
└── README.md

text

---

## 🛠️ Tecnologias Utilizadas

### Backend
| Tecnologia | Versão | Finalidade |
|------------|--------|------------|
| Node.js | v18.x ou superior | Ambiente de execução |
| JSON Server | ^0.17.4 | API REST mock |
| NPM | 9.x | Gerenciador de pacotes |

### Frontend
| Tecnologia | Versão | Finalidade |
|------------|--------|------------|
| HTML5 | - | Estrutura das páginas |
| CSS3 | - | Estilização (tema escuro) |
| JavaScript | ES6+ | Lógica do sistema |
| SweetAlert2 | ^11.0.0 | Modais interativos |
| Chart.js | ^4.4.0 | Gráficos (opcional) |

### ❌ Tecnologias NÃO Permitidas
- ❌ NÃO utilizar Bootstrap, Tailwind, jQuery
- ❌ NÃO utilizar Angular, React, Vue
- ❌ NÃO utilizar métodos `Map` ou `Set`
- ❌ NÃO utilizar `fetch().then()` (usar `async/await`)
- ❌ NÃO utilizar `var` (usar `let` e `const`)

### ✅ Práticas Obrigatórias
- ✅ CSS puro com variáveis (`:root`)
- ✅ Flexbox e CSS Grid
- ✅ `async/await` em requisições
- ✅ Arrow functions
- ✅ Template literals
- ✅ Destructuring
- ✅ Comentários em português

---

## 📦 Instalação e Configuração

### Pré-requisitos
- Node.js instalado (v18.x ou superior)
- Git Bash (para Windows)
- NPM ou Yarn

### Passo a Passo

1. **Clone o repositório**
```bash
git clone https://github.com/mour1zak/sistema-helpdesk.git
cd sistema-helpdesk