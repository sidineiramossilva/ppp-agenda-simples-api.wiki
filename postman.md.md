# 🧪 Execução dos Testes e Relatório de Evidências

<p align="leght">
  <a href="Home">
    <img src="https://img.shields.io/badge/%20Home-blue?style=for-the-badge" alt="Voltar à Home">
  </a>
</p>

Os testes foram realizados utilizando a ferramenta Postman, seguindo as condições de testes definidas previamente para cada módulo. Durante a execução, foram validados os principais cenários funcionais, verificando o correto comportamento das requisições, respostas e regras de negócio implementadas. O objetivo foi verificar se todas as funcionalidades da API estão funcionando corretamente e atenderam aos resultados esperados.

## 📊 Resumo da Execução

| Data de Execução | Módulos | Total de Condições de Testes | Passou | Falhou | Status |
|------------------|---------|------------------------------|--------|--------|--------|
| 29/10/2025 | Usuários | 6 | 5 | 1 | ✅ Concluido |
| 31/10/2025 | Atendentes | 6 | 6 | 0 | ✅ Concluido |
| 01/11/2025 | Clientes | 10 | 10 | 0 | ✅ Concluido |
| 01/11/2025 | Horários Disponíveis | 10 | 10 | 0 | ✅ Concluido |
| 01/11/2025 | Agendamentos | 13 | 13 | 0 | ✅ Concluido |

## 🧾 Evidências Detalhadas

### 🧑‍💻 Usuários

  <details>
    <summary><strong>User Story 1.1</strong> - Como usuário quero me cadastrar como prestador ou cliente para acessar o sistema.</summary>

- **CT01** - Cadastrar usuário com nome, senha e tipo prestador ou cliente, deve retornar 201 - Usuário cadastrado com sucesso
  
  **Situação:** ✅ PASSOU
  
  **Evidência:** 

  <img src="https://github.com/sidineiramossilva/ppp-agenda-simples-api/blob/4e091e87c2bf40a1484f6ae0dc18e31c9c53a184/evidencias-postman/Usuario%20-%20US1.1%20-%20CT01.png" width="800">
 
- **CT02** - Cadastrar usuário com nome já utilizado, deve retornar 409 - Usuário já existe

  **Situação:** ✅ PASSOU 
  
  **Evidência:**  
  
  <img src="https://github.com/sidineiramossilva/ppp-agenda-simples-api/blob/4e091e87c2bf40a1484f6ae0dc18e31c9c53a184/evidencias-postman/Usuario%20-%20US1.1%20-%20CT02.png" width="800">

- **CT03** - Cadastrar usuário sem os campos obrigatórios preenchidos, deve retornar 400 - Campos obrigatórios nome, senha e tipo (prestador ou cliente)

  **Situação:** ✅ PASSOU 
  
  **Evidência:**  
  
  <img src="https://github.com/sidineiramossilva/ppp-agenda-simples-api/blob/4e091e87c2bf40a1484f6ae0dc18e31c9c53a184/evidencias-postman/Usuario%20-%20US1.1%20-%20CT03.png" width="800">

- **CT04** - Cadastrar usuário usando no campo nome injeção de código, deve retornar 400 - Usuário não cadastrado

  **Situação:** ❌ FALHOU
  
  **Evidência:**  
  
  <img src="https://github.com/sidineiramossilva/ppp-agenda-simples-api/blob/b01353c793c7ec0aabf0484eb519ada15263afd2/evidencias-postman/usuario/US1.1%20-%20CT05.png" width="800">

  </details>

  <details>
    <summary><strong>User Story 1.2</strong> - Como usuário quero realizar login para acessar funcionalidades protegidas.</summary>

  - **CT01** - Fazer login com nome e senha válidos, dever retornar 200 - Login realizado com sucesso 

    **Situação:** ✅ PASSOU

    **Evidência:**

    <img src="https://github.com/sidineiramossilva/ppp-agenda-simples-api/blob/4e091e87c2bf40a1484f6ae0dc18e31c9c53a184/evidencias-postman/Usuario%20-%20US1.2%20-%20CT01.png" width="800">  
  
  - **CT02** - Fazer login com nome ou senha inválidos, deve retornar 401 - Usuário ou senha inválidos

    **Situação:** ✅ PASSOU 
  
    **Evidência:**  
  
    <img src="https://github.com/sidineiramossilva/ppp-agenda-simples-api/blob/4e091e87c2bf40a1484f6ae0dc18e31c9c53a184/evidencias-postman/Usuario%20-%20US1.2%20-%20CT02.png" width="800">

  </details>

---

