# API de Gestão de Projetos Scrum - Task Flow

> Sistema completo para gestão ágil de projetos usando metodologia Scrum

[![Python](https://img.shields.io/badge/Python-3.12-blue)](https://python.org)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.115.8-green)](https://fastapi.tiangolo.com)
[![Coverage](https://img.shields.io/badge/Coverage-99%25-brightgreen)](https://github.com/mariduartea/api-gestao-projetos)
## 📖 Visão Geral do Projeto

A **Task Flow API** é uma solução completa para gestão de projetos ágeis baseada na metodologia Scrum. Foi desenvolvida para auxiliar times ágeis em suas atividades, mantendo fácil o rastreamento de tarefas, responsabilidades, iterações e relacionamentos entre atividades.

### 🎯 Objetivos Principais

- ✅ **Gestão de Usuários** - Sistema completo de autenticação e autorização
- ✅ **Organização de Times** - Criação e gerenciamento de equipes de trabalho
- ✅ **Controle de Projetos** - Projetos complexos com múltiplos times
- 🔄 **Planejamento de Sprints** - Gestão de iterações e entregas (em desenvolvimento)
- 🔄 **Itens de Trabalho** - Features, histórias, bugs e sub-tasks (em desenvolvimento)

## 🚀 Início Rápido

1. **[[https://github.com/mariduartea/api-gestao-projetos/wiki/2.-Configura%C3%A7%C3%A3o-do-ambiente-de-desenvolvimento](Configure o ambiente)]** - Instale Python, Poetry, Docker e outras ferramentas
2. **[[https://github.com/mariduartea/api-gestao-projetos/wiki/3.-Inicializa%C3%A7%C3%A3o-da-aplica%C3%A7%C3%A3o](Inicialize a aplicação)]** - Execute banco de dados e API
3. **[Explore a API](https://github.com/mariduartea/api-gestao-projetos/wiki/1.-API-de-Gest%C3%A3o-de-Projetos-Scrum)** - Documentação completa dos endpoints
4. **🌐 Acesse**: http://localhost:8000/docs para documentação interativa

```bash
# Comando rápido para executar
poetry shell && docker-compose up taskflow_database -d && poetry run task run
```

## 🛠️ Stack Tecnológica

### Backend & Core
- **FastAPI** 0.115.8 - Framework web moderno e rápido
- **Python** 3.12 - Linguagem de programação
- **SQLAlchemy** - ORM para banco de dados
- **PostgreSQL** - Banco de dados relacional
- **Alembic** - Migrações de banco de dados

### Segurança & Autenticação
- **JWT** - Autenticação via tokens
- **Argon2** - Hash seguro de senhas
- **Pydantic** - Validação de dados

### Desenvolvimento & Testes
- **pytest** - Framework de testes (99% cobertura unitária)
- **pytest-bdd** - Testes comportamentais (86% cobertura E2E)
- **TestContainers** - Testes com containers isolados
- **Factory Boy** - Fábrica de dados para testes

### DevOps & Deploy
- **Docker** + **Docker Compose** - Containerização
- **GitHub Actions** - CI/CD pipeline
- **Ruff** - Linting e formatação de código

## 📊 Status Atual do Projeto

### ✅ Implementado e Funcional
- **Sistema de Usuários** - CRUD completo com autenticação JWT
- **Gestão de Times** - Criação, edição e controle de acesso
- **Projetos Multi-Time** - Projetos complexos com vários times
- **Testes Abrangentes** - 99% cobertura unitária + 86% E2E
- **API Documentada** - Swagger UI e Redoc integrados
- **CI/CD Pipeline** - Testes automatizados no GitHub Actions

### 🔄 Em Desenvolvimento
- **Sistema de Sprints** - Planejamento e acompanhamento de iterações
- **Itens de Trabalho** - Features, histórias de usuário, bugs e sub-tasks
- **Dashboard de Métricas** - Visualização de progresso e performance

## 🏗️ Arquitetura do Sistema

O projeto segue uma **arquitetura em 6 camadas**:

1. **Presentation** - Interface de usuário e documentação
2. **Router** - Roteamento HTTP e endpoints FastAPI
3. **Business** - Lógica de negócio e regras de validação
4. **Data** - Modelos de dados e schemas Pydantic
5. **Data Access** - Acesso ao banco de dados via SQLAlchemy
6. **Infrastructure** - Configurações, segurança e serviços externos

### 📖 Recursos Externos
- **FastAPI Docs**: https://fastapi.tiangolo.com/
- **SQLAlchemy Docs**: https://docs.sqlalchemy.org/
- **Poetry Docs**: https://python-poetry.org/docs/

## 👥 Autor(as)

**Mariana Rebouças**
- Email: marianarda14@gmail.com
- GitHub: [@mariduartea](https://github.com/mariduartea)
- LinkedIn: [Mariana Rebouças](https://linkedin.com/in/mariana-reboucas)

**Beatriz Sousa**
- Email: anab.araujos@gmail.com
- GitHub: [abas0](https://github.com/abas0)
- LinkedIn: [Beatriz Sousa](https://www.linkedin.com/in/beatriz-asousa/)


---

## 🎓 Contexto Acadêmico

Este projeto foi desenvolvido como **Trabalho de Conclusão de Curso (TCC)** para a pós graduação em Testes Ágeis com foco em:
- Aplicação prática de metodologias ágeis
- Desenvolvimento de APIs REST modernas
- Implementação de arquiteturas escaláveis
- Práticas de DevOps e testes automatizados

---