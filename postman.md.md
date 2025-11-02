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
| 01/11/2025 | Horários Disponíveis | 9 | 9 | 0 | ✅ Concluido |
| 01/11/2025 | Agendamentos | 13 | 13 | 0 | ✅ Concluido |

## 🧾 Evidências Detalhadas

### 🧑‍💻 Usuários

  <details>
    <summary><strong>User Story 1.1</strong> - Como usuário quero me cadastrar como prestador ou cliente para acessar o sistema.</summary>

- **CT01** - Validar cadastro de usuário com nome, senha e tipo prestador ou cliente, deve cadastrado com sucesso. 
  
  **Situação:** ✅ PASSOU
  
  **Evidência:** 

  <img src="https://github.com/sidineiramossilva/ppp-agenda-simples-api/blob/4e091e87c2bf40a1484f6ae0dc18e31c9c53a184/evidencias-postman/Usuario%20-%20US1.1%20-%20CT01.png" width="800">
 
- **CT02** - Verificar se o sistema impede cadastro de usuários duplicados com mesmo nome.

  **Situação:** ✅ PASSOU 
  
  **Evidência:**  
  
  <img src="https://github.com/sidineiramossilva/ppp-agenda-simples-api/blob/4e091e87c2bf40a1484f6ae0dc18e31c9c53a184/evidencias-postman/Usuario%20-%20US1.1%20-%20CT02.png" width="800">

- **CT03** - Verificar se os campos obrigatórios não preenchidos deve retornam erro de validação.

  **Situação:** ✅ PASSOU 
  
  **Evidência:**  
  
  <img src="https://github.com/sidineiramossilva/ppp-agenda-simples-api/blob/4e091e87c2bf40a1484f6ae0dc18e31c9c53a184/evidencias-postman/Usuario%20-%20US1.1%20-%20CT03.png" width="800">

- **CT04** - Validar cadastro de usuário preenchedo no campo tipo qualquer informação diferente de prestador ou cliente, deve retornam erro de validação.

  **Situação:** ✅ PASSOU 
  
  **Evidência:**  
  
  <img src="https://github.com/sidineiramossilva/ppp-agenda-simples-api/blob/497a0887db48efd99a877d847310d2759665a96e/evidencias-postman/Usuario%20-%20US1.1%20-%20CT04.png" width="800">

- **CT05** - Validar cadastro de usuário preenchedo no campo nome informações invalidas, deve retornam erro de validação.

  **Situação:** ❌ FALHOU
  
  **Evidência:**  
  
  <img src="https://github.com/sidineiramossilva/ppp-agenda-simples-api/blob/8e35e87b889d61d86a84dbfed51f35a8674b4b1a/evidencias-postman/usuario/US1.1%20-%20CT05.png" width="800">

  </details>

  <details>
    <summary><strong>User Story 1.2</strong> - Como usuário quero realizar login para acessar funcionalidades protegidas.</summary>

  - **CT01** - Validar login com nome e senha válidos se retorna token JWT. 

    **Situação:** ✅ PASSOU

    **Evidência:**

    <img src="https://github.com/sidineiramossilva/ppp-agenda-simples-api/blob/4e091e87c2bf40a1484f6ae0dc18e31c9c53a184/evidencias-postman/Usuario%20-%20US1.2%20-%20CT01.png" width="800">  
  
  - **CT02** - Validar login com nome ou senha inválidos se retorna mensagem de erro.

    **Situação:** ✅ PASSOU 
  
    **Evidência:**  
  
    <img src="https://github.com/sidineiramossilva/ppp-agenda-simples-api/blob/4e091e87c2bf40a1484f6ae0dc18e31c9c53a184/evidencias-postman/Usuario%20-%20US1.2%20-%20CT02.png" width="800">

  </details>

---

