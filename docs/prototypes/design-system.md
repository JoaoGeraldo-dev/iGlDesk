
# Design System — iGlDesk

## Informações do documento

- Projeto: iGlDesk
- Versão: 1.0
- Status: Identidade visual aprovada
- Desenvolvedor: João Geraldo Bussolo Bevilacqua

## 1. Identidade da marca

Nome: iGlDesk.

Slogan: Controle. Organização. Liderança.

O nome é inspirado no conceito de In-Game Leader
(IGL) do Counter-Strike.

A marca representa liderança, organização,
estratégia, segurança e tecnologia.

## 2. Direção visual

A identidade combina dois conceitos:

- Corporate Blue.
- Cyber Command.

A interface deverá possuir aparência corporativa,
moderna, tecnológica e minimalista.

O sistema não deverá apresentar aparência de jogo
ou utilizar elementos visuais exagerados.

## 3. Logotipo

O logotipo oficial utiliza uma concha azul
em formato de leque, acompanhada de elementos
que representam tecnologia, segurança,
organização e indicadores.

O logotipo deverá respeitar a imagem
original aprovada durante a prototipação.

Não deverão ser utilizadas as versões
alternativas com búzios.

Aplicações planejadas:

- Landing page.
- Menu lateral.
- Modais de autenticação.
- Favicon.
- Ícone da PWA.
- Documentação.
- Materiais de apresentação.

## 4. Paleta de cores

### Cores principais

| Nome | HEX | Aplicação |
|---|---|---|
| Azul-marinho | #14233C | Menu lateral |
| Azul royal | #2563EB | Botões e ações |
| Cinza claro | #F1F5F9 | Fundo da aplicação |
| Branco | #FFFFFF | Cards e formulários |
| Azul profundo | #0F172A | Textos e títulos |

### Cores semânticas

| Nome | HEX | Aplicação |
|---|---|---|
| Verde | #16A34A | Sucesso |
| Amarelo | #CA8A04 | Atenção |
| Laranja | #EA580C | Prioridade alta |
| Vermelho | #DC2626 | Erros e incidentes críticos |
| Cinza | #64748B | Informações secundárias |

As cores semânticas deverão ser acompanhadas
de textos ou ícones para identificação acessível.

## 5. Tipografia

Fonte principal proposta: Inter.

Fonte alternativa: sans-serif.

### Escala inicial

| Elemento | Tamanho |
|---|---|
| Título principal da landing page | 48 a 64 px |
| Títulos de página | 28 a 32 px |
| Subtítulos | 20 a 24 px |
| Títulos de cards | 14 a 16 px |
| Texto padrão | 14 a 16 px |
| Texto auxiliar | 12 a 14 px |

Os tamanhos deverão ser adaptados
conforme a resolução da tela.

## 6. Espaçamentos

O sistema utilizará uma escala consistente.

- 4 px.
- 8 px.
- 12 px.
- 16 px.
- 24 px.
- 32 px.
- 48 px.
- 64 px.

A interface deverá possuir espaços livres
suficientes para facilitar a leitura.

## 7. Componentes

Componentes reutilizáveis planejados:

- Button.
- Input.
- Select.
- Textarea.
- Checkbox.
- Modal.
- Card.
- Badge.
- Tooltip.
- Dropdown.
- DataTable.
- Sidebar.
- Navbar.
- Pagination.
- Toast.
- Loading.
- EmptyState.
- ConfirmDialog.

Os componentes deverão possuir estados
de foco, carregamento, erro e desativação
quando aplicáveis.

## 8. Botões

### Primário

- Fundo azul royal.
- Texto branco.
- Cantos discretamente arredondados.

### Secundário

- Fundo branco ou transparente.
- Borda azul ou cinza.
- Texto de alto contraste.

### Ações destrutivas

- Vermelho.
- Confirmação adicional quando necessária.

Os botões deverão possuir feedback visual
sem animações excessivas.

## 9. Landing page

A landing page deverá manter a composição
visual aprovada durante a prototipação.

### Cabeçalho

- Logotipo oficial.
- Botão Entrar.
- Botão Criar organização.

### Seção principal

Lado esquerdo:

- Controle.
- Organização.
- Liderança.

O slogan deverá ser acompanhado de uma
descrição objetiva da plataforma.

Ações disponíveis:

- Entrar na minha conta.
- Criar minha organização.
- Ingressar em uma organização.
- Testar demonstração.

Lado direito:

- Prévia inclinada do dashboard.
- Indicadores fictícios.
- Gráficos.
- Chamados recentes.
- Menu lateral corporativo.

