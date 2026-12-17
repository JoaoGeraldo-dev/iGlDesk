
# Modelagem do Banco de Dados — iGlDesk

## Informações do documento

- Projeto: iGlDesk
- Versão: 1.0
- Status: Modelagem conceitual
- Desenvolvedor: João Geraldo Bussolo Bevilacqua

## 1. Configurações gerais

| Configuração | Definição |
|---|---|
| Banco de dados | igldesk |
| SGBD | MySQL |
| Ferramenta | MySQL Workbench |
| Engine | InnoDB |
| Encoding | utf8mb4 |
| Migrações | Flyway |
| Arquitetura | Multi-tenant |
| Normalização | Terceira forma normal como referência |

## 2. Padrões de nomenclatura

- Tabelas em inglês e no plural.
- Campos em inglês.
- Utilização de snake_case.
- Chaves primárias denominadas id.
- Chaves estrangeiras com sufixo _id.
- Datas de criação denominadas created_at.
- Datas de atualização denominadas updated_at.
- Datas armazenadas em UTC.

## 3. Tipos de dados

| Finalidade | Tipo |
|---|---|
| Identificadores internos | BIGINT |
| Identificadores públicos | UUID quando necessário |
| Nomes | VARCHAR |
| Descrições | TEXT |
| Valores monetários | DECIMAL |
| Indicadores booleanos | BOOLEAN |
| Datas e horários | DATETIME(6) |
| Datas simples | DATE |
| Estados e classificações | VARCHAR |

## 4. Estratégia multi-tenant

O banco utilizará o modelo Shared Database,
Shared Schema.

As tabelas corporativas possuirão organization_id.

O acesso aos registros será limitado à organização
autorizada para o usuário autenticado.

As chaves estrangeiras compostas serão utilizadas
quando necessário para impedir relacionamentos
entre registros de organizações diferentes.

## 5. Módulo de autenticação e organizações

### users

Armazena as contas individuais.

Campos principais:

- id — PK.
- full_name.
- email.
- password_hash.
- status.
- email_verified_at.
- created_at.
- updated_at.

O e-mail deverá ser único.

### organizations

Armazena as organizações cadastradas.

Campos principais:

- id — PK.
- name.
- slug.
- description.
- logo_url.
- status.
- created_at.
- updated_at.

### organization_members

Armazena os vínculos entre usuários e organizações.

Campos principais:

- id — PK.
- organization_id — FK.
- user_id — FK.
- role_id — FK.
- department_id — FK.
- job_position_id — FK.
- registration_number.
- status.
- joined_at.
- approved_at.
- deactivated_at.
- created_at.
- updated_at.

Um usuário poderá participar de várias organizações.

Não poderão existir vínculos duplicados entre
o mesmo usuário e a mesma organização.

### organization_access_codes

Armazena os códigos de ingresso.

Campos principais:

- id — PK.
- organization_id — FK.
- code_hash.
- created_by_member_id — FK.
- expires_at.
- revoked_at.
- status.
- created_at.

Os códigos deverão ser gerados aleatoriamente
e protegidos contra exposição indevida.

### departments

Armazena os departamentos.

Campos principais:

- id — PK.
- organization_id — FK.
- name.
- description.
- manager_member_id — FK.
- status.
- created_at.
- updated_at.

### job_positions

Armazena os cargos profissionais.

Campos principais:

- id — PK.
- organization_id — FK.
- name.
- description.
- status.
- created_at.
- updated_at.

### roles

Armazena os perfis corporativos.

Campos principais:

- id — PK.
- name.
- description.

### permissions

Armazena as permissões disponíveis.

Campos principais:

- id — PK.
- name.
- description.

### role_permissions

Relaciona perfis e permissões.

Campos principais:

- role_id — FK.
- permission_id — FK.

### user_sessions

Armazena informações das sessões.

Campos principais:

- id — PK.
- user_id — FK.
- session_token_hash.
- created_at.
- expires_at.
- revoked_at.

### password_reset_tokens

Armazena solicitações de recuperação de senha.

Campos principais:

- id — PK.
- user_id — FK.
- token_hash.
- expires_at.
- used_at.
- created_at.

## 6. Módulo Help Desk

### tickets

Armazena os chamados técnicos.

Campos principais:

- id — PK.
- organization_id — FK.
- protocol.
- requester_id — FK para organization_members.
- assigned_member_id — FK.
- category_id — FK.
- service_id — FK.
- asset_id — FK.
- type.
- title.
- description.
- impact.
- urgency.
- priority.
- status.
- is_sensitive.
- resolution.
- created_at.
- updated_at.
- resolved_at.
- closed_at.

### Tabelas relacionadas

- ticket_categories.
- service_catalog.
- ticket_comments.
- ticket_attachments.
- ticket_status_history.
- ticket_assignments.
- ticket_approvals.
- ticket_ratings.
- sla_policies.

As tabelas relacionadas deverão respeitar
o isolamento da organização.

## 7. Módulo de inventário

### assets

Armazena os equipamentos cadastrados.

Campos principais:

- id — PK.
- organization_id — FK.
- category_id — FK.
- asset_code.
- name.
- manufacturer.
- model.
- serial_number.
- description.
- acquisition_date.
- acquisition_cost.
- warranty_expiration.
- status.
- created_at.
- updated_at.

### Tabelas relacionadas

- asset_categories.
- asset_specifications.
- asset_assignments.
- asset_status_history.
- asset_documents.

O código de patrimônio deverá ser único
dentro de cada organização.

O histórico de atribuições deverá ser preservado.

## 8. Módulo de manutenção

### maintenance_records

Armazena os registros de manutenção.

Campos principais:

