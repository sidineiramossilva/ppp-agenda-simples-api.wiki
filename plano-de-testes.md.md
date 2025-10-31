# 🧪 Plano de Testes

<p align="leght">
  <a href="Home">
    <img src="https://img.shields.io/badge/%20Home-blue?style=for-the-badge" alt="Voltar à Home">
  </a>
</p>

## 🎯 Objetivo

Garantir uma experiência prática e confiável para **prestadores e clientes**, com autenticação segura, validações consistentes e funcionamento conforme esperado.

## 📌 Escopo

O escopo define os **módulos e endpoints** que serão testados na API de Agendamento Simples, indicando o **progresso atual** de cada um.

| Módulo | Endpoints | Status |
|---------|--------------------------------------------|-------------|
| **Usuários** | **POST `/usuarios`** → Cadastro de usuário | ✅ Concluido |
| **Usuários** | **POST `/login`** → Login de usuário | ✅ Concluido |
| **Atendentes** | **POST `/atendentes`** → Cadastro de atendente | ✅ Concluido |
| **Atendentes** | **GET `/atendentes`** → Listar atendentes | ✅ Concluido |
| **Clientes** | **POST `/clientes`** → Cadastro de cliente | ⏳ Pendete |
| **Clientes** | **GET `/clientes?id=ID`** → Buscar dados do cliente | ⏳ Pendete |
| **Horários Disponíveis** | **POST `/horarios`** → Cadastro de horário disponível do atendente | ⏳ Pendente |
| **Horários Disponíveis** | **GET `/horarios?atendenteId=ID`** → Listar horários disponíveis | ⏳ Pendente |
| **Agendamentos** | **POST `/agendamentos`** → Cadastro de agendamento | ⏳ Pendente |
| **Agendamentos** | **GET `/agendamentos`** → Listar agendamentos do cliente | ⏳ Pendente |
