# consumo de energia

## Descrição

Aplicação web Full Stack desenvolvida para o gerenciamento e monitoramento de registros de consumo de energia. O sistema permite cadastrar usuários e registrar o consumo de energia, integrando uma interface web a uma API REST em Node.js e banco de dados MySQL.

## Tecnologias

* HTML
* CSS
* JS
* Node.js
* Express
* Cors
* MySQL / MariaDB (via XAMPP / phpMyAdmin)
* mysql2
* Thunder Client

## Passo a passo para testar o projeto

### 1. Pré-requisitos
Certifique-se de ter instalado em sua máquina:
* Node.js
* XAMPP
* Thunder Client (extensão do VS Code) ou Insomnia

### 2. Configurar o Banco de Dados
1. Inicie o módulo MySQL no painel do XAMPP.
2. Acesse o phpMyAdmin (`http://localhost/phpmyadmin`).
3. Abra o arquivo `docs/script.sql` deste repositório, copie o conteúdo e execute na aba SQL para criar o banco de dados e popular as tabelas iniciais.

### 3. Instalar Dependências e Rodar o Servidor
1. Clone este repositório ou baixe os arquivos:
```bash
git clone https://github.com
```

2. Acesse a pasta do projeto pelo terminal e instale os pacotes:
```bash
npm install
```

3. Verifique as credenciais do banco no arquivo `src/config/db.js` (`host`, `user`, `password` e `database`).

4. Inicie o servidor:
```bash
node server.js
```

5. Acesse a interface web no navegador em `http://localhost:3000`.

## Prints

### Usuários

* **Listar**
![Listar Usuários](listar_usuarios_energia.png)

* **Cadastrar**
![Cadastrar Usuário](cadastrar_usuarios_energia.png)

* **Atualizar**
![Atualizar Usuário](atualizar_usuarios_energia.png)

* **Excluir**
![Excluir Usuário](excluir_usuarios_energia.png)

---

### Usos de IA

* **Listar**
![Listar Usos](listar_consumo_energia.png)

* **Cadastrar**
![Cadastrar Uso](consumo_cadastrar.png)

* **Atualizar**
  
![Atualizar Uso](atualizar.png)


* **Excluir**
![Excluir Uso](consumo_excluir.png)

## Diagrama de classes
![Diagrama](diagrama.png)

