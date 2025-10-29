---

### ⚙️ Épico 1: Gestão de Usuários

#### 👤 **User Story 1.1**
**Como usuário**, quero me cadastrar como prestador ou cliente para acessar o sistema.  

**Critérios de Aceite:**
- ✅ O cadastro exige **nome**, **senha** e **tipo (prestador ou cliente)**.  
- 🚫 Não é permitido cadastrar **usuários duplicados**.  
- ⚠️ Campos obrigatórios devem ser **validados**.  

---

#### 🔐 **User Story 1.2**
**Como usuário**, quero realizar login para acessar funcionalidades protegidas.  

**Critérios de Aceite:**
- 🔑 Login exige **nome** e **senha**.  
- 🧾 Retorna **token JWT válido**.  
- ❌ Usuário e senha inválidos retornam **erro**. 

---