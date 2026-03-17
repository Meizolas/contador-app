# 🔢 Contador Angular

> Atividade de reposição de aula — 16/03

![Contador App](https://github.com/user-attachments/assets/cd94c897-c273-46eb-af27-e248e658ad76)

---

## 📋 Sobre o Projeto

Aplicação de contador desenvolvida em **Angular** como atividade de reposição de aula. O contador permite aumentar e diminuir um valor numérico, exibindo o resultado em tempo real na tela.

---

## ✅ Requisitos da Atividade

- [x] Começa em **0**
- [x] Botão para **aumentar** o valor
- [x] Botão para **diminuir** o valor
- [x] Mostra o **valor atual** na tela

---

## 🚀 Como Rodar

### Pré-requisitos

- Node.js instalado
- Angular CLI instalado (`npm install -g @angular/cli`)

### Instalação
```bash
# Entrar na pasta do projeto
cd contador-app

# Instalar dependências
npm install

# Rodar o projeto
ng serve
```

Acesse: **http://localhost:4200**

---

## 🗂️ Estrutura dos Arquivos
```
contador-app/
└── src/
    └── app/
        ├── app.ts        # Lógica do componente
        ├── app.html      # Template HTML
        └── app.css       # Estilos dark mode
```

---

## ⚙️ Tecnologias

| Tecnologia | Versão |
|------------|--------|
| Angular    | 19+    |
| TypeScript | 5+     |
| Node.js    | 24+    |

---

## 👨‍💻 Funcionalidades

- **Aumentar** — incrementa o valor em +1
- **Diminuir** — decrementa o valor em -1
- **Resetar** — volta o valor para 0
- **Indicador visual** — exibe "Valor Positivo", "Valor Negativo" ou "Neutro"
- **Cores dinâmicas** — ciano para positivo, vermelho para negativo

---

*Atividade entregue em substituição à aula do dia 16/03*
