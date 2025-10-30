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

#### User Story 1.1  
**Como usuário**, quero me cadastrar como prestador ou cliente para acessar o sistema.

- **CT01** - Validar usuário com nome, senha e tipo cadastrado com sucesso.  
  **Evidência:**  
  ![Print do cadastro de usuário realizado com sucesso](./evidencias/cadastro-usuario-sucesso.png)

- **CT02** - Verificar se o sistema impede cadastro de usuários duplicados com mesmo nome.  
  **Evidência:**  
  ![Print do erro de cadastro duplicado](./evidencias/erro-cadastro-duplicado.png)

- **CT03** - Verificar se os campos obrigatórios não preenchidos retornam erro de validação.  
  **Evidência:**  
  ![Print do erro de validação de campos obrigatórios](./evidencias/erro-validacao-campos.png)

#### User Story 1.2  
**Como usuário**, quero realizar login para acessar funcionalidades protegidas.

- **CT01** - Validar login com nome e senha válidos se retorna token JWT.  
  **Evidência:**  
  ![Print do login realizado com sucesso](./evidencias/login-sucesso.png)

- **CT02** - Validar login com nome ou senha inválidos se retorna mensagem de erro.  
  **Evidência:**  
  ![Print do erro de login inválido](./evidencias/login-invalido.png)
