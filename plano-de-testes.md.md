# 🧪 Plano e Estratégia de Testes Adaptada

<p align="leght">
  <a href="Home">
    <img src="https://img.shields.io/badge/%20Home-blue?style=for-the-badge" alt="Voltar à Home">
  </a>
</p>

Baseado na ISO-29119-3

## 1. Épico e Estimativa Geral de Esforço em Testes

| Épico | Esforço |
|---------|-------------|
| Gestão de Usuários | Alto  |
| Gestão de Atendentes | Médio |
| Gestão de Clientes | Médio |
| Gestão de Horários Disponíveis | Médio |
| Gestão de Agendamentos | Alto |

## 2. User Stories e Estimativa de Esforço em Testes

🧑‍💻 Épico 1: Gestão de Usuários

| Código| Descrição | Esforço |
|---------|-------------|--------|
| US1.1 | Como usuário quero me cadastrar como prestador ou cliente para acessar o sistema. | Alto |
| US1.2 | Como usuário quero realizar login para acessar funcionalidades protegidas. | Alto |

##

🧑‍💼 Épico 2: Gestão de Atendentes

| Código| Descrição | Esforço |
|---------|-------------|--------|
| US2.1 | Como prestador quero cadastrar atendentes para disponibilizar serviços. | Alto |
| US2.2 | Como usuário, quero consultar a lista de atendentes disponíveis. | Médio |

##

👥 Épico 3: Gestão de Clientes

| Código| Descrição | Esforço |
|---------|-------------|--------|
| US3.1 | Como cliente quero cadastrar meus dados para agendar serviços. | Alto |
| US3.2 | Como cliente quero consultar meus dados cadastrados. | Médio |

##

🕒 Épico 4: Gestão de Horários Disponíveis

| Código| Descrição | Esforço |
|---------|-------------|--------|
| US4.1 | Como prestador quero cadastrar horários disponíveis para atendimento. | Alto |
| US4.2 | Como usuário, quero consultar horários disponíveis para atendimento. | Médio |

##

📆 Épico 5: Gestão de Agendamentos

| Código| Descrição | Esforço |
|---------|-------------|--------|
| US5.1 | Como cliente quero agendar um horário disponível com um atendente. | Alto |
| US5.2 | Como cliente quero consultar meus agendamentos realizados. | Médio |

## 3. Condições de Testes e Camadas

US 1.1 - Como usuário quero me cadastrar como prestador ou cliente para acessar o sistema.

| ID | Condição | Resultado Esperado | Camada |
|----|----------|--------------------|--------|
| CT01 | Cadastrar usuário com nome, senha e tipo prestador ou cliente | 201 - Usuário cadastrado com sucesso | API |
| CT02 | Cadastrar usuário com nome já utilizado | 409 - Usuário já existe | API |
| CT03 | Cadastrar usuário sem os campos obrigatórios preenchidos | 400 - Campos obrigatórios nome, senha e tipo (prestador ou cliente) | API |
| CT04 | Cadastrar usuário usando no campo nome injeção de código | 400 - Usuário não cadastrado | API |

##

US1.2 - Como usuário quero realizar login para acessar funcionalidades protegidas.

| ID | Condição | Resultado Esperado | Camada |
|----|----------|--------------------|--------|
| CT01 | Fazer login com nome e senha válidos | 200 - Login realizado com sucesso | API |
| CT02 | Fazer login com nome ou senha inválidos | 401 - Usuário ou senha inválidos | API |

##

US2.1 - Como prestador quero cadastrar atendentes para disponibilizar serviços.

| ID | Condição | Resultado Esperado | Camada |
|----|----------|--------------------|--------|
| CT01 | Cadastrar atendente com token de cliente | 403 - Acesso permitido apenas para prestador | API  |
| CT02 | Cadastrar atendente sem os campos obrigatórios preenchidos | 400 - Campo nome obrigatório | API  |
| CT03 | Cadastrar atendente | 201 - Atendente cadastrado com sucesso | API  |
| CT04 | Cadastrar atendente sem token informado | 401 - Token não fornecido | API  |
| CT05 | Cadastrar atendente com token informado inválido | 403 - Token inválido ou expirado | API  |

##

US2.2 - Como usuário quero consultar a lista de atendentes disponíveis.

| ID | Condição | Resultado Esperado | Camada |
|----|----------|--------------------|--------|
| CT01 | Consultar lista de atendentes cadastros | 200 - Apresentar a lista de atendentes | API |

##

US3.1 - Como cliente quero cadastrar meus dados para agendar serviços.

| ID | Condição | Resultado Esperado | Camada |
|----|----------|--------------------|--------|
| CT01 | Cadastrar cliente com token de prestador | 403 - Acesso permitido apenas para cliente | API  |
| CT02 | Cadastrar cliente sem os campos obrigatórios preenchidos | 400 - Campo nome obrigatório nome e telefone | API  |
| CT03 | Cadastrar cliente | 201 - Cliente cadastrado com sucesso | API |
| CT04 | Cadastrar cliente sem token informado | 401 - Token não fornecido | API  |
| CT05 | Cadastrar cliente com token informado inválido | 403 - Token inválido ou expirado | API  |

##

US3.2 - Como cliente quero consultar meus dados cadastrados.

| ID | Condição | Resultado Esperado | Camada |
|----|----------|--------------------|--------|
| CT01 | Consultar cliente cadastrado | 200 - Apresentar os dados do cliente | API |
| CT02 | Consultar cliente com token de prestador | 403 - Acesso permitido apenas para cliente | API  |
| CT03 | Consultar cliente não cadastrado | 404 - Cliente não encontrado | API |
| CT04 | Consultar cliente sem token informado | 401 - Token não fornecido | API  |
| CT05 | Consultar cliente com token informado inválido | 403 - Token inválido ou expirado | API  |

