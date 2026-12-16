
# Requisitos Funcionais — iGlDesk

## Informações do documento

- Projeto: iGlDesk
- Versão: 1.0
- Status: Planejamento
- Desenvolvedor: João Geraldo Bussolo Bevilacqua

## RF01 — Autenticação e gerenciamento de contas

- RF01.01 — Permitir a criação de contas individuais.
- RF01.02 — Permitir autenticação por e-mail e senha.
- RF01.03 — Permitir recuperação e alteração de senha.
- RF01.04 — Permitir edição do perfil pessoal.
- RF01.05 — Permitir logout.
- RF01.06 — Limitar tentativas excessivas de autenticação.
- RF01.07 — Permitir alternar entre organizações vinculadas.

## RF02 — Gerenciamento de organizações

- RF02.01 — Permitir a criação de organizações.
- RF02.02 — Definir o criador como administrador.
- RF02.03 — Gerar códigos de ingresso.
- RF02.04 — Permitir renovar e desativar códigos de ingresso.
- RF02.05 — Permitir configurar a validade dos códigos.
- RF02.06 — Permitir personalização da organização.
- RF02.07 — Garantir o isolamento dos dados entre organizações.
- RF02.08 — Permitir desativar organizações.

## RF03 — Funcionários e permissões

- RF03.01 — Permitir ingresso por código da organização.
- RF03.02 — Permitir aprovação ou recusa de solicitações.
- RF03.03 — Atribuir departamentos e cargos profissionais.
- RF03.04 — Atribuir perfis de acesso.
- RF03.05 — Permitir desligamento de funcionários.
- RF03.06 — Preservar históricos de funcionários desligados.
- RF03.07 — Permitir reativação de funcionários.
- RF03.08 — Consultar funcionários por nome, setor e status.

## RF04 — Departamentos

- RF04.01 — Criar departamentos.
- RF04.02 — Editar departamentos.
- RF04.03 — Vincular funcionários.
- RF04.04 — Definir responsáveis.
- RF04.05 — Consultar equipamentos e chamados por departamento.
- RF04.06 — Desativar departamentos.

## RF05 — Help Desk e catálogo de serviços

- RF05.01 — Permitir abertura de chamados técnicos.
- RF05.02 — Gerar protocolos automaticamente.
- RF05.03 — Categorizar chamados.
- RF05.04 — Classificar impacto, urgência e prioridade.
- RF05.05 — Atribuir técnicos responsáveis.
- RF05.06 — Permitir anexar imagens e documentos.
- RF05.07 — Permitir comunicação entre funcionário e técnico.
- RF05.08 — Alterar status de atendimento.
- RF05.09 — Registrar histórico de alterações.
- RF05.10 — Registrar soluções técnicas.
- RF05.11 — Permitir reabertura de chamados.
- RF05.12 — Permitir avaliação do atendimento.
- RF05.13 — Controlar prazos de SLA.
- RF05.14 — Vincular chamados a equipamentos.
- RF05.15 — Permitir registrar ocorrências específicas.
- RF05.16 — Disponibilizar catálogo de serviços de TI.
- RF05.17 — Permitir personalização do catálogo por organização.
- RF05.18 — Classificar chamados por tipo e impacto.
- RF05.19 — Permitir ocorrências fora das categorias existentes.
- RF05.20 — Restringir a visualização de incidentes sensíveis.
- RF05.21 — Permitir anotações internas da equipe técnica.
- RF05.22 — Permitir transferência de chamados entre técnicos.
- RF05.23 — Permitir cancelamento mediante justificativa.
- RF05.24 — Permitir fechamento automático configurável.
- RF05.25 — Permitir aprovação prévia de serviços específicos.

## RF06 — Inventário de equipamentos

- RF06.01 — Cadastrar equipamentos.
- RF06.02 — Gerenciar códigos de patrimônio.
- RF06.03 — Registrar especificações técnicas.
- RF06.04 — Vincular equipamentos a funcionários.
- RF06.05 — Vincular equipamentos a departamentos.
- RF06.06 — Registrar datas de aquisição e garantia.
- RF06.07 — Registrar transferências.
- RF06.08 — Consultar histórico de utilização.
- RF06.09 — Filtrar equipamentos por categoria e situação.
- RF06.10 — Permitir baixa patrimonial.
- RF06.11 — Gerar QR Codes de identificação.
- RF06.12 — Armazenar documentos relacionados aos equipamentos.

## RF07 — Manutenções

- RF07.01 — Registrar manutenções preventivas e corretivas.
- RF07.02 — Registrar técnico responsável.
- RF07.03 — Registrar custos.
- RF07.04 — Registrar peças substituídas.
- RF07.05 — Agendar manutenções.
- RF07.06 — Consultar histórico de manutenção.
- RF07.07 — Vincular manutenções a chamados técnicos.
- RF07.08 — Registrar resultados dos reparos.

## RF08 — Dashboard e indicadores

- RF08.01 — Exibir quantidade de chamados.
- RF08.02 — Exibir chamados por status e prioridade.
- RF08.03 — Exibir indicadores por departamento.
- RF08.04 — Exibir equipamentos cadastrados.
- RF08.05 — Exibir funcionários ativos.
- RF08.06 — Exibir indicadores de atendimento.
- RF08.07 — Exibir chamados recentes.
- RF08.08 — Personalizar indicadores conforme o perfil de acesso.

