
# Requisitos Não Funcionais — iGlDesk

## Informações do documento

- Projeto: iGlDesk
- Versão: 1.0
- Status: Planejamento
- Desenvolvedor: João Geraldo Bussolo Bevilacqua

## RNF01 — Segurança da informação

- Utilizar HTTPS no ambiente de produção.
- Armazenar senhas utilizando BCrypt.
- Implementar controle de acesso baseado em funções (RBAC).
- Validar permissões diretamente no backend.
- Limitar tentativas excessivas de autenticação.
- Implementar expiração e revogação de sessões.
- Proteger contra SQL Injection, XSS e CSRF.
- Validar os dados recebidos pela API.
- Proteger credenciais e variáveis de ambiente.
- Nunca armazenar senhas ou tokens sensíveis em logs.
- Utilizar as recomendações da OWASP como referência.

## RNF02 — Isolamento multi-tenant

- Garantir o isolamento dos dados entre organizações.
- Validar o vínculo do usuário com a organização.
- Validar as permissões em cada operação protegida.
- Restringir consultas e alterações ao escopo autorizado.
- Impedir referências entre registros de organizações diferentes.
- Implementar testes automatizados de isolamento.
- Impedir que usuários manipulem identificadores para obter acesso indevido.

## RNF03 — Desempenho

- Buscar tempo de resposta de até 500 ms no percentil 95 das operações comuns da API.
- Suportar inicialmente 100 usuários simultâneos em testes de carga.
- Utilizar paginação em consultas com grandes volumes de dados.
- Otimizar consultas ao banco de dados.
- Utilizar índices adequados.
- Evitar processamento e requisições desnecessárias.

## RNF04 — Escalabilidade

- Permitir crescimento da quantidade de organizações.
- Permitir crescimento da quantidade de usuários.
- Adotar arquitetura de monólito modular.
- Permitir expansão dos módulos sem comprometer funcionalidades existentes.
- Preparar a infraestrutura para expansão futura.

## RNF05 — Disponibilidade

- Estabelecer meta inicial de disponibilidade mensal de 99,5%.
- Monitorar a disponibilidade da aplicação.
- Implementar verificações de saúde do backend.
- Registrar falhas e indisponibilidades.
- Garantir recuperação adequada após falhas.

## RNF06 — Usabilidade

- Possuir interface intuitiva e minimalista.
- Manter identidade visual consistente.
- Disponibilizar temas claro e escuro.
- Utilizar interfaces responsivas.
- Exibir mensagens claras de sucesso e erro.
- Disponibilizar modais acessíveis para autenticação.
- Permitir navegação por teclado.
- Evitar animações e efeitos visuais excessivos.
- Adotar WCAG 2.2 nível AA como referência de acessibilidade.

## RNF07 — Compatibilidade

- Suportar Google Chrome.
- Suportar Microsoft Edge.
- Suportar Mozilla Firefox.
- Permitir utilização em computadores e dispositivos móveis.
- Suportar instalação como PWA em navegadores compatíveis.

## RNF08 — Manutenibilidade

- Organizar o backend por módulos e responsabilidades.
- Utilizar componentes reutilizáveis no frontend.
- Seguir princípios SOLID quando aplicáveis.
- Adotar padrões consistentes de nomenclatura.
- Evitar duplicação desnecessária de código.
- Documentar decisões técnicas relevantes.
- Manter separação entre regras de negócio e interface.

## RNF09 — Confiabilidade e integridade

- Utilizar transações em operações críticas.
- Garantir integridade referencial no banco de dados.
- Preservar históricos de operações relevantes.
- Realizar backups periódicos.
- Estabelecer intervalo máximo inicial de 24 horas entre backups.
- Realizar testes de restauração.
- Tratar exceções de maneira padronizada.

## RNF10 — Auditoria e rastreabilidade