---

US4.1 - Como prestador quero cadastrar horários disponíveis para atendimento.

| ID | Condição | Resultado Esperado | Camada |
|----|----------|--------------------|--------|
| CT01 | Cadastrar horários com token de cliente | 403 - Acesso permitido apenas para prestador | API  |
| CT02 | Cadastrar horário sem os campos obrigatórios preenchidos | 400 - Campo obrigatório atendeID, data e hora | API  |
| CT03 | Cadastrar horário | 201 - Horário cadastrado com sucesso | API |
| CT04 | Cadastrar horário com data no passado | 400 - Não é permitido cadastrar horários em datas passadas | API  |
| CT05 | Cadastrar horário duplicado para o mesmo atendente | 409 - Horário já cadastrado para este atendente | API |
| CT06 | Cadastrar horário para atendente não cadastrado | 404 - Atendente não encontrado | API |
| CT07 | Cadastrar horários sem token informado | 401 - Token não fornecido | API  |
| CT08 | Cadastrar horários com token informado inválido | 403 - Token inválido ou expirado | API  |

##

US4.2 - Como usuário quero consultar horários disponíveis para atendimento.

| ID | Condição | Resultado Esperado | Camada |
|----|----------|--------------------|--------|
| CT01 | Consultar horários | 200 - Apresentar a lista de horários | API |
| CT02 | Consultar horários por atendente | 200 - Apresentar a lista de horários do atendente | API |

---

US5.1 - Como cliente quero agendar um horário disponível com um atendente.

| ID | Condição | Resultado Esperado | Camada |
|----|----------|--------------------|--------|
| CT01 | Cadastrar agendamento | 201 - Agendamento cadastrado com sucesso | API |
| CT02 | Cadastrar agendamento com token de prestador | 403 - Acesso permitido apenas para cliente | API |
| CT03 | Cadastrar agendamento apenas de horários disponíveis | 400 - Horário não disponível para este atendente | API |
| CT04 | Cadastrar agendamento com data no passado | 400 - Não é permitido agendar em datas passadas | API |
| CT05 | Cadastrar agendamento duplicados de data e hora para o mesmo atendente | 409 - Já existe agendamento para este atendente ou cliente neste horário | API |
| CT06 | Cadastrar agendamento para atendente não cadastrado | 404 - Atendente não encontrado | API |
| CT07 | Cadastrar agendamento sem os campo obrigatórios preenchidos | 400 - Campo obrigatório atendeID, data e hora | API  |
| CT08 | Cadastrar agendamento sem token informado | 401 - Token não fornecido | API  |
| CT09 | Cadastrar agendamento com token informado inválido | 403 - Token inválido ou expirado | API  |

##

US5.2 - Como cliente quero consultar meus agendamentos realizados.

| ID | Condição | Resultado Esperado | Camada |
|----|----------|--------------------|--------|
| CT01 | Consultar apenas seus próprios agendamentos | 200 - Apresentar a lista dos seu agendamentos | API |
| CT02 | Consultar agendamento com token de prestador | 403 - Acesso permitido apenas para cliente | API |
| CT03 | Consultar agendamento sem token informado | 401 - Token não fornecido | API  |
| CT04 | Consultar agendamento com token informado inválido | 403 - Token inválido ou expirado | API  |

## 4. Missões de Teste Exploratório

Testar os verbos HTTP (POST e GET) para validar o comportamento dos endpoints.

## 5. Testes Não-Funcionais

| Tipo | Teste | Resultado Esperado |
|------|-------|--------------------|
| Segurança | O sistema deve usar tokens JWT para autenticação | O sistema autentica usuários por meio de tokens JWT válidos e rejeita tokens expirados ou inválidos |
| Carga | Testar como o login se comporta em um pico de 500 acessos simultâneos | O sistema mantém estabilidade e respostas corretas, sem falhas ou degradação significativa. |

## 6. Automação de Testes

| ID | Condição | Resultado Esperado | Camada |
|----|----------|--------------------|--------|
| US1.1 | Como usuário quero me cadastrar como prestador ou cliente para acessar o sistema | Usuário cadastrado com sucesso | API |
| US1.2 | Como usuário quero realizar login para acessar funcionalidades protegidas | Login realizado com sucesso | API |
| US2.1 | Como prestador quero cadastrar atendentes para disponibilizar serviços | Atendente cadastrado com sucesso | API |
| US2.2 | Como usuário quero consultar a lista de atendentes disponíveis | Consulta realizada com sucesso | API |
| US3.1 | Como cliente quero cadastrar meus dados para agendar serviços | Cliente cadastrado com sucesso | API |
| US3.2 | Como cliente quero consultar meus dados cadastrados | Consulta realizada com sucesso | API |
| US4.1 | Como prestador quero cadastrar horários disponíveis para atendimento | Horário cadastrado com sucesso | API |
| US4.2 | Como usuário quero consultar horários disponíveis para atendimento | Consulta realizada com sucesso | API |
| US5.1 | Como cliente quero agendar um horário disponível com um atendente | Agendamento cadastrado com sucesso | API |
| US5.2 | Como cliente quero consultar meus agendamentos realizados | Consulta realizada com sucesso | API |

## 7. Mapeamento dos Dados de Teste

| Dado | Tipo | Responsável | Status |
|------|------|-------------|--------|
| Testes Manuais | API/Swagger | Sidinei Silva | Concluido |
| Testes Automatizados | API/Swagger | Sidinei Silva | Concluido |

## 8. Defeitos Conhecidos

| ID | Defeito | Camada |
|----|---------|--------|
|    |         |        |

##