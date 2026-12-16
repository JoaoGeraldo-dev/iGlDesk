
# Arquitetura de Software — iGlDesk

## Informações do documento

- Projeto: iGlDesk
- Versão: 1.0
- Status: Planejamento
- Desenvolvedor: João Geraldo Bussolo Bevilacqua

## 1. Visão geral

O iGlDesk será uma plataforma SaaS multi-tenant
voltada ao gerenciamento de serviços, ativos e
operações de tecnologia da informação.

A aplicação adotará uma arquitetura de monólito
modular, com separação entre frontend, backend
e banco de dados.

## 2. Arquitetura geral

```mermaid
flowchart TD
    A[Usuarios e organizacoes] --> B[Frontend React e TypeScript]
    B -->|HTTPS e REST| C[Backend Spring Boot]
    C --> D[Spring Security]
    C --> E[Modulos de negocio]
    E --> F[(MySQL)]
    E --> G[Armazenamento de arquivos]
    H[Agente Windows futuro] -->|API autenticada| C
```

## 3. Stack tecnológica

### Backend

- Java 21 LTS.
- Spring Boot.
- Spring Security.
- Spring Data JPA.
- Hibernate.
- Bean Validation.
- Flyway.
- Maven.
- Swagger / OpenAPI.

### Frontend

- React.
- TypeScript.
- Tailwind CSS.
- Vite.
- React Router.
- Recharts.
- Lucide Icons.

### Banco de dados

- MySQL Server.
- MySQL Workbench.
- InnoDB.
- Flyway.

### Infraestrutura

- Docker.
- Docker Compose.
- GitHub Actions.
- Variáveis de ambiente.
- HTTPS.
- Monitoramento de disponibilidade.

### Tecnologias futuras

- WebSocket.
- Progressive Web App (PWA).
- Python para agente Windows.

## 4. Arquitetura do backend

O backend será organizado por módulos de negócio,
com separação interna de responsabilidades.

### Estrutura proposta

```text
backend/
└── src/
    ├── main/
    │   ├── java/
    │   │   └── com/igldesk/
    │   │       ├── auth/
    │   │       ├── security/
    │   │       ├── tenant/
    │   │       ├── user/
    │   │       ├── organization/
    │   │       ├── membership/
    │   │       ├── department/
    │   │       ├── ticket/
    │   │       ├── catalog/
    │   │       ├── asset/
    │   │       ├── maintenance/
    │   │       ├── dashboard/
    │   │       ├── audit/
    │   │       ├── demo/
    │   │       ├── platform/
    │   │       ├── config/
    │   │       └── shared/
    │   └── resources/
    │       ├── application.yml
    │       └── db/migration/
    └── test/
```

### Responsabilidades internas

- Controller: receber requisições HTTP.
- Service: executar regras de negócio.
- Repository: realizar operações no banco.
- Entity: representar entidades persistidas.
- DTO: transportar dados entre camadas.
- Mapper: converter entidades e DTOs.
- Exception: padronizar tratamento de erros.

Entidades do banco não deverão ser expostas
diretamente pela API.

## 5. Arquitetura multi-tenant

Será adotado o modelo:

Shared Database, Shared Schema.

Todas as organizações compartilharão a mesma
estrutura de banco de dados.

Os registros corporativos serão identificados
pelo atributo organization_id.

### Regras de isolamento

- Validar a identidade do usuário autenticado.
- Validar seu vínculo ativo com a organização.
- Validar as permissões correspondentes.
- Restringir consultas à organização autorizada.
- Impedir relacionamentos entre organizações.
- Aplicar restrições de integridade no MySQL.
- Implementar testes automatizados de isolamento.

O identificador enviado pelo frontend nunca
será considerado autorização suficiente.

## 6. Autenticação e autorização

A autenticação será implementada utilizando
Spring Security.

As senhas serão protegidas por BCrypt.

O sistema utilizará controle de acesso baseado
em funções (RBAC).