### 🧑‍💼 Atendentes

  <details>
    <summary><strong>User Story 2.1</strong> - Como prestador quero cadastrar atendentes para disponibilizar serviços.</summary>

  - **CT01** - Cadastrar atendente com token de cliente, dever retornar 403 - Acesso permitido apenas para prestador 

    **Situação:** ✅ PASSOU

    **Evidência:**

    <img src="https://github.com/sidineiramossilva/ppp-agenda-simples-api/blob/497a0887db48efd99a877d847310d2759665a96e/evidencias-postman/Atendente%20-%20US2.1%20-%20CT01.png" width="800">

  - **CT02** - Cadastrar atendente sem os campos obrigatórios preenchidos, deve retornar 400 - Campo nome obrigatório

    **Situação:** ✅ PASSOU

    **Evidência:**

    <img src="https://github.com/sidineiramossilva/ppp-agenda-simples-api/blob/497a0887db48efd99a877d847310d2759665a96e/evidencias-postman/Atendente%20-%20US2.1%20-%20CT02.png" width="800">

  - **CT03** - Cadastrar atendente, dever retornar 201 - Atendente cadastrado com sucesso

    **Situação:** ✅ PASSOU

    **Evidência:**

    <img src="https://github.com/sidineiramossilva/ppp-agenda-simples-api/blob/497a0887db48efd99a877d847310d2759665a96e/evidencias-postman/Atendente%20-%20US2.1%20-%20CT03.png" width="800">

  - **CT04** - Cadastrar atendente sem token informado, deve retornar 401 - Token não fornecido

    **Situação:** ✅ PASSOU

    **Evidência:**

    <img src="https://github.com/sidineiramossilva/ppp-agenda-simples-api/blob/497a0887db48efd99a877d847310d2759665a96e/evidencias-postman/Atendente%20-%20US2.1%20-%20CT04.png" width="800">

  - **CT05** - Cadastrar atendente com token informado inválido, dever retornar 403 - Token inválido ou expirado

    **Situação:** ✅ PASSOU

    **Evidência:**

    <img src="https://github.com/sidineiramossilva/ppp-agenda-simples-api/blob/497a0887db48efd99a877d847310d2759665a96e/evidencias-postman/Atendente%20-%20US2.1%20-%20CT05.png" width="800">

  </details>

  <details>
    <summary><strong>User Story 2.2</strong> - Como usuário quero consultar a lista de atendentes disponíveis.</summary>

  - **CT01** - Consultar lista de atendentes cadastros, deve retornar 200 - Apresentar a lista de atendentes

    **Situação:** ✅ PASSOU

    **Evidência:**

    <img src="https://github.com/sidineiramossilva/ppp-agenda-simples-api/blob/497a0887db48efd99a877d847310d2759665a96e/evidencias-postman/Atendente%20-%20US2.2%20-%20CT01.png" width="800">

  </details>

---

### 👥 Clientes

<details>
    <summary><strong>User Story 3.1</strong> - Como cliente quero cadastrar meus dados para agendar serviços.</summary>

- **CT01** - Cadastrar cliente com token de prestador, deve retornar 403 - Acesso permitido apenas para cliente
  
  **Situação:** ✅ PASSOU
  
  **Evidência:** 

  <img src="https://github.com/sidineiramossilva/ppp-agenda-simples-api/blob/8b7176f73f105f64971ffc92aed34a64798269e4/evidencias-postman/cliente/US3.1%20-%20CT01.png" width="800">

- **CT02** - Cadastrar cliente sem os campos obrigatórios preenchidos, deve retornar 400 - Campo nome obrigatório nome e telefone
  
  **Situação:** ✅ PASSOU
  
  **Evidência:** 

  <img src="https://github.com/sidineiramossilva/ppp-agenda-simples-api/blob/8b7176f73f105f64971ffc92aed34a64798269e4/evidencias-postman/cliente/US3.1%20-%20CT02.png" width="800">

- **CT03** - Cadastrar cliente, deve retornar 201 - Cliente cadastrado com sucesso
  
  **Situação:** ✅ PASSOU
  
  **Evidência:** 

  <img src="https://github.com/sidineiramossilva/ppp-agenda-simples-api/blob/8b7176f73f105f64971ffc92aed34a64798269e4/evidencias-postman/cliente/US3.1%20-%20CT03.png" width="800">

- **CT04** - Cadastrar cliente sem token informado, deve retornar 401 - Token não fornecido
  
  **Situação:** ✅ PASSOU
  
  **Evidência:** 

  <img src="https://github.com/sidineiramossilva/ppp-agenda-simples-api/blob/8b7176f73f105f64971ffc92aed34a64798269e4/evidencias-postman/cliente/US3.1%20-%20CT04.png" width="800">