A prévia não deverá expor dados reais.

### Seção de funcionalidades

Título:

Tudo o que você precisa em um lugar só.

A seção apresentará seis funcionalidades:

- Help Desk.
- Inventário.
- Funcionários.
- Base de conhecimento.
- Relatórios.
- Segurança.

Funcionalidades ainda não implementadas
deverão ser identificadas adequadamente.

### Diretrizes

- Reduzir elementos decorativos.
- Evitar excesso de informações.
- Preservar o dashboard inclinado.
- Utilizar espaços livres.
- Manter a identidade azul e branca.

## 10. Login e cadastro

A autenticação será apresentada em modais.

### Comportamento

- Modal centralizado.
- Landing page visível ao fundo.
- Desfoque suave do fundo.
- Backdrop blur.
- Botão para fechar.
- Animação discreta.
- Alternância entre login e cadastro.
- Sem recarregamento desnecessário.

O fundo dos modais deverá ser a landing page.

O dashboard interno não deverá aparecer
como ambiente autenticado antes do login.

### Login

Campos:

- E-mail.
- Senha.

Ações:

- Entrar.
- Recuperar senha.
- Criar conta.
- Fechar modal.

### Cadastro

Campos:

- Nome completo.
- E-mail.
- Senha.
- Confirmação de senha.

Ações:

- Criar conta.
- Entrar em uma conta existente.
- Fechar modal.

## 11. Criação de organizações

Após autenticação, o usuário poderá
criar sua própria organização.

Campos iniciais:

- Nome da organização.
- Descrição.
- Segmento.
- Logotipo opcional.

O criador receberá o perfil ADMIN.

## 12. Ingresso em organizações

O ingresso será realizado por código.

A interface deverá informar claramente:

- Código inválido.
- Código expirado.
- Solicitação enviada.
- Aguardando aprovação.
- Solicitação aprovada.
- Solicitação recusada.

## 13. Dashboard administrativo

O dashboard deverá utilizar o layout
corporativo aprovado.

### Menu lateral

- Fundo azul-marinho.
- Ícones discretos.
- Identificação da organização.
- Indicação da página atual.
- Possibilidade de recolhimento.

### Conteúdo principal

- Fundo claro.
- Cards de indicadores.
- Gráficos de atendimento.
- Indicadores de inventário.
- Chamados recentes.
- Filtros quando necessários.

A quantidade de informações deverá ser
adequada ao perfil do usuário.

## 14. Central de chamados

A interface deverá disponibilizar:

- Busca.
- Filtros.
- Paginação.
- Status.
- Prioridades.
- Responsáveis.
- Protocolos.
- Botão para novo chamado.

A abertura de chamados deverá permitir:

- Registrar ocorrência específica.
- Solicitar serviço do catálogo.

## 15. Inventário

A interface deverá disponibilizar:

- Pesquisa de equipamentos.
- Filtros por categoria.
- Filtros por situação.
- Código de patrimônio.
- Responsável.
- Departamento.
- Histórico.
- Ações autorizadas.

## 16. Temas

### Tema claro

- Fundo cinza claro.
- Cards brancos.
- Textos azul profundo.
- Menu lateral azul-marinho.
- Destaques em azul royal.

### Tema escuro

- Fundo azul profundo.
- Superfícies em azul-marinho.
- Textos claros.
- Destaques em azul.
- Contrastes adequados.

O tema selecionado deverá ser preservado
conforme a preferência do usuário.

A paleta definitiva do tema escuro será
validada durante sua implementação.

## 17. Responsividade

A interface deverá se adaptar a:

- Computadores.
- Notebooks.
- Tablets.
- Smartphones.

O foco inicial será a utilização
em computadores de escritório.

## 18. Acessibilidade

- Navegação por teclado.
- Contraste adequado.
- Campos com rótulos.
- Indicadores de foco.
- Mensagens de erro compreensíveis.
- Textos alternativos em imagens.
- Modais com controle de foco.
- Retorno de foco ao fechar modais.
- Informações não dependentes somente de cor.

## 19. Referências visuais

As imagens aprovadas deverão ser armazenadas
na pasta:

docs/prototypes/images/

Referências planejadas:

- logo.png
- landing-page.png
- dashboard.png
- login-modal.png
- register-modal.png

As imagens deverão corresponder aos modelos
aprovados, sem substituição por versões antigas.

## 20. Observações

O design deverá evoluir durante a implementação,
preservando a identidade visual aprovada.

O minimalismo, a consistência e a facilidade
de utilização serão prioridades.

As interfaces restantes serão desenvolvidas
seguindo os mesmos padrões visuais.
