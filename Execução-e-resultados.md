# Resultados dos testes
### US 001 (Login de Usuário)
1. Preencher login com usuário 'Admin' válido e senha válida ✅
2. Preencher login com usuário 'Normal' válido e senha válida ✅
3. Tentar logar (Admin) com o campo 'Senha' vazio ✅
4. Tentar logar (Normal) com o campo 'Senha' vazio ✅
5. Tentar logar com usuário válido mas senha inválida ✅

Casos: 5 Sucesso: 5 ✅ Falha: 0 ❌ Status: Aprovado

***
### US 002 (Registro de Artigo)
1. Preencher 'Título' e 'Descrição' e clicar em 'Salvar' ✅
2. Clicar em 'Salvar' com o campo 'Descrição' vazio  ✅
3. Clicar em 'Salvar' com o campo 'Título' vazio ✅
4. Clicar em 'Salvar' com 'Título' e 'Descrição' vazios ✅

Casos: 4 Sucesso: 4 ✅ Falha: 0 ❌ Status: Aprovado

***
### US 003 (Remoção de Artigo)
1. Usuário 'Admin' clica em 'Remover' no seu próprio artigo ✅
2. Usuário 'Admin' clica em 'Remover' em artigo de outro usuário ✅
3. Usuário 'Normal' clica em 'Remover' no seu próprio artigo ✅
4. Usuário 'Normal' clica em 'Remover' artigo de outro usuário ❌ 

Casos: 4 Sucesso: 3 ✅ Falha: 1 ❌ Status: Pendente

***
### US 004.1 (Busca de artigos por Texto)
1. Digitar um título de artigo existente e clicar em 'Buscar' ✅
2. Digitar um título de artigo inexistente e clicar em 'Buscar' ✅

Casos: 2 Sucesso: 2 ✅ Falha: 0 ❌ Status: Aprovado

### US 004.2 (Listagem de artigos)
1. Acessar o dashboard (quando existem artigos cadastrados) ✅
2. Acessar o dashboard (quando não há artigos cadastrados) ✅

Casos: 2 Sucesso: 2 ✅ Falha: 0 ❌ o Status: Aprovado

***
## US 005 (Registro de Novo Usuário)
1. Registrar novo usuário 'Admin' com dados válidos ✅
2. Registrar novo usuário 'Normal' com dados válidos ✅
3. Tentar registrar (Admin) com o campo 'Senha' vazio ✅
4. Tentar registrar (Normal) com o campo 'Senha' vazio ✅
5. Tentar registrar com senha inválida (Ex: < 6 chars) ❌
6. Tentar registrar com o campo 'Usuário' vazio ✅
7. Tentar registrar com um 'Usuário'  que já existe ✅

Casos: 7 Sucesso: 6 ✅ Falha:1  ❌ Status: Pendente

***
## US 006 (Visualizar artigo)

1. Clicar no botão 'Ver Detalhes' de um artigo na lista ✅
2. Na tela de detalhes, clicar no botão 'Voltar' ✅

Casos: 2 Sucesso: 2 ✅ Falha: 0 ❌ Status: Aprovado