- **CT05** - Cadastrar cliente com token informado inválido, 403 - Token inválido ou expirado
  
  **Situação:** ✅ PASSOU
  
  **Evidência:** 

  <img src="https://github.com/sidineiramossilva/ppp-agenda-simples-api/blob/8b7176f73f105f64971ffc92aed34a64798269e4/evidencias-postman/cliente/US3.1%20-%20CT05.png" width="800">

  </details>

  <details>
    <summary><strong>User Story 3.2</strong> - Como cliente quero consultar meus dados cadastrados.</summary>

  - **CT01** - Consultar cliente cadastrado, deve retornar 200 - Apresentar os dados do cliente

    **Situação:** ✅ PASSOU

    **Evidência:**

    <img src="https://github.com/sidineiramossilva/ppp-agenda-simples-api/blob/8b7176f73f105f64971ffc92aed34a64798269e4/evidencias-postman/cliente/US3.2%20-%20CT01.png" width="800">

  - **CT02** - Consultar cliente com token de prestador, deve retornar 403 - Acesso permitido apenas para cliente

    **Situação:** ✅ PASSOU

    **Evidência:**

    <img src="https://github.com/sidineiramossilva/ppp-agenda-simples-api/blob/8b7176f73f105f64971ffc92aed34a64798269e4/evidencias-postman/cliente/US3.2%20-%20CT02.png" width="800">

  - **CT03** - Consultar cliente não cadastrado, deve retornar 404 - Cliente não encontrado

    **Situação:** ✅ PASSOU

    **Evidência:**

    <img src="https://github.com/sidineiramossilva/ppp-agenda-simples-api/blob/8b7176f73f105f64971ffc92aed34a64798269e4/evidencias-postman/cliente/US3.2%20-%20CT03.png" width="800">

  - **CT04** - Consultar cliente sem token informado, deve retornar 401 - Token não fornecido
  
    **Situação:** ✅ PASSOU
  
    **Evidência:** 

    <img src="https://github.com/sidineiramossilva/ppp-agenda-simples-api/blob/b10a9a7e393097543f84643b09381c65cfabeae3/evidencias-postman/cliente/US3.2%20-%20CT04.png" width="800">

  - **CT05** - Consultar cliente com token informado inválido, deve retornar 403 - Token inválido ou expirado
  
    **Situação:** ✅ PASSOU
  
    **Evidência:** 

    <img src="https://github.com/sidineiramossilva/ppp-agenda-simples-api/blob/b10a9a7e393097543f84643b09381c65cfabeae3/evidencias-postman/cliente/US3.2%20-%20CT05.png" width="800">

  </details>

---

### 🕒 Horários Disponíveis

  <details>
    <summary><strong>User Story 4.1</strong> - Como prestador quero cadastrar horários disponíveis para atendimento.</summary>

- **CT01** - Cadastrar horários com token de cliente, deve retornar 403 - Acesso permitido apenas para prestador
  
  **Situação:** ✅ PASSOU
  
  **Evidência:** 

  <img src="https://github.com/sidineiramossilva/ppp-agenda-simples-api/blob/8e35e87b889d61d86a84dbfed51f35a8674b4b1a/evidencias-postman/horarios-disponiveis/US4.1%20-%20CT01.png" width="800">

- **CT02** - Cadastrar horário sem os campos obrigatórios preenchidos, deve retornar 400 - Campo obrigatório atendeID, data e hora
  
  **Situação:** ✅ PASSOU
  
  **Evidência:** 

  <img src="https://github.com/sidineiramossilva/ppp-agenda-simples-api/blob/8e35e87b889d61d86a84dbfed51f35a8674b4b1a/evidencias-postman/horarios-disponiveis/US4.1%20-%20CT02.png" width="800">

- **CT03** - Cadastrar horário, deve retornar 201 - Horário cadastrado com sucesso
  
  **Situação:** ✅ PASSOU
  
  **Evidência:** 

  <img src="https://github.com/sidineiramossilva/ppp-agenda-simples-api/blob/8e35e87b889d61d86a84dbfed51f35a8674b4b1a/evidencias-postman/horarios-disponiveis/US4.1%20-%20CT03.png" width="800">
 
- **CT04** - Cadastrar horário com data no passado, deve retornar 400 - Não é permitido cadastrar horários em datas passadas

  **Situação:** ✅ PASSOU
  
  **Evidência:**  
  
  <img src="https://github.com/sidineiramossilva/ppp-agenda-simples-api/blob/8e35e87b889d61d86a84dbfed51f35a8674b4b1a/evidencias-postman/horarios-disponiveis/US4.1%20-%20CT04.png" width="800">