### 🧑‍💼 Atendentes

  <details>
    <summary><strong>User Story 2.1</strong> - Como prestador quero cadastrar atendentes para disponibilizar serviços.</summary>

  - **CT01** - Validar que usuários com o tipo diferente de prestador não podem cadastrar atendentes. 

    **Situação:** ✅ PASSOU

    **Evidência:**

    <img src="https://github.com/sidineiramossilva/ppp-agenda-simples-api/blob/497a0887db48efd99a877d847310d2759665a96e/evidencias-postman/Atendente%20-%20US2.1%20-%20CT01.png" width="800">

  - **CT02** - Verificar se os campos obrigatórios não preenchidos retornam erro de validação. 

    **Situação:** ✅ PASSOU

    **Evidência:**

    <img src="https://github.com/sidineiramossilva/ppp-agenda-simples-api/blob/497a0887db48efd99a877d847310d2759665a96e/evidencias-postman/Atendente%20-%20US2.1%20-%20CT02.png" width="800">

  - **CT03** - Validar atendente cadastrado com sucesso. 

    **Situação:** ✅ PASSOU

    **Evidência:**

    <img src="https://github.com/sidineiramossilva/ppp-agenda-simples-api/blob/497a0887db48efd99a877d847310d2759665a96e/evidencias-postman/Atendente%20-%20US2.1%20-%20CT03.png" width="800">

  - **CT04** - Validar cadastro de atendente sem token informado, deve retornam erro de validação. 

    **Situação:** ✅ PASSOU

    **Evidência:**

    <img src="https://github.com/sidineiramossilva/ppp-agenda-simples-api/blob/497a0887db48efd99a877d847310d2759665a96e/evidencias-postman/Atendente%20-%20US2.1%20-%20CT04.png" width="800">

  - **CT05** - Validar cadastro de atendente com token informado invalido, deve retornam erro de validação.

    **Situação:** ✅ PASSOU

    **Evidência:**

    <img src="https://github.com/sidineiramossilva/ppp-agenda-simples-api/blob/497a0887db48efd99a877d847310d2759665a96e/evidencias-postman/Atendente%20-%20US2.1%20-%20CT05.png" width="800">

  </details>

  <details>
    <summary><strong>User Story 2.2</strong> - Como usuário quero consultar a lista de atendentes disponíveis.</summary>

  - **CT01** - Verificar se é possível consultar lista completa de atendentes. 

    **Situação:** ✅ PASSOU

    **Evidência:**

    <img src="https://github.com/sidineiramossilva/ppp-agenda-simples-api/blob/497a0887db48efd99a877d847310d2759665a96e/evidencias-postman/Atendente%20-%20US2.2%20-%20CT01.png" width="800">

  </details>

---

### 👥 Clientes

<details>
    <summary><strong>User Story 3.1</strong> - Como cliente quero cadastrar meus dados para agendar serviços.</summary>

- **CT01** - Validar que usuários com o tipo diferente de cliente não podem cadastrar atendentes.
  
  **Situação:** ✅ PASSOU
  
  **Evidência:** 

  <img src="https://github.com/sidineiramossilva/ppp-agenda-simples-api/blob/8b7176f73f105f64971ffc92aed34a64798269e4/evidencias-postman/cliente/US3.1%20-%20CT01.png" width="800">

- **CT02** - Verificar se os campo obrigatórios não preenchidos retornam erro de validação.
  
  **Situação:** ✅ PASSOU
  
  **Evidência:** 

  <img src="https://github.com/sidineiramossilva/ppp-agenda-simples-api/blob/8b7176f73f105f64971ffc92aed34a64798269e4/evidencias-postman/cliente/US3.1%20-%20CT02.png" width="800">

- **CT03** - Validar cliente cadastrado com sucesso.
  
  **Situação:** ✅ PASSOU
  
  **Evidência:** 

  <img src="https://github.com/sidineiramossilva/ppp-agenda-simples-api/blob/8b7176f73f105f64971ffc92aed34a64798269e4/evidencias-postman/cliente/US3.1%20-%20CT03.png" width="800">

- **CT04** - Validar cadastro de cliente sem token informado, deve retornam erro de validação.
  
  **Situação:** ✅ PASSOU
  
  **Evidência:** 

  <img src="https://github.com/sidineiramossilva/ppp-agenda-simples-api/blob/8b7176f73f105f64971ffc92aed34a64798269e4/evidencias-postman/cliente/US3.1%20-%20CT04.png" width="800">

