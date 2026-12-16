
# Regras de Negócio — iGlDesk

## Informações do documento

- Projeto: iGlDesk
- Versão: 1.0
- Status: Planejamento
- Desenvolvedor: João Geraldo Bussolo Bevilacqua

## RN01 — Organizações e multi-tenancy

- RN01.01 — Qualquer usuário poderá criar uma organização.
- RN01.02 — O criador será automaticamente seu administrador.
- RN01.03 — Um usuário poderá participar de múltiplas organizações.
- RN01.04 — As permissões serão independentes em cada organização.
- RN01.05 — Os dados das organizações deverão permanecer isolados.
- RN01.06 — Toda organização ativa deverá possuir pelo menos um administrador ativo.
- RN01.07 — O último administrador não poderá abandonar a organização ou perder seu perfil sem transferir sua responsabilidade.
- RN01.08 — Organizações desativadas não poderão realizar novas operações.
- RN01.09 — Cada organização poderá personalizar suas informações, departamentos, categorias e catálogo de serviços.

## RN02 — Cadastro e ingresso de funcionários

- RN02.01 — Cada conta possuirá um e-mail único.
- RN02.02 — Os códigos de ingresso serão gerados aleatoriamente.
- RN02.03 — O administrador poderá renovar, desativar e configurar a validade dos códigos.
- RN02.04 — Possuir um código válido não garante acesso imediato.
- RN02.05 — Toda solicitação de ingresso dependerá de aprovação administrativa.
- RN02.06 — O solicitante não poderá definir suas próprias permissões.
- RN02.07 — O administrador definirá cargo, departamento e perfil de acesso.
- RN02.08 — Funcionários desligados perderão imediatamente o acesso à organização.
- RN02.09 — O histórico dos funcionários desligados será preservado.
- RN02.10 — Um usuário não poderá possuir vínculos duplicados com a mesma organização.
- RN02.11 — A matrícula, quando informada, deverá ser única dentro da organização.
- RN02.12 — O desligamento de uma organização não deverá afetar os vínculos do usuário com outras organizações.

### Estados do vínculo

- PENDING — Aguardando aprovação.
- ACTIVE — Acesso autorizado.
- REJECTED — Solicitação recusada.
- INACTIVE — Vínculo desativado.

### Fluxo de ingresso

1. O usuário cria ou acessa sua conta.
2. Informa o código da organização.
3. O sistema valida o código.
4. Uma solicitação de ingresso é registrada.
5. O administrador analisa a solicitação.
6. O administrador aprova ou recusa o ingresso.
7. Quando aprovado, o usuário recebe seu perfil de acesso.

## RN03 — Chamados, ocorrências e serviços

- RN03.01 — Todo chamado possuirá um protocolo único dentro da organização.
- RN03.02 — Chamados poderão ser ocorrências específicas ou solicitações de serviço.
- RN03.03 — Título e descrição serão obrigatórios.
- RN03.04 — O solicitante informará o impacto e a urgência.
- RN03.05 — O sistema sugerirá uma prioridade inicial, sujeita à revisão da equipe de TI.
- RN03.06 — Cada chamado poderá possuir um técnico responsável.
- RN03.07 — Toda alteração de status será registrada.
- RN03.08 — O técnico deverá registrar uma solução antes de marcar o chamado como resolvido.
- RN03.09 — O solicitante poderá confirmar a resolução ou solicitar a reabertura.
- RN03.10 — Chamados não poderão ser excluídos permanentemente por usuários comuns.
- RN03.11 — Chamados poderão ser transferidos entre técnicos autorizados.
- RN03.12 — Incidentes sensíveis terão acesso restrito.
- RN03.13 — Anotações internas serão visíveis somente à equipe técnica autorizada.
- RN03.14 — Chamados poderão ser vinculados a equipamentos da mesma organização.
- RN03.15 — Cancelamentos exigirão justificativa.
- RN03.16 — Chamados resolvidos poderão ser fechados automaticamente após prazo configurável.
- RN03.17 — Serviços específicos poderão exigir aprovação antes do atendimento.
- RN03.18 — O funcionário poderá registrar ocorrências não previstas no catálogo.
- RN03.19 — Alterações de prioridade deverão ser registradas no histórico.