- id — PK.
- organization_id — FK.
- asset_id — FK.
- ticket_id — FK opcional.
- technician_member_id — FK.
- type.
- description.
- result.
- cost.
- status.
- scheduled_at.
- started_at.
- completed_at.
- created_at.
- updated_at.

### maintenance_parts

Armazena as peças utilizadas em reparos.

Campos principais:

- id — PK.
- organization_id — FK.
- maintenance_id — FK.
- name.
- quantity.
- unit_cost.

## 9. Módulo de auditoria

### audit_logs

Armazena eventos relevantes.

Campos principais:

- id — PK.
- organization_id — FK opcional.
- actor_user_id — FK opcional.
- actor_member_id — FK opcional.
- action.
- resource_type.
- resource_id.
- previous_value.
- new_value.
- result.
- created_at.

### login_attempts

Armazena eventos relacionados à autenticação
e auxilia na limitação de tentativas.

As informações de auditoria não deverão conter
senhas, tokens ou segredos.

## 10. Módulos complementares

### Notificações

- notifications.
- notification_preferences.

### Base de conhecimento

- knowledge_articles.
- knowledge_categories.

### Licenças de software

- software_licenses.
- license_assignments.

### Onboarding e Offboarding

- employee_workflows.
- workflow_tasks.
- workflow_templates.

### Demonstração

- demo_sessions.

### Monitoramento de infraestrutura

- monitoring_agents.
- device_snapshots.
- installed_software.
- infrastructure_alerts.

### Configurações

- organization_settings.

## 11. Diagrama conceitual

```mermaid
erDiagram
    USERS ||--o{ ORGANIZATION_MEMBERS : participates
    ORGANIZATIONS ||--o{ ORGANIZATION_MEMBERS : contains
    ORGANIZATIONS ||--o{ ORGANIZATION_ACCESS_CODES : generates
    ORGANIZATIONS ||--o{ DEPARTMENTS : contains
    ORGANIZATIONS ||--o{ JOB_POSITIONS : contains

    ROLES ||--o{ ORGANIZATION_MEMBERS : defines
    ROLES ||--o{ ROLE_PERMISSIONS : contains
    PERMISSIONS ||--o{ ROLE_PERMISSIONS : grants

    DEPARTMENTS o|--o{ ORGANIZATION_MEMBERS : groups
    JOB_POSITIONS o|--o{ ORGANIZATION_MEMBERS : defines

    ORGANIZATIONS ||--o{ TICKETS : owns
    ORGANIZATION_MEMBERS ||--o{ TICKETS : requests
    TICKETS ||--o{ TICKET_COMMENTS : contains
    TICKETS ||--o{ TICKET_STATUS_HISTORY : records

    ORGANIZATIONS ||--o{ ASSETS : owns
    ASSETS o|--o{ TICKETS : relates
    ASSETS ||--o{ ASSET_ASSIGNMENTS : records
    ASSETS ||--o{ MAINTENANCE_RECORDS : receives

    ORGANIZATIONS o|--o{ AUDIT_LOGS : records
```

O diagrama representa os relacionamentos
principais e não todas as tabelas planejadas.

## 12. Restrições de integridade

### Unicidade

- UNIQUE(email).
- UNIQUE(organization_id, user_id).
- UNIQUE(organization_id, registration_number).
- UNIQUE(organization_id, asset_code).
- UNIQUE(organization_id, protocol).

### Chaves estrangeiras

Relacionamentos corporativos deverão utilizar
chaves estrangeiras compostas quando necessário.

Exemplo conceitual:

FOREIGN KEY (organization_id, asset_id)
REFERENCES assets (organization_id, id)

A tabela referenciada deverá possuir a chave
ou índice único correspondente.

### Outras restrições

- Impedir valores monetários negativos.
- Impedir vínculos corporativos incompatíveis.
- Preservar históricos relevantes.
- Impedir atribuições simultâneas incompatíveis.
- Utilizar transações em operações críticas.

## 13. Índices

Os índices serão definidos conforme as consultas.

Exemplos planejados:

- organization_id.
- organization_id e status.
- organization_id e created_at.
- organization_id e priority.
- organization_id e assigned_member_id.
- organization_id e asset_code.

A criação de índices deverá considerar
desempenho de leitura e escrita.

## 14. Migrações

O Flyway será responsável pelo versionamento
da estrutura do banco.

Exemplo de organização:

```text
db/migration/
├── V1__create_users.sql
├── V2__create_organizations.sql
├── V3__create_roles_and_permissions.sql
├── V4__create_organization_members.sql
└── ...
```

A ordem definitiva deverá respeitar
as dependências entre as tabelas.

Migrações aplicadas não deverão ser
alteradas posteriormente.

Novas alterações deverão receber
novos arquivos de migração.

## 15. Ordem de implementação

1. Autenticação e usuários.
2. Organizações e permissões.
3. Departamentos e cargos.
4. Vínculos e códigos de ingresso.
5. Inventário.
6. Help Desk.
7. Manutenções.
8. Auditoria.
9. Demonstração.
10. Módulos complementares.

## 16. Observações

O modelo representa aproximadamente 46 tabelas
planejadas para todas as versões do projeto.

A modelagem física será realizada progressivamente.

Tipos, tamanhos, valores padrão, índices,
cardinalidades e restrições definitivas deverão
ser validados antes da criação das migrações.

Este documento não representa um script SQL
pronto para execução.

## 17. Diagrama físico da fundação

O diagrama abaixo representa as 12 tabelas iniciais
do iGlDesk e seus relacionamentos.

![Diagrama Entidade-Relacionamento](igldesk-foundation.svg)

[Modelo editável do MySQL Workbench](DER.mwb)