- **CT05** - Cadastrar horário duplicado para o mesmo atendente, deve retornar 409 - Horário já cadastrado para este atendente

  **Situação:** ✅ PASSOU
  
  **Evidência:**  
  
  <img src="https://github.com/sidineiramossilva/ppp-agenda-simples-api/blob/8e35e87b889d61d86a84dbfed51f35a8674b4b1a/evidencias-postman/horarios-disponiveis/US4.1%20-%20CT05.png" width="800">

- **CT06** - Cadastrar horário para atendente não cadastrado, deve retornar 404 - Atendente não encontrado

  **Situação:** ✅ PASSOU
  
  **Evidência:**  
  
  <img src="https://github.com/sidineiramossilva/ppp-agenda-simples-api/blob/8e35e87b889d61d86a84dbfed51f35a8674b4b1a/evidencias-postman/horarios-disponiveis/US4.1%20-%20CT06.png" width="800">
  
- **CT07** - Cadastrar horários sem token informado, deve retornar 401 - Token não fornecido

  **Situação:** ✅ PASSOU
  
  **Evidência:**  
  
  <img src="https://github.com/sidineiramossilva/ppp-agenda-simples-api/blob/8e35e87b889d61d86a84dbfed51f35a8674b4b1a/evidencias-postman/horarios-disponiveis/US4.1%20-%20CT07.png" width="800">

- **CT08** - Cadastrar horários com token informado inválido, deve retornar 403 - Token inválido ou expirado

  **Situação:** ✅ PASSOU
  
  **Evidência:**  
  
  <img src="https://github.com/sidineiramossilva/ppp-agenda-simples-api/blob/8e35e87b889d61d86a84dbfed51f35a8674b4b1a/evidencias-postman/horarios-disponiveis/US4.1%20-%20CT08.png" width="800">  

  </details>

  <details>
    <summary><strong>User Story 4.2</strong> - Como usuário quero consultar horários disponíveis para atendimento.</summary>

  - **CT01** - Consultar horários, deve retornar 200 - Apresentar a lista de horários

    **Situação:** ✅ PASSOU

    **Evidência:**

    <img src="https://github.com/sidineiramossilva/ppp-agenda-simples-api/blob/8e35e87b889d61d86a84dbfed51f35a8674b4b1a/evidencias-postman/horarios-disponiveis/US4.2%20-%20CT01.png" width="800">  
  
  - **CT02** - Consultar horários por atendente, deve retornar 200 - Apresentar a lista de horários do atendente

    **Situação:** ✅ PASSOU
  
    **Evidência:**  
  
    <img src="https://github.com/sidineiramossilva/ppp-agenda-simples-api/blob/8e35e87b889d61d86a84dbfed51f35a8674b4b1a/evidencias-postman/horarios-disponiveis/US4.2%20-%20CT02.png" width="800">

  </details>

---

### 📆 Agendamentos

  <details>
    <summary><strong>User Story 5.1</strong> - Como cliente quero agendar um horário disponível com um atendente.</summary>

- **CT01** - Cadastrar agendamento, deve retornar 201 - Agendamento cadastrado com sucesso
  
  **Situação:** ✅ PASSOU
  
  **Evidência:** 

  <img src="https://github.com/sidineiramossilva/ppp-agenda-simples-api/blob/8e35e87b889d61d86a84dbfed51f35a8674b4b1a/evidencias-postman/agendamento/US5.1%20-%20CT01.png" width="800">
 
- **CT02** - Cadastrar agendamento com token de prestador, deve retornar 403 - Acesso permitido apenas para cliente

  **Situação:** ✅ PASSOU
  
  **Evidência:**  
  
  <img src="https://github.com/sidineiramossilva/ppp-agenda-simples-api/blob/8e35e87b889d61d86a84dbfed51f35a8674b4b1a/evidencias-postman/agendamento/US5.1%20-%20CT02.png" width="800">

- **CT03** - Cadastrar agendamento apenas de horários disponíveis, deve retornar 400 - Horário não disponível para este atendente

  **Situação:** ✅ PASSOU
  
  **Evidência:**  
  
  <img src="https://github.com/sidineiramossilva/ppp-agenda-simples-api/blob/8e35e87b889d61d86a84dbfed51f35a8674b4b1a/evidencias-postman/agendamento/US5.1%20-%20CT03.png" width="800">

