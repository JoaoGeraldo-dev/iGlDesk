
# iGlDesk

**Controle. Organização. Liderança.**

## Sobre o projeto

O iGlDesk é uma plataforma de gerenciamento de serviços e ativos de TI (ITSM), desenvolvida no modelo SaaS multi-tenant.

Seu objetivo é centralizar as operações de TI de empresas, oferecendo gerenciamento de chamados, equipamentos, funcionários, manutenções, segurança e indicadores de desempenho.

O nome iGlDesk é inspirado no conceito de In-Game Leader (IGL) do Counter-Strike, representando liderança, organização e estratégia.

## Funcionalidades planejadas

- Autenticação e gerenciamento de usuários.
- Organizações independentes (multi-tenant).
- Ingresso em organizações por código de acesso.
- Aprovação administrativa de funcionários.
- Controle de acesso baseado em funções (RBAC).
- Help Desk e catálogo de serviços.
- Gerenciamento de incidentes.
- Inventário de equipamentos.
- Gestão de funcionários e departamentos.
- Histórico de manutenções.
- Dashboard e indicadores.
- Segurança e auditoria.
- Base de conhecimento.
- Relatórios e notificações.
- Monitoramento de infraestrutura.
- Modo demonstração.

## Tecnologias

### Backend
- Java
- Spring Boot
- Spring Security
- Spring Data JPA
- Flyway

### Frontend
- React
- TypeScript
- Tailwind CSS

### Banco de dados
- MySQL
- MySQL Workbench

### Infraestrutura e qualidade
- Docker
- GitHub Actions
- Swagger / OpenAPI
- JUnit
- Mockito
- Playwright

## Arquitetura

O projeto utilizará uma arquitetura de monólito modular, com separação entre frontend, backend e banco de dados.

O isolamento entre organizações será implementado por meio de uma arquitetura multi-tenant, utilizando banco de dados e esquema compartilhados.

## Status do projeto

Em desenvolvimento.

## Desenvolvedor

João Geraldo Bussolo Bevilacqua

GitHub: https://github.com/JoaoGeraldo-dev

## Licença

Este projeto está licenciado sob a MIT License.
