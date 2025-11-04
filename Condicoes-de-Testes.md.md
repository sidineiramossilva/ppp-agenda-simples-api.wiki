# 🧪 Condições de Teste Baseadas na ISO 29119-3
<p align="leght">
  <a href="Home">
    <img src="https://img.shields.io/badge/%20Home-blue?style=for-the-badge" alt="Voltar à Home">
  </a>
</p>

As Condições de Teste foram definidas com base na análise da estrutura e documentação das regras de negócio da **API de Agendamento Simples**.
A API foi desenvolvido para permitir o agendamento de horários entre **clientes** e **prestadores de serviço**, de forma simples, rápida e segura.  

## 🧑‍💻 Épico 1 – Gestão de Usuários

### User Story 1.1 - **Como usuário**, quero me cadastrar como prestador ou cliente para acessar o sistema.

| ID | Descrição  | Prioridade |
|----|--------------------------------|-------------|
| CT01 | Cadastrar usuário com nome, senha e tipo prestador ou cliente, deve retornar 201 - Usuário cadastrado com sucesso | 🔴 Alta |
| CT02 | Cadastrar usuário com nome já utilizado, deve retornar 409 - Usuário já existe | 🔴 Alta |
| CT03 | Cadastrar usuário sem os campos obrigatórios preenchidos, deve retornar 400 - Campos obrigatórios nome, senha e tipo (prestador ou cliente) | 🔴 Alta |
| CT04 | Cadastrar usuário usando no campo nome injeção de código, deve retornar 400 - Usuário não cadastrado | 🔴 Alta |

##

### User Story 1.2 - **Como usuário**, quero realizar login para acessar funcionalidades protegidas.

| ID | Descrição da Condição de Teste | Prioridade |
|----|--------------------------------|-------------|
| CT01 | Fazer login com nome e senha válidos, dever retornar 200 - Login realizado com sucesso  | 🔴 Alta |
| CT02 | Fazer login com nome ou senha inválidos, deve retornar 401 - Usuário ou senha inválidos | 🔴 Alta |

##

## 🧑‍💼 Épico 2 – Gestão de Atendentes

### User Story 2.1 - **Como prestador**, quero cadastrar atendentes para disponibilizar serviços.

| ID | Descrição | Prioridade |
|----|--------------------------------|-------------|
| CT01 | Cadastrar atendente com token de cliente, dever retornar 403 - Acesso permitido apenas para prestador | 🔴 Alta |
| CT02 | Cadastrar atendente sem os campos obrigatórios preenchidos, deve retornar 400 - Campo nome obrigatório | 🔴 Alta |
| CT03 | Cadastrar atendente, dever retornar 201 - Atendente cadastrado com sucesso | 🔴 Alta |
| CT04 | Cadastrar atendente sem token informado, deve retornar 401 - Token não fornecido | 🔴 Alta |
| CT05 | Cadastrar atendente com token informado inválido, dever retornar 403 - Token inválido ou expirado | 🔴 Alta |

##

### User Story 2.2 - **Como usuário**, quero consultar a lista de atendentes disponíveis.

| ID | Descrição | Prioridade |
|----|--------------------------------|-------------|
| CT01 | Consultar lista de atendentes cadastros, deve retornar 200 - Apresentar a lista de atendentes | 🔴 Alta |

##

## 👥 Épico 3 – Gestão de Clientes

### User Story 3.1 - **Como cliente**, quero cadastrar meus dados para agendar serviços.

| ID | Descrição | Prioridade |
|----|--------------------------------|-------------|
| CT01 | Cadastrar cliente com token de prestador, deve retornar 403 - Acesso permitido apenas para cliente | 🔴 Alta |
| CT02 | Cadastrar cliente sem os campos obrigatórios preenchidos, deve retornar 400 - Campo nome obrigatório nome e telefone | 🔴 Alta |
| CT03 | Cadastrar cliente, deve retornar 201 - Cliente cadastrado com sucesso | 🔴 Alta |
| CT04 | Cadastrar cliente sem token informado, deve retornar 401 - Token não fornecido | 🔴 Alta |
| CT05 | Cadastrar cliente com token informado inválido, 403 - Token inválido ou expirado | 🔴 Alta |

##

### User Story 3.2 - **Como cliente**, quero consultar meus dados cadastrados.

