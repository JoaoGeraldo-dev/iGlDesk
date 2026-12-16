
# Controle de Acesso — RBAC — iGlDesk

## Informações do documento

- Projeto: iGlDesk
- Versão: 1.0
- Status: Planejamento
- Desenvolvedor: João Geraldo Bussolo Bevilacqua

## 1. Objetivo

O iGlDesk utilizará Role-Based Access Control
(RBAC) para controlar as operações disponíveis
a cada usuário.

As permissões serão validadas diretamente
no backend.

## 2. Perfis de acesso

### SUPER_ADMIN

Administrador global da plataforma.

Responsabilidades:

- Gerenciar organizações cadastradas.
- Acompanhar indicadores globais.
- Monitorar disponibilidade.
- Gerenciar demonstrações.
- Suspender organizações mediante justificativa.
- Consultar auditoria administrativa global.

Não possui acesso automático ao conteúdo
privado das organizações.

### ADMIN

Administrador de uma organização.

Responsabilidades:

- Configurar a organização.
- Gerenciar códigos de ingresso.
- Aprovar e recusar funcionários.
- Gerenciar permissões.
- Gerenciar departamentos e cargos.
- Consultar auditoria da organização.
- Administrar operações corporativas.

### GESTOR_TI

Responsável pela gestão das operações de TI.

Responsabilidades:

- Distribuir chamados.
- Gerenciar prioridades.
- Supervisionar técnicos.
- Gerenciar inventário.
- Gerenciar catálogo de serviços.
- Acompanhar indicadores.
- Gerenciar manutenções.
- Gerar relatórios.

### TECNICO

Responsável pelo atendimento técnico.

Responsabilidades:

- Atender chamados atribuídos.
- Registrar soluções.
- Registrar anotações internas.
- Consultar inventário.
- Cadastrar equipamentos.
- Registrar manutenções.
- Criar rascunhos de artigos técnicos.

### FUNCIONARIO

Usuário solicitante de serviços de TI.

Responsabilidades:

- Abrir ocorrências.
- Solicitar serviços.
- Acompanhar chamados próprios.
- Responder solicitações dos técnicos.
- Confirmar soluções.
- Solicitar reabertura.
- Consultar equipamentos próprios.
- Consultar artigos publicados.

## 3. Matriz de permissões

Legenda:

- Sim: operação permitida.
- Não: operação proibida.
- Limitado: depende do escopo autorizado.

| Operação | ADMIN | GESTOR_TI | TECNICO | FUNCIONARIO |
|---|---|---|---|---|
| Configurar organização | Sim | Não | Não | Não |
| Gerenciar códigos de ingresso | Sim | Não | Não | Não |
| Aprovar funcionários | Sim | Não | Não | Não |
| Recusar solicitações | Sim | Não | Não | Não |
| Alterar permissões | Sim | Não | Não | Não |
| Desligar funcionários | Sim | Não | Não | Não |
| Reativar funcionários | Sim | Não | Não | Não |
| Consultar funcionários | Sim | Sim | Limitado | Não |
| Gerenciar departamentos | Sim | Não | Não | Não |
| Gerenciar cargos | Sim | Não | Não | Não |
| Abrir chamados | Sim | Sim | Sim | Sim |
| Consultar chamados | Sim | Sim | Limitado | Limitado |
| Distribuir chamados | Sim | Sim | Não | Não |
| Transferir chamados | Sim | Sim | Não | Não |
| Alterar prioridades | Sim | Sim | Limitado | Não |
| Atender chamados | Sim | Sim | Limitado | Não |
| Registrar soluções | Sim | Sim | Limitado | Não |
| Adicionar notas internas | Sim | Sim | Limitado | Não |
| Confirmar chamado próprio | Sim | Sim | Sim | Sim |
| Reabrir chamado próprio | Sim | Sim | Sim | Sim |
| Gerenciar catálogo | Sim | Sim | Não | Não |
| Consultar inventário | Sim | Sim | Sim | Limitado |
| Cadastrar equipamentos | Sim | Sim | Sim | Não |
| Transferir equipamentos | Sim | Sim | Não | Não |
| Realizar baixa patrimonial | Sim | Sim | Não | Não |
| Registrar manutenções | Sim | Sim | Sim | Não |
| Gerenciar licenças | Sim | Sim | Não | Não |
| Visualizar dashboard | Sim | Sim | Limitado | Limitado |
| Exportar relatórios | Sim | Sim | Não | Não |
| Consultar auditoria | Sim | Não | Não | Não |
| Editar base de conhecimento | Sim | Sim | Limitado | Não |
| Consultar artigos publicados | Sim | Sim | Sim | Sim |
| Gerenciar onboarding | Sim | Sim | Limitado | Não |
| Gerenciar offboarding | Sim | Sim | Limitado | Não |
| Monitorar infraestrutura | Sim | Sim | Sim | Não |

## 4. Escopos de acesso

### ADMIN

Acesso administrativo à própria organização,
respeitando restrições adicionais de segurança.

### GESTOR_TI

