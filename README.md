# Accounts CLI 💳

Um sistema simples de gerenciamento de contas bancárias via linha de comando, desenvolvido em **Node.js**.  
Permite criar contas, consultar saldo, realizar depósitos e saques de forma interativa.

---

## 🚀 Funcionalidades
- Criar uma nova conta
- Consultar saldo
- Depositar valores
- Sacar valores
- Encerrar o programa

---

## 🛠️ Tecnologias utilizadas
- [Node.js](https://nodejs.org/)  
- [Inquirer](https://www.npmjs.com/package/inquirer) – para interação via CLI  
- [Chalk](https://www.npmjs.com/package/chalk) – para estilizar mensagens no terminal  
- [File System (fs)](https://nodejs.org/api/fs.html) – para manipulação de arquivos JSON que armazenam os dados das contas  

---

## 📂 Estrutura de arquivos
├── index.js          # Código principal
├── accounts/         # Pasta onde ficam os arquivos JSON das contas
│   └── exemplo.json  # Exemplo de conta criada
└── package.json

Exemplo de uso:
 O que você deseja fazer? (Use as setas para escolher)
❯ Criar conta
  Consultar Saldo
  Depositar
  Sacar
  Sair
