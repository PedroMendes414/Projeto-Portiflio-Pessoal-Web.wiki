# User Stories (Histórias de Usuário) - Aplicação Web (Foco na UI)

## US 001: Autenticação de Usuário (Login)

**Título:** Acessar a plataforma com minhas credenciais

**Como um:** Usuário cadastrado (normal ou admin)
**Eu quero:** Acessar uma página de login onde posso inserir meu email e senha
**Para que:** Eu possa ser autenticado e ter acesso à tela principal de gerenciamento de artigos.

**Regras de Negócio (RN):**
* **RN 01:** O acesso à tela de artigos é restrito; usuários não logados devem ser direcionados para o login.
* **RN 02:** As credenciais inseridas devem ser validadas; o usuário só acessa se os dados estiverem corretos.
* **RN 03:** A sessão do usuário (autenticação) deve ser mantida enquanto ele navega pela área logada.

**Requisitos Funcionais (RF):**
* **RF 01:** Deve existir uma página `/login` (ou rota inicial) contendo um formulário com campos "Email" e "Senha".
* **RF 02:** O campo "Senha" deve mascarar os caracteres digitados.
* **RF 03:** Deve existir um botão "Entrar".
* **RF 04:** Ao submeter o formulário (clicar em "Entrar"), o sistema deve realizar a validação das credenciais.
* **RF 05:** Se as credenciais estiverem corretas, o usuário deve ser redirecionado para a página de listagem de artigos (dashboard).
* **RF 06:** Se as credenciais estiverem incorretas, uma mensagem de erro clara (ex: "Email ou senha inválidos") deve ser exibida na própria tela de login, e o usuário não deve ser redirecionado.
* **RF 07:** Se um usuário tentar acessar a URL do dashboard de artigos diretamente (sem estar logado), ele deve ser automaticamente redirecionado para a página de login.

**Requisitos Não Funcionais (RNF):**
* **RNF 01:** A validação do login (feedback de sucesso ou erro) deve ocorrer em até 3 segundos após o clique.
* **RNF 02:** A página de login deve ser responsiva (adaptar-se a dispositivos móveis).

**Critérios de Aceite (AC):**
* **AC 1:** Dado que estou na tela de login e insiro credenciais válidas, ao clicar "Entrar", sou redirecionado para o dashboard de artigos.
* **AC 2:** Dado que estou na tela de login e insiro um email ou senha incorretos, uma mensagem de erro é exibida e permaneço na tela de login.
* **AC 3:** Dado que tento acessar a URL `/dashboard` (ou similar) sem estar logado, sou redirecionado para a tela `/login`.

---

## US 002: Listagem de Artigos (Dashboard)

**Título:** Visualizar todos os artigos cadastrados

**Como um:** Usuário autenticado
**Eu quero:** Acessar a tela principal (dashboard)
**Para que:** Eu possa ver uma lista de todos os artigos publicados na plataforma.

**Regras de Negócio (RN):**
* **RN 01:** A lista deve exibir todos os artigos cadastrados, independente do autor.
* **RN 02:** Se não houver artigos cadastrados, a tela deve informar o usuário sobre isso.
* **RN 03:** Esta tela deve ser o ponto de partida para as ações de "Cadastrar" e "Remover" artigos.

**Requisitos Funcionais (RF):**
* **RF 01:** Ao carregar a tela, uma lista de artigos deve ser exibida.
* **RF 02:** Cada item na lista deve exibir claramente o `título` e a `descrição` do artigo.
* **RF 03:** Cada item na lista deve ter um botão/ícone de "Remover".
* **RF 04:** A tela deve conter um botão ou link principal com o texto "Cadastrar Novo Artigo" (ou similar).
* **RF 05:** Se a lista de artigos estiver vazia, a interface deve exibir uma mensagem amigável no lugar da lista (ex: "Nenhum artigo cadastrado. Clique em 'Cadastrar Novo Artigo' para começar!").

**Requisitos Não Funcionais (RNF):**
* **RNF 01:** Um indicador visual (ex: "spinner" ou "skeleton screen") deve ser exibido enquanto a lista de artigos está sendo carregada.
* **RNF 02:** A lista deve ser apresentada em um formato legível (ex: cards ou tabela).

