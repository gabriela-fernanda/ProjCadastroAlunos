# 🧩 Projeto: Cadastro de Alunos — Spring Boot + Thymeleaf + MySQL

## 🎯 Objetivo
Desenvolver uma aplicação web completa utilizando **Spring Boot**, **Thymeleaf** e **Bootstrap**, aplicando corretamente o padrão **MVC (Model–View–Controller)**.  
O sistema realiza o **cadastro de alunos** (CRUD) e inclui a integração com o serviço **ViaCEP**, que preenche automaticamente o endereço a partir do CEP informado.

---

## ⚙️ Tecnologias Utilizadas
- **Java**
- **Spring Boot**
- **Spring Data JPA**
- **Thymeleaf**
- **Bootstrap**
- **MySQL**
- **ViaCEP API (serviço externo)**

---

## 🧱 Funcionalidades
- Cadastrar alunos (Nome, E-mail, Idade e Endereço completo)
- Buscar endereço automaticamente via CEP
- Listar todos os alunos
- Editar informações
- Excluir registros

---

## 🛠️ Como executar o projeto

### 1️⃣ Clonar o repositório
```bash
git clone https://github.com/gabriela-fernanda/ProjCadastroAlunos.git
````
### 2️⃣ Abrir no IntelliJ
- Abra o IntelliJ IDEA
- Vá em File → Open → selecione a pasta do projeto

### 3️⃣ Executar a aplicação
No IntelliJ, abra a classe:
```bash
Main.java
````
e clique em Run ▶️.

---

## 🧩 Estrutura do projeto
```bash
src/
 ├─ main/
 │  ├─ java/
 │  │  └─ org.example/
 │  │      ├─ controller/
 │  │      ├─ model/
 │  │      ├─ repository/
 │  │      ├─ service/
 │  │      └─ Main.java
 │  └─ resources/
 │       ├─ templates/
 │       │    ├─ alunos-form.html
 │       │    └─ alunos-lista.html
 │       └─ application.properties
````

---
## 🧭 Como usar a aplicação
### 1️⃣ Página inicial – Lista de Alunos
Ao iniciar o projeto, você será direcionado para a página principal, onde todos os alunos cadastrados são listados.
Nessa tela, você também encontra três ações principais:

- Novo Aluno: abre o formulário para cadastrar um novo aluno.

- Editar: permite alterar os dados de um aluno já existente.

- Excluir: remove permanentemente o aluno do sistema (após confirmação).

### 2️⃣ Cadastro de Aluno
Ao clicar em “+ Novo Aluno”, você será levado à página de cadastro.
Nela, basta preencher os campos de nome, email, idade e CEP.
Após digitar o CEP, clique em “Buscar” — o sistema automaticamente consulta o serviço da API ViaCEP e preenche os campos de logradouro, bairro, cidade e estado.
Quando terminar, clique em “Salvar” para registrar o aluno no banco de dados.

### 3️⃣ Edição e Exclusão
Na tabela de alunos, utilize os botões:

- 🟡 Editar: para atualizar informações de um aluno.

- 🔴 Excluir: para remover o aluno, com uma mensagem de confirmação antes da exclusão.

---

## 💻 Telas principais

### 🧾 Lista de alunos
![Lista de Alunos](imagens/tela-lista.png)

### 🧍‍♂️ Cadastro de aluno
![Cadastro de Alunos](imagens/tela-cadastro.png)