Acesso aos recursos necessários à gestão
das operações técnicas da organização.

### TECNICO

Acesso aos chamados próprios ou atribuídos.

Pode consultar informações de funcionários
necessárias ao atendimento autorizado.

Pode executar tarefas técnicas atribuídas.

### FUNCIONARIO

Acesso aos próprios chamados, equipamentos,
solicitações e informações pessoais.

## 5. Permissões planejadas

| Identificador | Descrição |
|---|---|
| ORGANIZATION_MANAGE | Gerenciar organização |
| ACCESS_CODE_MANAGE | Gerenciar códigos |
| MEMBER_READ | Consultar funcionários |
| MEMBER_APPROVE | Aprovar funcionários |
| MEMBER_MANAGE | Gerenciar vínculos |
| ROLE_ASSIGN | Atribuir perfis |
| DEPARTMENT_MANAGE | Gerenciar departamentos |
| POSITION_MANAGE | Gerenciar cargos |
| TICKET_CREATE | Abrir chamado |
| TICKET_READ | Consultar chamado |
| TICKET_ASSIGN | Atribuir chamado |
| TICKET_UPDATE | Atualizar chamado |
| TICKET_RESOLVE | Resolver chamado |
| TICKET_REOPEN | Reabrir chamado |
| TICKET_INTERNAL_NOTE | Registrar nota interna |
| SENSITIVE_TICKET_READ | Consultar incidente sensível |
| CATALOG_MANAGE | Gerenciar catálogo |
| ASSET_READ | Consultar equipamentos |
| ASSET_CREATE | Cadastrar equipamentos |
| ASSET_UPDATE | Atualizar equipamentos |
| ASSET_TRANSFER | Transferir equipamentos |
| ASSET_RETIRE | Realizar baixa |
| MAINTENANCE_MANAGE | Gerenciar manutenção |
| DASHBOARD_READ | Consultar indicadores |
| REPORT_EXPORT | Exportar relatórios |
| AUDIT_READ | Consultar auditoria |
| KNOWLEDGE_READ | Consultar artigos |
| KNOWLEDGE_DRAFT | Criar rascunhos |
| KNOWLEDGE_MANAGE | Gerenciar artigos |
| LICENSE_MANAGE | Gerenciar licenças |
| WORKFLOW_MANAGE | Gerenciar processos |
| INFRASTRUCTURE_READ | Monitorar infraestrutura |

Possuir uma permissão não elimina a necessidade
de validar o escopo do recurso solicitado.

## 6. Fluxo de autorização

```mermaid
flowchart TD
    A[Requisicao] --> B{Autenticado?}
    B -->|Nao| C[HTTP 401]
    B -->|Sim| D{Vinculo ativo?}
    D -->|Nao| E[HTTP 403]
    D -->|Sim| F{Permissao adequada?}
    F -->|Nao| E
    F -->|Sim| G{Recurso autorizado?}
    G -->|Nao| H[HTTP 403 ou 404]
    G -->|Sim| I[Executar operacao]
    I --> J[Auditar quando necessario]
```

## 7. Regras de segurança

- Negar acesso por padrão.
- Validar permissões no backend.
- Validar vínculos ativos.
- Validar a organização do recurso.
- Impedir elevação indevida de privilégios.
- Impedir a remoção do último administrador.
- Auditar alterações de permissões.
- Revogar acessos de funcionários desligados.
- Não confiar exclusivamente no frontend.
- Impedir acesso indevido por manipulação de IDs.
- Separar permissões globais e corporativas.

## 8. Incidentes sensíveis

Incidentes de segurança poderão possuir
restrições adicionais de acesso.

A autorização deverá considerar o perfil,
a permissão específica e o vínculo do usuário
com o incidente.

As regras detalhadas serão definidas antes
da implementação desse recurso.

## 9. Usuários em múltiplas organizações

Um usuário poderá possuir diferentes perfis
em diferentes organizações.

Exemplo:

| Organização | Perfil |
|---|---|
| Empresa Alpha | ADMIN |
| Empresa Beta | TECNICO |
| Empresa Gamma | FUNCIONARIO |

O perfil utilizado deverá corresponder ao
vínculo ativo da organização selecionada.

## 10. Modo demonstração

Visitantes poderão alternar entre perfis
dentro do próprio ambiente de demonstração.

Essa funcionalidade não poderá conceder acesso
a organizações reais ou permissões globais.

## 11. Testes obrigatórios

- Autenticação inválida.
- Usuário sem vínculo ativo.
- Usuário sem permissão.
- Acesso a recurso de outra organização.
- Tentativa de elevação de privilégio.
- Tentativa de remover o último administrador.
- Acesso após desligamento.
- Consulta indevida de anotações internas.
- Acesso indevido a incidentes sensíveis.
- Manipulação de identificadores.
- Isolamento entre ambientes de demonstração.

## 12. Observações

As permissões serão implementadas
progressivamente conforme os módulos.

A matriz deverá ser atualizada sempre
que novas funcionalidades forem adicionadas.