- Registrar operações administrativas relevantes.
- Registrar alterações de permissões.
- Registrar eventos de autenticação.
- Identificar autor, organização, operação, data e resultado.
- Impedir alterações indevidas nos registros de auditoria.
- Armazenar datas e horários em UTC.
- Restringir acesso aos registros de auditoria.

## RNF11 — Privacidade e proteção de dados

- Aplicar princípios da LGPD.
- Coletar apenas informações necessárias.
- Restringir acesso a informações pessoais.
- Definir políticas de retenção e exclusão de dados.
- Utilizar exclusivamente dados fictícios no modo demonstração.
- Exigir autorização para coleta de informações dos dispositivos.
- Não coletar informações pessoais desnecessárias pelo agente de monitoramento.

## RNF12 — Portabilidade e infraestrutura

- Permitir execução em ambiente local.
- Permitir execução por meio de containers Docker.
- Utilizar Docker Compose para organização dos serviços.
- Separar configurações de desenvolvimento e produção.
- Permitir implantação em infraestrutura de nuvem.
- Utilizar variáveis de ambiente para configurações sensíveis.

## RNF13 — Testabilidade

- Implementar testes unitários.
- Implementar testes de integração.
- Implementar testes de segurança.
- Implementar testes de interface.
- Implementar testes de carga.
- Buscar cobertura mínima de 80% nos módulos críticos do backend.
- Validar operações autorizadas e não autorizadas.
- Testar obrigatoriamente o isolamento entre organizações.

## RNF14 — Documentação

- Documentar requisitos funcionais e não funcionais.
- Documentar regras de negócio.
- Documentar arquitetura do sistema.
- Documentar o modelo de banco de dados.
- Documentar permissões de acesso.
- Documentar endpoints utilizando OpenAPI.
- Manter instruções de instalação e execução.
- Atualizar a documentação durante o desenvolvimento.

## RNF15 — Observabilidade

- Implementar logs estruturados.
- Monitorar erros da aplicação.
- Monitorar desempenho da API.
- Monitorar disponibilidade dos serviços.
- Disponibilizar indicadores de saúde da aplicação.
- Evitar exposição de informações sensíveis em logs.

## RNF16 — Versionamento e integração contínua

- Utilizar Git para versionamento.
- Utilizar GitHub como repositório central.
- Utilizar Flyway para migrações do banco de dados.
- Utilizar mensagens de commit padronizadas.
- Implementar pipelines com GitHub Actions.
- Executar testes automatizados nos pipelines.
- Impedir o versionamento de credenciais e segredos.

## Metas técnicas iniciais

| Indicador | Meta |
|---|---|
| Usuários simultâneos | 100 |
| Tempo de resposta da API (p95) | Até 500 ms |
| Disponibilidade mensal | 99,5% |
| Cobertura dos módulos críticos | 80% |
| Intervalo entre backups | Até 24 horas |
| Acessos indevidos entre organizações | Zero |

## Ferramentas planejadas

| Ferramenta | Finalidade |
|---|---|
| JUnit | Testes unitários do backend |
| Mockito | Simulação de dependências |
| Testcontainers | Testes de integração |
| Vitest | Testes do frontend |
| Playwright | Testes de interface |
| Postman | Testes de API |
| k6 | Testes de carga |
| OWASP ZAP | Testes de segurança |
| SonarQube | Análise de qualidade do código |
| Swagger / OpenAPI | Documentação da API |
| Flyway | Migrações do banco de dados |
| Docker Compose | Infraestrutura |
| GitHub Actions | CI/CD |

## Observações

As metas de desempenho, disponibilidade e cobertura
representam objetivos iniciais do projeto e deverão
ser validadas por testes durante o desenvolvimento.

As ferramentas e funcionalidades serão introduzidas
progressivamente, conforme as necessidades do iGlDesk.

O ambiente inicial utilizará MySQL local, sem depender
do Docker para iniciar o desenvolvimento.