**Critérios de Aceite (AC):**
* **AC 1:** Dado que estou logado e acesso o dashboard, vejo uma lista de todos os artigos existentes, cada um com título, descrição e botão "Remover".
* **AC 2:** Dado que estou logado, mas nenhum artigo foi cadastrado, vejo a mensagem "Nenhum artigo cadastrado." (ou similar) e o botão "Cadastrar Novo Artigo".
* **AC 3:** Dado que estou no dashboard, vejo um botão claro para iniciar o cadastro de um novo artigo.

---

## US 003: Cadastro de Artigo

**Título:** Adicionar um novo artigo à plataforma

**Como um:** Usuário autenticado (normal ou admin)
**Eu quero:** Abrir um formulário, preencher os dados (título, descrição, etc.) e salvar
**Para que:** O novo artigo seja publicado e apareça na lista principal (dashboard) para todos os usuários.

**Regras de Negócio (RN):**
* **RN 01:** O `título` é um campo obrigatório para o cadastro.
* **RN 02:** Após o salvamento bem-sucedido, o usuário deve ser levado de volta à lista de artigos, que deve conter o novo item.

**Requisitos Funcionais (RF):**
* **RF 01:** Ao clicar no botão "Cadastrar Novo Artigo" (da US 002), um formulário (modal ou nova página) deve ser exibido.
* **RF 02:** O formulário deve conter campos de entrada para `título`, `descrição` (e/ou `content`).
* **RF 03:** O formulário deve ter um botão "Salvar" (ou "Publicar") e um botão "Cancelar".
* **RF 04:** Se o usuário tentar "Salvar" sem preencher o campo `título`, uma mensagem de erro de validação deve aparecer junto ao campo, e o formulário não deve ser submetido.
* **RF 05:** Ao clicar em "Salvar" com os dados válidos, o formulário deve ser fechado e a lista de artigos (dashboard) deve ser atualizada automaticamente, exibindo o novo artigo.
* **RF 06:** Se o usuário clicar em "Cancelar", o formulário deve ser fechado e nenhum artigo deve ser criado.

**Requisitos Não Funcionais (RNF):**
* **RNF 01:** A atualização da lista de artigos após o cadastro deve ser imediata, sem que o usuário precise recarregar a página (F5).

**Critérios de Aceite (AC):**
* **AC 1:** Dado que estou no dashboard, clico em "Cadastrar Novo Artigo" e o formulário de cadastro é exibido.
* **AC 2:** Dado que preencho o `título` e a `descrição` e clico em "Salvar", o formulário fecha e eu vejo meu novo artigo no topo da lista do dashboard.
* **AC 3:** Dado que tento clicar em "Salvar" com o campo `título` vazio, vejo uma mensagem de erro (ex: "Este campo é obrigatório") e permaneço no formulário.
* **AC 4:** Dado que abro o formulário de cadastro, mas clico em "Cancelar", o formulário fecha e a lista de artigos permanece inalterada.

---

## US 004: Remoção de Artigo (Permissões de Usuário na UI)

**Título:** Remover um artigo da plataforma

**Como um:** Usuário autenticado
**Eu quero:** Clicar no botão "Remover" de um artigo
**Para que:** O artigo seja excluído da plataforma, respeitando minha permissão (se sou o dono ou se sou admin).

**Regras de Negócio (RN):**
* **RN 01:** (Regra de UI) Usuários "normais" só devem ter permissão visual para remover os artigos que eles mesmos criaram.
* **RN 02:** (Regra de UI) Usuários "admin" devem ter permissão visual para remover *qualquer* artigo.
* **RN 03:** Uma confirmação explícita do usuário é necessária antes de executar a remoção.

**Requisitos Funcionais (RF):**
* **RF 01:** (Usuário Normal) O botão "Remover" (ícone de lixeira, etc.) só deve estar habilitado e visível nos cards de artigos que pertencem ao usuário logado.
* **RF 02:** (Usuário Normal) O botão "Remover" deve estar desabilitado ou totalmente oculto nos cards de artigos criados por outros usuários.
* **RF 03:** (Usuário Admin) O botão "Remover" deve estar habilitado e visível em *todos* os cards de artigos.
* **RF 04:** Ao clicar em um botão "Remover" habilitado, um pop-up (modal de confirmação) deve aparecer (ex: "Deseja realmente excluir este artigo? Esta ação não pode ser desfeita.").
* **RF 05:** O modal de confirmação deve ter as opções "Confirmar" (ou "Excluir") e "Cancelar".
* **RF 06:** Se o usuário clicar em "Confirmar", o artigo deve ser removido e desaparecer da lista no dashboard.
* **RF 07:** Se o usuário clicar em "Cancelar", o modal deve fechar e o artigo deve permanecer na lista.

