# 🧪 Execução dos Testes e Relatório de Evidências

## 📊 Resumo da Execução

| Data de Execução | Módulos | Total de Condições de Testes | Passou | Falhou | Status |
|------------------|---------|------------------------------|--------|--------|--------|
| 29/10/2025 | Usuários | 5 | 5 | 0 | ✅ Concluido |
|  | Atendentes | 7 |  |  | ⏳ Pendente |
|  | Clientes | 9 |  |  | ⏳ Pendente |
|  | Horários Disponíveis | 8 |  |  | ⏳ Pendente |
|  | Agendamentos | 11 |  |  | ⏳ Pendente |

---

## 🧾 Evidências Detalhadas

### 👤 Usuários 

#### User Story 1.1 - **Como usuário**, quero me cadastrar como prestador ou cliente para acessar o sistema.

- **CT01** - Validar usuário com nome, senha e tipo cadastrado com sucesso. 
  
  **Situação:** ✅ PASSOU
  
  **Evidência:** 

  <img src="https://github.com/sidineiramossilva/ppp-agenda-simples-api/blob/4e091e87c2bf40a1484f6ae0dc18e31c9c53a184/evidencias-postman/Usuario%20-%20US1.1%20-%20CT01.png">
 
- **CT02** - Verificar se o sistema impede cadastro de usuários duplicados com mesmo nome.

  **Situação:** ✅ PASSOU 
  
  **Evidência:**  
  
  <img src="https://github.com/sidineiramossilva/ppp-agenda-simples-api/blob/4e091e87c2bf40a1484f6ae0dc18e31c9c53a184/evidencias-postman/Usuario%20-%20US1.1%20-%20CT02.png">

- **CT03** - Verificar se os campos obrigatórios não preenchidos retornam erro de validação.

  **Situação:** ✅ PASSOU 
  
  **Evidência:**  
  
  <img src="https://github.com/sidineiramossilva/ppp-agenda-simples-api/blob/4e091e87c2bf40a1484f6ae0dc18e31c9c53a184/evidencias-postman/Usuario%20-%20US1.1%20-%20CT03.png">

#### User Story 1.2 - **Como usuário**, quero realizar login para acessar funcionalidades protegidas.

- **CT01** - Validar login com nome e senha válidos se retorna token JWT. 

  **Situação:** ✅ PASSOU

  **Evidência:**

  <img src="https://github.com/sidineiramossilva/ppp-agenda-simples-api/blob/4e091e87c2bf40a1484f6ae0dc18e31c9c53a184/evidencias-postman/Usuario%20-%20US1.2%20-%20CT01.png">  
  
- **CT02** - Validar login com nome ou senha inválidos se retorna mensagem de erro.

  **Situação:** ✅ PASSOU 
  
  **Evidência:**  
  
  <img src="https://github.com/sidineiramossilva/ppp-agenda-simples-api/blob/4e091e87c2bf40a1484f6ae0dc18e31c9c53a184/evidencias-postman/Usuario%20-%20US1.2%20-%20CT02.png">
