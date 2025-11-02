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
| CT01 | Validar cadastro de usuário com nome, senha e tipo prestador ou cliente, deve cadastrado com sucesso. | 🔴 Alta |
| CT02 | Verificar se o sistema impede cadastro de usuários duplicados com mesmo nome. | 🔴 Alta |
| CT03 | Verificar se os campos obrigatórios não preenchidos deve retornam erro de validação. | 🔴 Alta |
| CT04 | Validar cadastro de usuário preenchedo no campo tipo qualquer informação diferente de prestador ou cliente, deve retornam erro de validação. | 🔴 Alta |
| CT05 | Validar cadastro de usuário preenchedo no campo nome informações invalidas, deve retornam erro de validação. | 🔴 Alta |

##

### User Story 1.2 - **Como usuário**, quero realizar login para acessar funcionalidades protegidas.

| ID | Descrição da Condição de Teste | Prioridade |
|----|--------------------------------|-------------|
| CT01 | Validar login com nome e senha válidos se retorna token JWT. | 🔴 Alta |
| CT02 | Validar login com nome ou senha inválidos se retorna mensagem de erro. | 🔴 Alta |

##

## 🧑‍💼 Épico 2 – Gestão de Atendentes

### User Story 2.1 - **Como prestador**, quero cadastrar atendentes para disponibilizar serviços.

| ID | Descrição | Prioridade |
|----|--------------------------------|-------------|
| CT01 | Validar que usuários com o tipo diferente de prestador não podem cadastrar atendentes. | 🔴 Alta |
| CT02 | Verificar se os campos obrigatórios não preenchidos retornam erro de validação. | 🔴 Alta |
| CT03 | Validar atendente cadastrado com sucesso. | 🔴 Alta |
| CT04 | Validar cadastro de atendente sem token informado, deve retornam erro de validação. | 🔴 Alta |
| CT05 | Validar cadastro de atendente com token informado invalido, deve retornam erro de validação. | 🔴 Alta |

##

### User Story 2.2 - **Como usuário**, quero consultar a lista de atendentes disponíveis.

| ID | Descrição | Prioridade |
|----|--------------------------------|-------------|
| CT01 | Verificar se é possível consultar lista completa de atendentes. | 🔴 Alta |

##

## 👥 Épico 3 – Gestão de Clientes

### User Story 3.1 - **Como cliente**, quero cadastrar meus dados para agendar serviços.

| ID | Descrição | Prioridade |
|----|--------------------------------|-------------|
| CT01 | Validar que usuários com o tipo diferente de cliente não podem cadastrar atendentes. | 🔴 Alta |
| CT02 | Verificar se os campo obrigatórios não preenchidos retornam erro de validação. | 🔴 Alta |
| CT03 | Validar cliente cadastrado com sucesso. | 🔴 Alta |
| CT04 | Validar cadastro de cliente sem token informado, deve retornam erro de validação. | 🔴 Alta |
| CT05 | Validar cadastro de cliente com token informado invalido, deve retornam erro de validação. | 🔴 Alta |

##

### User Story 3.2 - **Como cliente**, quero consultar meus dados cadastrados.

| ID | Descrição | Prioridade |
|----|--------------------------------|-------------|
| CT01 | Validar que usuários do tipo cliente podem consultar os dados do cliente. | 🔴 Alta |
| CT02 | Validar que usuários com o tipo diferente de cliente não podem consultar os dados do cliente. | 🔴 Alta |
| CT03 | Verificar retorno de erro quando cliente não existe. | 🔴 Alta |
| CT04 | Validar consulta de cliente sem token informado, deve retornam erro de validação. | 🔴 Alta |
| CT05 | Validar consulta de cliente com token informado invalido, deve retornam erro de validação. | 🔴 Alta |

---

## 🕒 Épico 4 – Gestão de Horários Disponíveis

### User Story 4.1 - **Como prestador**, quero cadastrar horários disponíveis para atendimento.

| ID | Descrição | Prioridade |
|----|--------------------------------|-------------|
| CT01 | Validar que usuários com o tipo diferente de prestador não podem cadastrar horários disponíveis. | 🔴 Alta |
| CT02 | Validar horários disponíveis cadastrado com sucesso. | 🔴 Alta |
| CT03 | Verificar que data e hora não podem ser no passado. | 🔴 Alta |
| CT04 | Validar que não é permitido cadastrar horários duplicados para o mesmo atendente. | 🔴 Alta |
| CT05 | Verificar que o atendente informado esteja cadastrado. | 🔴 Alta |
| CT06 | Validar cadastro de horários sem token informado, deve retornam erro de validação. | 🔴 Alta |
| CT07 | Validar cadastro de horários com token informado invalido, deve retornam erro de validação. | 🔴 Alta |

##

### User Story 4.2 - **Como usuário**, quero consultar horários disponíveis para atendimento.

| ID | Descrição | Prioridade |
|----|--------------------------------|-------------|
| CT01 | Validar consulta de horários disponíveis retorna lista correta. | 🔴 Alta |
| CT02 | Verificar possibilidade de filtrar horários por atendente. | 🟡 Média |

---

## 📆 Épico 5 – Gestão de Agendamentos

### User Story 5.1 - **Como cliente**, quero agendar um horário disponível com um atendente.

| ID | Descrição | Prioridade |
|----|--------------------------------|-------------|
| CT01 | Validar agendamento realizado com sucesso. | 🔴 Alta |
| CT02 | Validar que usuários com o tipo diferente de cliente não podem realizar agendamento. | 🔴 Alta |
| CT03 | Verificar que só é possível agendar horários disponíveis. | 🔴 Alta |
| CT04 | Verificar que não é possível agendar datas passadas. | 🔴 Alta |
| CT05 | Validar que não seja permitidos agendamentos duplicados de data e horário para o mesmo atendente. | 🔴 Alta |
| CT06 | Verificar que o atendente informado esteja cadastrado. | 🔴 Alta |
| CT07 | Verificar se os campo obrigatórios não preenchidos retornam erro de validação. | 🔴 Alta |
| CT08 | Validar agendamento sem token informado, deve retornam erro de validação. | 🔴 Alta |
| CT09 | Validar agendamento com token informado invalido, deve retornam erro de validação. | 🔴 Alta |

##

### User Story 5.2 - **Como cliente**, quero consultar meus agendamentos realizados.

| ID | Descrição | Prioridade |
|----|--------------------------------|-------------|
| CT01 | Validar que cliente pode consultar apenas seus próprios agendamentos. | 🔴 Alta |
| CT02 | Validar que usuários com o tipo diferente de cliente não podem consultar os agendamentos. | 🟡 Média |
| CT03 | Validar consulta de agendamento sem token informado, deve retornam erro de validação. | 🔴 Alta |
| CT04 | Validar consulta de agendamento com token informado invalido, deve retornam erro de validação. | 🔴 Alta |