### Tipos de chamado

- INCIDENT — Ocorrência ou incidente específico.
- SERVICE_REQUEST — Solicitação de serviço.

### Estados dos chamados

- OPEN — Aberto.
- TRIAGE — Em triagem.
- IN_PROGRESS — Em atendimento.
- WAITING_USER — Aguardando funcionário.
- WAITING_APPROVAL — Aguardando aprovação.
- RESOLVED — Resolvido.
- CLOSED — Fechado.
- REOPENED — Reaberto.
- CANCELLED — Cancelado.

### Fluxo principal

OPEN → TRIAGE → IN_PROGRESS → RESOLVED → CLOSED

Os estados alternativos deverão respeitar as permissões
do usuário e as transições autorizadas pelo backend.

### Matriz de prioridade

| Impacto | Urgência baixa | Urgência média | Urgência alta |
|---|---|---|---|
| Um funcionário | Baixa | Baixa | Média |
| Um departamento | Baixa | Média | Alta |
| Toda a empresa | Média | Alta | Crítica |

### Metas iniciais de SLA

| Prioridade | Meta de primeiro atendimento |
|---|---|
| Crítica | 30 minutos |
| Alta | 2 horas |
| Média | 8 horas |
| Baixa | 24 horas |

Os prazos deverão ser configuráveis por organização.

O SLA será implementado em uma versão posterior ao MVP.

## RN04 — Inventário e patrimônio

- RN04.01 — Cada equipamento possuirá código de patrimônio único dentro da organização.
- RN04.02 — Equipamentos poderão ser vinculados a funcionários ou departamentos.
- RN04.03 — Um equipamento não poderá possuir dois responsáveis individuais simultaneamente.
- RN04.04 — Toda transferência será registrada no histórico.
- RN04.05 — Equipamentos baixados não poderão receber novas atribuições.
- RN04.06 — Equipamentos em manutenção não poderão receber novas atribuições.
- RN04.07 — Funcionários poderão consultar equipamentos sob sua responsabilidade.
- RN04.08 — O desligamento de um funcionário deverá gerar pendências de devolução dos equipamentos.
- RN04.09 — Equipamentos poderão possuir imagens e documentos.
- RN04.10 — A baixa patrimonial exigirá justificativa.
- RN04.11 — O histórico patrimonial será preservado.
- RN04.12 — Equipamentos poderão ser associados a chamados e manutenções.
- RN04.13 — Transferências somente poderão ocorrer entre membros ou departamentos da mesma organização.

### Estados dos equipamentos

- AVAILABLE — Disponível.
- IN_USE — Em utilização.
- MAINTENANCE — Em manutenção.
- RESERVED — Reservado.
- INOPERATIVE — Inoperante.
- RETIRED — Baixado.

## RN05 — Manutenções

- RN05.01 — Toda manutenção deverá estar vinculada a um equipamento.
- RN05.02 — A manutenção poderá ser preventiva ou corretiva.
- RN05.03 — Toda manutenção deverá possuir responsável e descrição.
- RN05.04 — Poderão ser registrados custos, peças e serviços realizados.
- RN05.05 — A conclusão exigirá o registro do resultado.
- RN05.06 — O equipamento deverá retornar a uma situação compatível com seu estado após a manutenção.
- RN05.07 — Manutenções poderão ser originadas de chamados técnicos.
- RN05.08 — O histórico de manutenção deverá ser preservado.
- RN05.09 — Custos registrados não poderão possuir valores negativos.

## RN06 — Departamentos e cargos

- RN06.01 — Cada organização poderá criar seus próprios departamentos.
- RN06.02 — Departamentos poderão possuir responsáveis.
- RN06.03 — Funcionários poderão ser transferidos entre departamentos.
- RN06.04 — Transferências não apagarão históricos anteriores.
- RN06.05 — Departamentos com funcionários ativos deverão ser reorganizados antes da desativação.
- RN06.06 — Cargos profissionais serão independentes dos perfis de acesso.
- RN06.07 — Um departamento não poderá possuir responsáveis vinculados exclusivamente a outra organização.

## RN07 — Segurança e auditoria