## RF09 — Segurança e auditoria

- RF09.01 — Implementar controle de acesso baseado em funções.
- RF09.02 — Registrar eventos de autenticação.
- RF09.03 — Registrar operações administrativas.
- RF09.04 — Registrar alterações de permissões.
- RF09.05 — Permitir consulta aos registros de auditoria.
- RF09.06 — Revogar acessos de funcionários desligados.
- RF09.07 — Implementar autenticação de dois fatores.
- RF09.08 — Gerenciar sessões de usuários.

## RF10 — Relatórios

- RF10.01 — Gerar relatórios de chamados.
- RF10.02 — Gerar relatórios de inventário.
- RF10.03 — Gerar relatórios de manutenção.
- RF10.04 — Permitir filtros por período e departamento.
- RF10.05 — Exportar relatórios em PDF.
- RF10.06 — Exportar relatórios em Excel.

## RF11 — Notificações

- RF11.01 — Notificar alterações em chamados.
- RF11.02 — Notificar novas solicitações de ingresso.
- RF11.03 — Notificar técnicos sobre novas atribuições.
- RF11.04 — Notificar vencimentos e prazos.
- RF11.05 — Permitir notificações em tempo real.

## RF12 — Base de conhecimento

- RF12.01 — Criar artigos técnicos.
- RF12.02 — Organizar artigos por categoria.
- RF12.03 — Pesquisar soluções e tutoriais.
- RF12.04 — Controlar publicação de artigos.
- RF12.05 — Permitir edição e arquivamento de artigos.

## RF13 — Licenças de software

- RF13.01 — Cadastrar licenças.
- RF13.02 — Controlar quantidade disponível.
- RF13.03 — Registrar atribuições.
- RF13.04 — Controlar vencimentos.
- RF13.05 — Registrar histórico de utilização.

## RF14 — Monitoramento de infraestrutura

- RF14.01 — Disponibilizar agente para Windows.
- RF14.02 — Coletar informações de hardware autorizadas.
- RF14.03 — Coletar informações do sistema operacional.
- RF14.04 — Monitorar espaço de armazenamento.
- RF14.05 — Identificar softwares instalados.
- RF14.06 — Registrar última comunicação dos dispositivos.
- RF14.07 — Gerar alertas de infraestrutura.
- RF14.08 — Permitir inventário automatizado.

## RF15 — Modo demonstração

- RF15.01 — Permitir demonstração sem cadastro.
- RF15.02 — Criar ambientes temporários e isolados.
- RF15.03 — Disponibilizar dados fictícios.
- RF15.04 — Permitir testar diferentes perfis de acesso.
- RF15.05 — Permitir restaurar os dados da demonstração.
- RF15.06 — Excluir ambientes expirados automaticamente.
- RF15.07 — Limitar o consumo de recursos.
- RF15.08 — Desabilitar integrações externas reais.

## RF16 — Onboarding e Offboarding

- RF16.01 — Gerenciar processos de entrada de funcionários.
- RF16.02 — Gerenciar processos de desligamento.
- RF16.03 — Disponibilizar checklists de atividades.
- RF16.04 — Registrar entrega e devolução de equipamentos.
- RF16.05 — Controlar solicitações de liberação e revogação de acessos.
- RF16.06 — Acompanhar pendências dos processos.
- RF16.07 — Preservar históricos.

## RF17 — Administração da plataforma

- RF17.01 — Permitir gerenciamento global de organizações.
- RF17.02 — Acompanhar indicadores de utilização.
- RF17.03 — Gerenciar ambientes de demonstração.
- RF17.04 — Monitorar disponibilidade da plataforma.
- RF17.05 — Permitir suspensão administrativa de organizações.
- RF17.06 — Restringir acesso a informações privadas das organizações.

## RF18 — Progressive Web App (PWA)

- RF18.01 — Permitir instalação da aplicação em dispositivos compatíveis.
- RF18.02 — Disponibilizar ícone próprio da aplicação.
- RF18.03 — Permitir execução em janela independente.
- RF18.04 — Permitir atualização centralizada.

## Escopo de desenvolvimento

### Versão 1.0 — MVP

- Autenticação e contas.
- Organizações multi-tenant.
- Ingresso por código e aprovação administrativa.
- Funcionários, departamentos e permissões.
- Help Desk, ocorrências e catálogo de serviços.
- Inventário de equipamentos.
- Histórico básico de manutenções.
- Dashboard.
- Auditoria básica.
- Modo demonstração.
- Administração básica da plataforma.

### Versão 2.0 — Gestão corporativa

- PWA.
- Controle de SLA.
- Relatórios PDF e Excel.
- Notificações em tempo real.
- Base de conhecimento.
- Licenças de software.
- QR Codes.
- Autenticação de dois fatores.
- Avaliação de atendimento.
- Onboarding e Offboarding com checklists.

### Versão 3.0 — Infraestrutura

- Agente Windows.
- Inventário automatizado.
- Monitoramento de hardware.
- Monitoramento de armazenamento.
- Inventário de softwares.
- Alertas de infraestrutura.

## Observações

Os requisitos representam funcionalidades planejadas.
Sua implementação será realizada progressivamente,
conforme as versões e prioridades do projeto.

Este documento deverá ser atualizado durante
o desenvolvimento do iGlDesk.