- **CT05** - Validar cadastro de cliente com token informado invalido, deve retornam erro de validação.
  
  **Situação:** ✅ PASSOU
  
  **Evidência:** 

  <img src="https://github.com/sidineiramossilva/ppp-agenda-simples-api/blob/8b7176f73f105f64971ffc92aed34a64798269e4/evidencias-postman/cliente/US3.1%20-%20CT05.png" width="800">

  </details>

  <details>
    <summary><strong>User Story 3.2</strong> - Como cliente quero consultar meus dados cadastrados.</summary>

  - **CT01** - Validar que usuários do tipo cliente podem consultar os dados do cliente.

    **Situação:** ✅ PASSOU

    **Evidência:**

    <img src="https://github.com/sidineiramossilva/ppp-agenda-simples-api/blob/8b7176f73f105f64971ffc92aed34a64798269e4/evidencias-postman/cliente/US3.2%20-%20CT01.png" width="800">

  - **CT02** - Validar que usuários com o tipo diferente de cliente não podem consultar os dados do cliente.

    **Situação:** ✅ PASSOU

    **Evidência:**

    <img src="https://github.com/sidineiramossilva/ppp-agenda-simples-api/blob/8b7176f73f105f64971ffc92aed34a64798269e4/evidencias-postman/cliente/US3.2%20-%20CT02.png" width="800">

  - **CT03** - Verificar retorno de erro quando cliente não existe.

    **Situação:** ✅ PASSOU

    **Evidência:**

    <img src="https://github.com/sidineiramossilva/ppp-agenda-simples-api/blob/8b7176f73f105f64971ffc92aed34a64798269e4/evidencias-postman/cliente/US3.2%20-%20CT03.png" width="800">

  - **CT04** - Validar consulta de cliente sem token informado, deve retornam erro de validação.
  
    **Situação:** ✅ PASSOU
  
    **Evidência:** 

    <img src="https://github.com/sidineiramossilva/ppp-agenda-simples-api/blob/b10a9a7e393097543f84643b09381c65cfabeae3/evidencias-postman/cliente/US3.2%20-%20CT04.png" width="800">

  - **CT05** - Validar consulta de cliente com token informado invalido, deve retornam erro de validação.
  
    **Situação:** ✅ PASSOU
  
    **Evidência:** 

    <img src="https://github.com/sidineiramossilva/ppp-agenda-simples-api/blob/b10a9a7e393097543f84643b09381c65cfabeae3/evidencias-postman/cliente/US3.2%20-%20CT05.png" width="800">

  </details>

---

### 🕒 Horários Disponíveis

  <details>
    <summary><strong>User Story 4.1</strong> - Como prestador quero cadastrar horários disponíveis para atendimento.</summary>

- **CT01** - Validar que usuários com o tipo diferente de prestador não podem cadastrar horários disponíveis.
  
  **Situação:** ✅ PASSOU
  
  **Evidência:** 

  <img src="https://github.com/sidineiramossilva/ppp-agenda-simples-api/blob/8e35e87b889d61d86a84dbfed51f35a8674b4b1a/evidencias-postman/horarios-disponiveis/US4.1%20-%20CT01.png" width="800">

- **CT02** - Verificar se os campos obrigatórios não preenchidos retornam erro de validação.
  
  **Situação:** ✅ PASSOU
  
  **Evidência:** 

  <img src="https://github.com/sidineiramossilva/ppp-agenda-simples-api/blob/8e35e87b889d61d86a84dbfed51f35a8674b4b1a/evidencias-postman/horarios-disponiveis/US4.1%20-%20CT02.png" width="800">

- **CT03** - Validar horários disponíveis cadastrado com sucesso.
  
  **Situação:** ✅ PASSOU
  
  **Evidência:** 

  <img src="https://github.com/sidineiramossilva/ppp-agenda-simples-api/blob/8e35e87b889d61d86a84dbfed51f35a8674b4b1a/evidencias-postman/horarios-disponiveis/US4.1%20-%20CT03.png" width="800">
 
- **CT04** - Verificar que data e hora não podem ser no passado.

  **Situação:** ✅ PASSOU
  
  **Evidência:**  
  
  <img src="https://github.com/sidineiramossilva/ppp-agenda-simples-api/blob/8e35e87b889d61d86a84dbfed51f35a8674b4b1a/evidencias-postman/horarios-disponiveis/US4.1%20-%20CT04.png" width="800">