| ID | Descrição | Prioridade |
|----|--------------------------------|-------------|
| CT01 | Consultar cliente cadastrado, deve retornar 200 - Apresentar os dados do cliente | 🔴 Alta |
| CT02 | Consultar cliente com token de prestador, deve retornar 403 - Acesso permitido apenas para cliente | 🔴 Alta |
| CT03 | Consultar cliente não cadastrado, deve retornar 404 - Cliente não encontrado | 🔴 Alta |
| CT04 | Consultar cliente sem token informado, deve retornar 401 - Token não fornecido | 🔴 Alta |
| CT05 | Consultar cliente com token informado inválido, deve retornar 403 - Token inválido ou expirado | 🔴 Alta |

---

## 🕒 Épico 4 – Gestão de Horários Disponíveis

### User Story 4.1 - **Como prestador**, quero cadastrar horários disponíveis para atendimento.

| ID | Descrição | Prioridade |
|----|--------------------------------|-------------|
| CT01 | Cadastrar horários com token de cliente, deve retornar 403 - Acesso permitido apenas para prestador | 🔴 Alta |
| CT02 | Cadastrar horário sem os campos obrigatórios preenchidos, deve retornar 400 - Campo obrigatório atendeID, data e hora | 🔴 Alta |
| CT03 | Cadastrar horário, deve retornar 201 - Horário cadastrado com sucesso | 🔴 Alta |
| CT04 | Cadastrar horário com data no passado, deve retornar 400 - Não é permitido cadastrar horários em datas passadas | 🔴 Alta |
| CT05 | Cadastrar horário duplicado para o mesmo atendente, deve retornar 409 - Horário já cadastrado para este atendente | 🔴 Alta |
| CT06 | Cadastrar horário para atendente não cadastrado, deve retornar 404 - Atendente não encontrado | 🔴 Alta |
| CT07 | Cadastrar horários sem token informado, deve retornar 401 - Token não fornecido | 🔴 Alta |
| CT08 | Cadastrar horários com token informado inválido, deve retornar 403 - Token inválido ou expirado | 🔴 Alta |

##

### User Story 4.2 - **Como usuário**, quero consultar horários disponíveis para atendimento.

| ID | Descrição | Prioridade |
|----|--------------------------------|-------------|
| CT01 | Consultar horários, deve retornar 200 - Apresentar a lista de horários | 🟡 Média |
| CT02 | Consultar horários por atendente, deve retornar 200 - Apresentar a lista de horários do atendente | 🟡 Média |

---

## 📆 Épico 5 – Gestão de Agendamentos

### User Story 5.1 - **Como cliente**, quero agendar um horário disponível com um atendente.

| ID | Descrição | Prioridade |
|----|--------------------------------|-------------|
| CT01 | Cadastrar agendamento, deve retornar 201 - Agendamento cadastrado com sucesso | 🔴 Alta |
| CT02 | Cadastrar agendamento com token de prestador, deve retornar 403 - Acesso permitido apenas para cliente | 🔴 Alta |
| CT03 | Cadastrar agendamento apenas de horários disponíveis, deve retornar 400 - Horário não disponível para este atendente | 🔴 Alta |
| CT04 | Cadastrar agendamento com data no passado, deve retornar 400 - Não é permitido agendar em datas passadas | 🔴 Alta |
| CT05 | Cadastrar agendamento duplicados de data e hora para o mesmo atendente, deve retornar 409 - Já existe agendamento para este atendente ou cliente neste horário | 🔴 Alta |
| CT06 | Cadastrar agendamento para atendente não cadastrado, deve retornar 404 - Atendente não encontrado | 🔴 Alta |
| CT07 | Cadastrar agendamento sem os campo obrigatórios preenchidos, deve retornar 400 - Campo obrigatório atendeID, data e hora | 🔴 Alta |
| CT08 | Cadastrar agendamento sem token informado, deve retornar 401 - Token não fornecido | 🔴 Alta |
| CT09 | Cadastrar agendamento com token informado inválido, deve retornar 403 - Token inválido ou expirado | 🔴 Alta |

##

### User Story 5.2 - **Como cliente**, quero consultar meus agendamentos realizados.

| ID | Descrição | Prioridade |
|----|--------------------------------|-------------|
| CT01 | Consultar apenas seus próprios agendamentos, deve retornar 200 - Apresentar a lista dos seu agendamentos | 🔴 Alta |
| CT02 | Cadastrar agendamento com token de prestador, deve retornar 403 - Acesso permitido apenas para cliente | 🟡 Média |
| CT03 | Consultar agendamento sem token informado, deve retornar 401 - Token não fornecido | 🔴 Alta |
| CT04 | Consultar agendamento com token informado inválido, deve retornar 403 - Token inválido ou expirado | 🔴 Alta |