- **CT04** - Cadastrar agendamento com data no passado, deve retornar 400 - Não é permitido agendar em datas passadas

  **Situação:** ✅ PASSOU
  
  **Evidência:**  
  
  <img src="https://github.com/sidineiramossilva/ppp-agenda-simples-api/blob/8e35e87b889d61d86a84dbfed51f35a8674b4b1a/evidencias-postman/agendamento/US5.1%20-%20CT04.png" width="800">
  
- **CT05** - Cadastrar agendamento duplicados de data e hora para o mesmo atendente, deve retornar 409 - Já existe agendamento para este atendente ou cliente neste horário

  **Situação:** ✅ PASSOU
  
  **Evidência:**  
  
  <img src="https://github.com/sidineiramossilva/ppp-agenda-simples-api/blob/8e35e87b889d61d86a84dbfed51f35a8674b4b1a/evidencias-postman/agendamento/US5.1%20-%20CT05.png" width="800">

- **CT06** - Cadastrar agendamento para atendente não cadastrado, deve retornar 404 - Atendente não encontrado

  **Situação:** ✅ PASSOU
  
  **Evidência:**  
  
  <img src="https://github.com/sidineiramossilva/ppp-agenda-simples-api/blob/8e35e87b889d61d86a84dbfed51f35a8674b4b1a/evidencias-postman/agendamento/US5.1%20-%20CT06.png" width="800">

- **CT07** - Cadastrar agendamento sem os campo obrigatórios preenchidos, deve retornar 400 - Campo obrigatório atendeID, data e hora

  **Situação:** ✅ PASSOU
  
  **Evidência:**  
  
  <img src="https://github.com/sidineiramossilva/ppp-agenda-simples-api/blob/8e35e87b889d61d86a84dbfed51f35a8674b4b1a/evidencias-postman/agendamento/US5.1%20-%20CT07.png" width="800">  

- **CT08** - Cadastrar agendamento sem token informado, deve retornar 401 - Token não fornecido

  **Situação:** ✅ PASSOU
  
  **Evidência:**  
  
  <img src="https://github.com/sidineiramossilva/ppp-agenda-simples-api/blob/8e35e87b889d61d86a84dbfed51f35a8674b4b1a/evidencias-postman/agendamento/US5.1%20-%20CT08.png" width="800"> 

- **CT09** - Cadastrar agendamento com token informado inválido, deve retornar 403 - Token inválido ou expirado

  **Situação:** ✅ PASSOU
  
  **Evidência:**  
  
  <img src="https://github.com/sidineiramossilva/ppp-agenda-simples-api/blob/8e35e87b889d61d86a84dbfed51f35a8674b4b1a/evidencias-postman/agendamento/US5.1%20-%20CT09.png" width="800">   

  </details>

  <details>
    <summary><strong>User Story 5.2</strong> - Como cliente quero consultar meus agendamentos realizados.</summary>

  - **CT01** - Consultar apenas seus próprios agendamentos, deve retornar 200 - Apresentar a lista dos seu agendamentos

    **Situação:** ✅ PASSOU

    **Evidência:**

    <img src="https://github.com/sidineiramossilva/ppp-agenda-simples-api/blob/8e35e87b889d61d86a84dbfed51f35a8674b4b1a/evidencias-postman/agendamento/US5.2%20-%20CT01.png" width="800">  
  
  - **CT02** - Consultar agendamento com token de prestador, deve retornar 403 - Acesso permitido apenas para cliente

    **Situação:** ✅ PASSOU
  
    **Evidência:**  
  
    <img src="https://github.com/sidineiramossilva/ppp-agenda-simples-api/blob/8e35e87b889d61d86a84dbfed51f35a8674b4b1a/evidencias-postman/agendamento/US5.2%20-%20CT02.png" width="800">
	
  - **CT03** - Consultar agendamento sem token informado, deve retornar 401 - Token não fornecido

    **Situação:** ✅ PASSOU
  
    **Evidência:**  
  
    <img src="https://github.com/sidineiramossilva/ppp-agenda-simples-api/blob/8e35e87b889d61d86a84dbfed51f35a8674b4b1a/evidencias-postman/agendamento/US5.2%20-%20CT03.png" width="800">

  - **CT04** - Consultar agendamento com token informado inválido, deve retornar 403 - Token inválido ou expirado

    **Situação:** ✅ PASSOU 
  
    **Evidência:**  
  
    <img src="https://github.com/sidineiramossilva/ppp-agenda-simples-api/blob/8e35e87b889d61d86a84dbfed51f35a8674b4b1a/evidencias-postman/agendamento/US5.2%20-%20CT04.png" width="800">	

  </details>