- **CT05** - Validar que não é permitido cadastrar horários duplicados para o mesmo atendente.

  **Situação:** ✅ PASSOU
  
  **Evidência:**  
  
  <img src="https://github.com/sidineiramossilva/ppp-agenda-simples-api/blob/8e35e87b889d61d86a84dbfed51f35a8674b4b1a/evidencias-postman/horarios-disponiveis/US4.1%20-%20CT05.png" width="800">

- **CT06** - Verificar que o atendente informado esteja cadastrado.

  **Situação:** ✅ PASSOU
  
  **Evidência:**  
  
  <img src="https://github.com/sidineiramossilva/ppp-agenda-simples-api/blob/8e35e87b889d61d86a84dbfed51f35a8674b4b1a/evidencias-postman/horarios-disponiveis/US4.1%20-%20CT06.png" width="800">
  
- **CT07** - Validar cadastro de horários sem token informado, deve retornam erro de validação.

  **Situação:** ✅ PASSOU
  
  **Evidência:**  
  
  <img src="https://github.com/sidineiramossilva/ppp-agenda-simples-api/blob/8e35e87b889d61d86a84dbfed51f35a8674b4b1a/evidencias-postman/horarios-disponiveis/US4.1%20-%20CT07.png" width="800">

- **CT08** - Validar cadastro de horários com token informado invalido, deve retornam erro de validação.

  **Situação:** ✅ PASSOU
  
  **Evidência:**  
  
  <img src="https://github.com/sidineiramossilva/ppp-agenda-simples-api/blob/8e35e87b889d61d86a84dbfed51f35a8674b4b1a/evidencias-postman/horarios-disponiveis/US4.1%20-%20CT08.png" width="800">  

  </details>

  <details>
    <summary><strong>User Story 4.2</strong> - Como usuário quero consultar horários disponíveis para atendimento.</summary>

  - **CT01** - Validar consulta de horários disponíveis retorna lista correta.

    **Situação:** ✅ PASSOU

    **Evidência:**

    <img src="https://github.com/sidineiramossilva/ppp-agenda-simples-api/blob/8e35e87b889d61d86a84dbfed51f35a8674b4b1a/evidencias-postman/horarios-disponiveis/US4.2%20-%20CT01.png" width="800">  
  
  - **CT02** - Verificar possibilidade de filtrar horários por atendente.

    **Situação:** ✅ PASSOU
  
    **Evidência:**  
  
    <img src="https://github.com/sidineiramossilva/ppp-agenda-simples-api/blob/8e35e87b889d61d86a84dbfed51f35a8674b4b1a/evidencias-postman/horarios-disponiveis/US4.2%20-%20CT02.png" width="800">

  </details>

---

### 📆 Agendamentos

  <details>
    <summary><strong>User Story 5.1</strong> - Como cliente quero agendar um horário disponível com um atendente.</summary>

- **CT01** - Validar agendamento realizado com sucesso.
  
  **Situação:** ✅ PASSOU
  
  **Evidência:** 

  <img src="https://github.com/sidineiramossilva/ppp-agenda-simples-api/blob/8e35e87b889d61d86a84dbfed51f35a8674b4b1a/evidencias-postman/agendamento/US5.1%20-%20CT01.png" width="800">
 
- **CT02** - Validar que usuários com o tipo diferente de cliente não podem realizar agendamento.

  **Situação:** ✅ PASSOU
  
  **Evidência:**  
  
  <img src="https://github.com/sidineiramossilva/ppp-agenda-simples-api/blob/8e35e87b889d61d86a84dbfed51f35a8674b4b1a/evidencias-postman/agendamento/US5.1%20-%20CT02.png" width="800">

- **CT03** - Verificar que só é possível agendar horários disponíveis.

  **Situação:** ✅ PASSOU
  
  **Evidência:**  
  
  <img src="https://github.com/sidineiramossilva/ppp-agenda-simples-api/blob/8e35e87b889d61d86a84dbfed51f35a8674b4b1a/evidencias-postman/agendamento/US5.1%20-%20CT03.png" width="800">

