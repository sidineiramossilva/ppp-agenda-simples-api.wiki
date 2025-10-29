# 🧪 Condições de Teste Baseadas na ISO 29119-3

### 📝 Contexto
As Condições de Teste foram definidas com base na análise da estrutura e documentação das regras de negócio da **API de Agendamento Simples**.
A API foi desenvolvido para permitir o agendamento de horários entre **clientes** e **prestadores de serviço**, de forma simples, rápida e segura.  

---

## ⚙️ Épico 1 – Gestão de Usuários

### User Story 1.1 - **Como usuário**, quero me cadastrar como prestador ou cliente para acessar o sistema.

| ID | Descrição  | Prioridade |
|----|--------------------------------|-------------|
| CT01 | Verificar se é possível cadastrar usuário com nome, senha e tipo obrigatórios. | 🔴 Alta |
| CT02 | Verificar se o sistema impede cadastro de usuários duplicados com mesmo nome. | 🔴 Alta |
| CT03 | Verificar se os campos obrigatórios não preenchidos retornam erro de validação. | 🔴 Alta |

---

### User Story 1.2 - **Como usuário**, quero realizar login para acessar funcionalidades protegidas.

| ID | Descrição da Condição de Teste | Prioridade |
|----|--------------------------------|-------------|
| CT01 | Validar login com nome e senha válidos se retorna token JWT. | 🔴 Alta |
| CT02 | Validar login com nome ou senha inválidos se retorna mensagem de erro. | 🔴 Alta |

---

### User Story 1.3 - **Como sistema**, quero garantir que apenas usuários autenticados acessem rotas protegidas.

| ID | Descrição da Condição de Teste | Prioridade |
|----|--------------------------------|-------------|
| CT01 | Verificar acesso negado a rotas protegidas sem token JWT. | 🔴 Alta |
| CT02 | Verificar acesso permitido com token JWT válido. | 🔴 Alta |

---

## 🧑‍💼 Épico 2 – Gestão de Atendentes

### User Story 2.1 - **Como prestador**, quero cadastrar atendentes para disponibilizar serviços.

| ID | Descrição | Prioridade |
|----|--------------------------------|-------------|
| CT01 | Validar que apenas usuários do tipo “prestador” podem cadastrar atendentes. | 🔴 Alta |
| CT02 | Verificar se os campo obrigatórios não preenchidos retornam erro de validação. | 🔴 Alta |
| CT03 | Validar retorno dos dados do atendente cadastrado com sucesso. | 🟡 Média |

---

### User Story 2.2 - **Como usuário**, quero consultar a lista de atendentes disponíveis.

| ID | Descrição | Prioridade |
|----|--------------------------------|-------------|
| CT01 | Verificar se é possível consultar lista completa de atendentes. | 🔴 Alta |
| CT02 | Validar que lista de atendentes é retornada mesmo sem filtros. | 🟡 Média |

---

## 👥 Épico 3 – Gestão de Clientes

### User Story 3.1 - **Como cliente**, quero cadastrar meus dados para agendar serviços.

| ID | Descrição | Prioridade |
|----|--------------------------------|-------------|
| CT01 | Validar que apenas usuários do tipo “cliente” podem cadastrar. | 🔴 Alta |
| CT02 | Verificar se os campo obrigatórios não preenchidos retornam erro de validação. | 🔴 Alta |
| CT03 | Validar retorno dos dados do cliente cadastrado com sucesso. | 🟡 Média |

---

### User Story 3.2 - **Como cliente**, quero consultar meus dados cadastrados.

| ID | Descrição | Prioridade |
|----|--------------------------------|-------------|
| CT01 | Validar que apenas o próprio cliente pode consultar seus dados. | 🔴 Alta |
| CT02 | Verificar retorno de erro quando cliente não existe. | 🔴 Alta |

---

## 🕒 Épico 4 – Gestão de Horários Disponíveis

### User Story 4.1 - **Como prestador**, quero cadastrar horários disponíveis para atendimento.

| ID | Descrição | Prioridade |
|----|--------------------------------|-------------|
| CT01 | Validar que apenas prestadores podem cadastrar horários disponíveis. | 🔴 Alta |
| CT02 | Verificar que data e hora não podem ser no passado. | 🔴 Alta |
| CT03 | Validar que não é permitido cadastrar horários duplicados para o mesmo atendente. | 🔴 Alta |
| CT04 | Verificar que o atendente informado esteja cadastrado. | 🔴 Alta |

---

### User Story 4.2 - **Como usuário**, quero consultar horários disponíveis de um atendente.

| ID | Descrição | Prioridade |
|----|--------------------------------|-------------|
| CT01 | Validar consulta de horários disponíveis retorna lista correta. | 🔴 Alta |
| CT02 | Verificar possibilidade de filtrar horários por atendente. | 🟡 Média |

---

## 📆 Épico 5 – Gestão de Agendamentos

### User Story 5.1 - **Como cliente**, quero agendar um horário disponível com um atendente.

| ID | Descrição | Prioridade |
|----|--------------------------------|-------------|
| CT01 | Validar que apenas clientes podem realizar agendamentos. | 🔴 Alta |
| CT02 | Verificar que só é possível agendar horários disponíveis. | 🔴 Alta |
| CT03 | Verificar que não é possível agendar datas passadas. | 🔴 Alta |
| CT04 | Validar que não seja permitidos agendamentos duplicados de data e horário para o mesmo atendente). | 🔴 Alta |
| CT05 | Verificar que o atendente informado esteja cadastrado. | 🔴 Alta |

---

### User Story 5.2 - **Como cliente**, quero consultar meus agendamentos realizados.

| ID | Descrição | Prioridade |
|----|--------------------------------|-------------|
| CT01 | Validar que cliente pode consultar apenas seus próprios agendamentos. | 🔴 Alta |
| CT02 | Verificar retorno correto da lista de agendamentos do cliente. | 🟡 Média |

---

## ⚖️ Regras Gerais de Negócio
*(Aplicáveis a todos os épicos e user stories)*

| ID | Descrição | Prioridade |
|----|--------------------------------|-------------|
| RG-CT01 | Validar que todas as rotas protegidas exigem autenticação JWT. | 🔴 Alta |
| RG-CT02 | Verificar que dados são armazenados apenas em memória (não persistentes após reinício). | 🟡 Média |
| RG-CT03 | Verificar que todos os cadastros realizam validação de campos obrigatórios. | 🔴 Alta |
| RG-CT04 | Validar que cada tipo de usuário tem acesso apenas às suas permissões. | 🔴 Alta |
| RG-CT05 | Validar que o sistema impede operações em datas passadas. | 🔴 Alta |
| RG-CT06 | Validar que o sistema impede duplicidade de registros (usuário, horário, agendamento). | 🔴 Alta |