### Perfis corporativos

- ADMIN.
- GESTOR_TI.
- TECNICO.
- FUNCIONARIO.

### Perfil global

- SUPER_ADMIN.

O perfil global será independente dos vínculos
corporativos.

As sessões deverão possuir expiração e revogação.

O mecanismo definitivo de autenticação e
gerenciamento de sessões será validado antes
da implementação do módulo de segurança.

## 7. Arquitetura do frontend

```text
frontend/
├── public/
├── src/
│   ├── assets/
│   ├── components/
│   ├── features/
│   ├── pages/
│   ├── layouts/
│   ├── hooks/
│   ├── services/
│   ├── contexts/
│   ├── types/
│   ├── routes/
│   ├── styles/
│   └── utils/
├── package.json
└── vite.config.ts
```

O frontend deverá utilizar componentes
reutilizáveis e tipagem estática com TypeScript.

As regras críticas de segurança permanecerão
sob responsabilidade do backend.

## 8. Comunicação com a API

A comunicação será realizada por API REST,
utilizando JSON como formato principal.

### Padrão de versionamento

/api/v1/

### Exemplos de endpoints planejados

- POST /api/v1/auth/register
- POST /api/v1/auth/login
- POST /api/v1/auth/logout
- GET /api/v1/organizations
- POST /api/v1/organizations
- POST /api/v1/organizations/join
- GET /api/v1/organizations/{id}/members
- GET /api/v1/organizations/{id}/tickets
- POST /api/v1/organizations/{id}/tickets
- GET /api/v1/organizations/{id}/assets

### Respostas HTTP

- 200: operação realizada.
- 201: recurso criado.
- 204: operação concluída sem conteúdo.
- 400: requisição inválida.
- 401: usuário não autenticado.
- 403: acesso não autorizado.
- 404: recurso não encontrado.
- 409: conflito de negócio.
- 429: limite de requisições excedido.
- 500: erro interno.

## 9. Armazenamento de arquivos

Anexos e documentos serão armazenados
separadamente do conteúdo principal do banco.

O MySQL armazenará seus metadados e referências.

O acesso aos arquivos deverá respeitar as
permissões e o isolamento das organizações.

O provedor de armazenamento será definido
durante a implementação.

## 10. Ambientes

### Desenvolvimento

- Backend local.
- Frontend local.
- MySQL local.
- Dados fictícios de desenvolvimento.

### Testes

- Banco de dados isolado.
- Testes unitários.
- Testes de integração.
- Testes de autorização.
- Testes de interface.

### Produção

- Comunicação HTTPS.
- Credenciais protegidas.
- Backups.
- Logs estruturados.
- Monitoramento.
- Infraestrutura em containers.

## 11. Infraestrutura e CI/CD

O Docker será introduzido progressivamente.

O GitHub Actions será utilizado para:

- Compilar o projeto.
- Executar testes automatizados.
- Validar alterações.
- Verificar a qualidade do código.
- Preparar processos de entrega contínua.

## 12. Segurança de configurações

Credenciais reais não deverão ser incluídas
no repositório GitHub.

Serão utilizadas variáveis de ambiente e
arquivos locais ignorados pelo Git.

O arquivo .env.example conterá somente
exemplos de configuração, sem segredos reais.

## 13. Decisões arquiteturais

| Decisão | Escolha |
|---|---|
| Arquitetura | Monólito modular |
| Comunicação | API REST |
| Multi-tenancy | Shared Database, Shared Schema |
| Banco | MySQL |
| Autorização | RBAC |
| Frontend | React e TypeScript |
| Migrações | Flyway |
| Versionamento | Git e GitHub |
| Repositório | Monorepo |
| Containers | Docker |
| Instalação futura | PWA |

## 14. Observações

Esta arquitetura representa o planejamento inicial.

As decisões poderão ser refinadas conforme
o desenvolvimento e os testes do iGlDesk.

Microsserviços não fazem parte do escopo inicial.