- **CT04** - Verificar que não é possível agendar datas passadas.

  **Situação:** ✅ PASSOU
  
  **Evidência:**  
  
  <img src="https://github.com/sidineiramossilva/ppp-agenda-simples-api/blob/8e35e87b889d61d86a84dbfed51f35a8674b4b1a/evidencias-postman/agendamento/US5.1%20-%20CT04.png" width="800">
  
- **CT05** - Validar que não seja permitidos agendamentos duplicados de data e horário para o mesmo atendente.

  **Situação:** ✅ PASSOU
  
  **Evidência:**  
  
  <img src="https://github.com/sidineiramossilva/ppp-agenda-simples-api/blob/8e35e87b889d61d86a84dbfed51f35a8674b4b1a/evidencias-postman/agendamento/US5.1%20-%20CT05.png" width="800">

- **CT06** - Verificar que o atendente informado esteja cadastrado.

  **Situação:** ✅ PASSOU
  
  **Evidência:**  
  
  <img src="https://github.com/sidineiramossilva/ppp-agenda-simples-api/blob/8e35e87b889d61d86a84dbfed51f35a8674b4b1a/evidencias-postman/agendamento/US5.1%20-%20CT06.png" width="800">

- **CT07** - Verificar se os campo obrigatórios não preenchidos retornam erro de validação.

  **Situação:** ✅ PASSOU
  
  **Evidência:**  
  
  <img src="https://github.com/sidineiramossilva/ppp-agenda-simples-api/blob/8e35e87b889d61d86a84dbfed51f35a8674b4b1a/evidencias-postman/agendamento/US5.1%20-%20CT07.png" width="800">  

- **CT08** - Validar agendamento sem token informado, deve retornam erro de validação.

  **Situação:** ✅ PASSOU
  
  **Evidência:**  
  
  <img src="https://github.com/sidineiramossilva/ppp-agenda-simples-api/blob/8e35e87b889d61d86a84dbfed51f35a8674b4b1a/evidencias-postman/agendamento/US5.1%20-%20CT08.png" width="800"> 

- **CT09** - Validar agendamento com token informado invalido, deve retornam erro de validação.

  **Situação:** ✅ PASSOU
  
  **Evidência:**  
  
  <img src="https://github.com/sidineiramossilva/ppp-agenda-simples-api/blob/8e35e87b889d61d86a84dbfed51f35a8674b4b1a/evidencias-postman/agendamento/US5.1%20-%20CT09.png" width="800">   

  </details>

  <details>
    <summary><strong>User Story 5.2</strong> - Como cliente quero consultar meus agendamentos realizados.</summary>

  - **CT01** - Validar que cliente pode consultar apenas seus próprios agendamentos.

    **Situação:** ✅ PASSOU

    **Evidência:**

    <img src="https://github.com/sidineiramossilva/ppp-agenda-simples-api/blob/8e35e87b889d61d86a84dbfed51f35a8674b4b1a/evidencias-postman/agendamento/US5.2%20-%20CT01.png" width="800">  
  
  - **CT02** - Validar que usuários com o tipo diferente de cliente não podem consultar os agendamentos.

    **Situação:** ✅ PASSOU
  
    **Evidência:**  
  
    <img src="https://github.com/sidineiramossilva/ppp-agenda-simples-api/blob/8e35e87b889d61d86a84dbfed51f35a8674b4b1a/evidencias-postman/agendamento/US5.2%20-%20CT02.png" width="800">
	
  - **CT03** - Validar consulta de agendamento sem token informado, deve retornam erro de validação.

    **Situação:** ✅ PASSOU
  
    **Evidência:**  
  
    <img src="https://github.com/sidineiramossilva/ppp-agenda-simples-api/blob/8e35e87b889d61d86a84dbfed51f35a8674b4b1a/evidencias-postman/agendamento/US5.2%20-%20CT03.png" width="800">

  - **CT04** - Validar consulta de agendamento com token informado invalido, deve retornam erro de validação.

    **Situação:** ✅ PASSOU 
  
    **Evidência:**  
  
    <img src="https://github.com/sidineiramossilva/ppp-agenda-simples-api/blob/8e35e87b889d61d86a84dbfed51f35a8674b4b1a/evidencias-postman/agendamento/US5.2%20-%20CT04.png" width="800">	

  </details>