**Requisitos Não Funcionais (RNF):**
* **RNF 01:** A remoção do item da lista (após confirmação) deve ser imediata, sem necessidade de recarregar a página.

**Critérios de Aceite (AC):**
* **AC 1 (Normal - Dono):** Dado que estou logado como "normal", vejo o botão "Remover" habilitado em meu próprio artigo. Ao clicar nele e confirmar, o artigo desaparece da lista.
* **AC 2 (Normal - Terceiro):** Dado que estou logado como "normal", o botão "Remover" está oculto ou desabilitado no artigo de outro usuário, e eu não consigo clicar nele.
* **AC 3 (Admin - Terceiro):** Dado que estou logado como "admin", vejo o botão "Remover" habilitado no artigo de outro usuário. Ao clicar nele e confirmar, o artigo desaparece da lista.
* **AC 4 (Cancelamento):** Dado que clico em "Remover" (em um artigo permitido), mas clico em "Cancelar" no pop-up de confirmação, o pop-up fecha e o artigo permanece na lista.

---

## US 005: Cadastro (Registro) de Novo Usuário

**Título:** Registrar uma nova conta na plataforma

**Como um:** Novo visitante
**Eu quero:** Acessar uma página de "Registrar", preencher meus dados (nome, email, senha) e submeter o formulário
**Para que:** Eu possa criar uma nova conta de usuário "normal" e ter acesso à plataforma.

**Regras de Negócio (RN):**
* **RN 01:** A página de registro deve ser pública (acessível sem login).
* **RN 02:** O email fornecido para o cadastro deve ser único no sistema.
* **RN 03:** O registro através desta página pública deve, por padrão, criar um usuário com perfil "normal".
* **RN 04:** Após o registro bem-sucedido, o usuário deve ser direcionado para a tela de login para poder se autenticar.

**Requisitos Funcionais (RF):**
* **RF 01:** Deve existir uma página `/register` (ou um link/botão "Registrar" na tela de login) que exiba um formulário de cadastro.
* **RF 02:** O formulário deve conter campos de entrada para: "Nome", "Email", "Senha" e "Confirmar Senha".
* **RF 03:** Os campos "Senha" e "Confirmar Senha" devem mascarar os caracteres digitados.
* **RF 04:** O formulário deve ter um botão "Registrar" (ou "Criar Conta").
* **RF 05:** Ao submeter, o sistema deve validar localmente se os campos "Senha" e "Confirmar Senha" são idênticos. Se não forem, deve exibir uma mensagem de erro (ex: "As senhas não conferem").
* **RF 06:** Se as senhas conferirem, o sistema deve tentar realizar o cadastro (consumindo a API).
* **RF 07:** Se a API retornar um erro de email duplicado, uma mensagem clara (ex: "Este email já está em uso") deve ser exibida na tela.
* **RF 08:** Se o registro for bem-sucedido, o usuário deve ser redirecionado para a tela de Login (US 001) e uma mensagem de sucesso deve ser exibida (ex: "Conta criada com sucesso! Faça seu login.").
* **RF 09:** Se um usuário já autenticado tentar acessar a URL `/register`, ele deve ser redirecionado para o dashboard (US 002).

**Requisitos Não Funcionais (RNF):**
* **RNF 01:** A página de registro deve ser responsiva (adaptar-se a dispositivos móveis).
* **RNF 02:** O feedback de validação (erros ou sucesso) deve ocorrer em até 3 segundos após a submissão.

**Critérios de Aceite (AC):**
* **AC 1:** Dado que estou na tela de login, ao clicar em "Registrar", sou redirecionado para a tela de cadastro.
* **AC 2:** Dado que preencho todos os dados (nome, email *novo*, senhas *idênticas*) e clico em "Registrar", sou redirecionado para a tela de Login e vejo uma mensagem de sucesso.
* **AC 3:** Dado que tento registrar com um email que *já existe*, uma mensagem de erro "Este email já está em uso" é exibida e permaneço na tela de registro.
* **AC 4:** Dado que tento registrar com "Senha" e "Confirmar Senha" *diferentes*, uma mensagem de erro "As senhas não conferem" é exibida e permaneço na tela de registro.
* **AC 5:** Dado que tento registrar sem preencher um campo obrigatório (ex: "Email"), uma mensagem de validação (ex: "Campo obrigatório") é exibida.