- RN07.01 — Toda operação protegida deverá validar a identidade do usuário.
- RN07.02 — Toda operação corporativa deverá validar o vínculo ativo com a organização.
- RN07.03 — As permissões deverão ser verificadas diretamente no backend.
- RN07.04 — Usuários não poderão elevar suas próprias permissões.
- RN07.05 — Alterações de permissões serão auditadas.
- RN07.06 — Senhas nunca serão armazenadas em texto puro.
- RN07.07 — Tentativas excessivas de autenticação serão limitadas.
- RN07.08 — Registros de auditoria não poderão ser editados pelos usuários ou administradores das organizações.
- RN07.09 — Informações sensíveis não deverão ser armazenadas indevidamente nos logs.
- RN07.10 — O super administrador não possuirá acesso automático aos dados internos das empresas.
- RN07.11 — Operações relevantes deverão registrar autor, organização, data, ação e resultado.
- RN07.12 — O desligamento de funcionários deverá revogar seu acesso à organização, inclusive em sessões existentes.
- RN07.13 — Toda consulta corporativa deverá respeitar a organização ativa e o escopo autorizado.
- RN07.14 — O sistema não deverá confiar exclusivamente nos identificadores enviados pelo frontend.
- RN07.15 — Operações sem autorização explícita deverão ser negadas.
- RN07.16 — Códigos de ingresso, tokens e credenciais deverão ser protegidos contra exposição indevida.

## RN08 — Modo demonstração

- RN08.01 — O modo demonstração não exigirá cadastro.
- RN08.02 — Cada visitante receberá um ambiente temporário e isolado.
- RN08.03 — Os ambientes utilizarão exclusivamente dados fictícios.
- RN08.04 — Visitantes poderão testar diferentes perfis de acesso dentro da própria demonstração.
- RN08.05 — Operações não poderão afetar outras demonstrações.
- RN08.06 — Ambientes temporários expirarão automaticamente.
- RN08.07 — Haverá limites de armazenamento e utilização.
- RN08.08 — Demonstrações não poderão acessar organizações reais.
- RN08.09 — Visitantes poderão restaurar os dados originais.
- RN08.10 — Integrações externas e envio real de mensagens serão desabilitados.
- RN08.11 — A troca de perfis não concederá privilégios administrativos sobre a plataforma.

## RN09 — Onboarding e Offboarding

- RN09.01 — Processos de entrada poderão possuir checklists de atividades.
- RN09.02 — A entrega de equipamentos deverá ser registrada.
- RN09.03 — Solicitações de acesso deverão seguir as aprovações necessárias.
- RN09.04 — O desligamento deverá revogar o acesso do funcionário ao iGlDesk na organização.
- RN09.05 — Equipamentos pendentes de devolução deverão ser identificados.
- RN09.06 — Chamados atribuídos ao funcionário deverão ser redistribuídos ou encaminhados para redistribuição.
- RN09.07 — Licenças atribuídas deverão ser analisadas para liberação.
- RN09.08 — Históricos de entrada e desligamento deverão ser preservados.
- RN09.09 — A revogação de acessos externos será inicialmente controlada por tarefas manuais.

## RN10 — Administração da plataforma

- RN10.01 — O perfil SUPER_ADMIN será independente dos perfis corporativos.
- RN10.02 — O super administrador poderá consultar indicadores globais de utilização.
- RN10.03 — O super administrador poderá administrar ambientes de demonstração.
- RN10.04 — Suspensões administrativas deverão possuir justificativa.
- RN10.05 — Operações administrativas globais deverão ser auditadas.
- RN10.06 — O super administrador não poderá utilizar seu perfil global para acessar indiscriminadamente dados privados das organizações.

## Observações

As regras de negócio deverão ser implementadas
principalmente na camada de serviços do backend.

Restrições de integridade também deverão ser aplicadas
diretamente no banco de dados quando apropriado.

O frontend deverá respeitar as permissões e regras,
mas nunca será a única camada responsável pela segurança.

Prazos de expiração, retenção de dados, limites de
utilização e transições detalhadas de status deverão
ser definidos antes da implementação dos respectivos módulos.

Este documento deverá evoluir junto ao projeto.
