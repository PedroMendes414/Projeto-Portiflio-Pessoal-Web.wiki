### Checklist de Teste - US 001 (Login de Usuário)
| ID | Descrição | Resultado Esperado | Camada |
|:---|:---|:---|:---|
| 001.1 | Preencher login com usuário 'Admin' válido e senha válida | Usuário é logado e redirecionado para o dashboard | WEB |
| 001.2 | Preencher login com usuário 'Normal' válido e senha válida | Usuário é logado e redirecionado para o dashboard | WEB |
| 001.3 | Tentar logar (Admin) com o campo 'Senha' vazio | Mensagem de erro 'Senha obrigatória' é exibida | WEB |
| 001.4 | Tentar logar (Normal) com o campo 'Senha' vazio | Mensagem de erro 'Senha obrigatória' é exibida | WEB |
| 001.5 | Tentar logar com usuário válido mas senha inválida | Mensagem de erro 'Usuário ou senha inválidos' é exibida | WEB |

***

### Checklist de Teste - US 002 (Registro de Artigo)
| ID | Descrição | Resultado Esperado | Camada |
|:---|:---|:---|:---|
| 002.1 | Preencher 'Título' e 'Descrição' e clicar em 'Salvar' | Artigo é salvo e aparece na lista do dashboard | WEB |
| 002.2 | Clicar em 'Salvar' com o campo 'Descrição' vazio | Mensagem de erro 'A descrição é obrigatória' é exibida | WEB |
| 002.3 | Clicar em 'Salvar' com o campo 'Título' vazio | Mensagem de erro 'Título é obrigatório' é exibida | WEB |
| 002.4 | Clicar em 'Salvar' com 'Título' e 'Descrição' vazios | Mensagem de erro 'Título é obrigatório' é exibida | WEB |

***

### Checklist de Teste - US 003 (Remoção de Artigo)
| ID | Descrição | Resultado Esperado | Camada |
|:---|:---|:---|:---|
| 003.1 | Usuário 'Admin' clica em 'Remover' no seu próprio artigo | Artigo é removido com sucesso da lista | WEB |
| 003.2 | Usuário 'Admin' clica em 'Remover' em artigo de outro usuário | Artigo é removido com sucesso da lista | WEB |
| 003.3 | Usuário 'Normal' clica em 'Remover' no seu próprio artigo | Artigo é removido com sucesso da lista | WEB |
| 003.4 | Usuário 'Normal' clica em 'Remover' no seu próprio artigo | O botão 'Remover' está desabilitado ou oculto | WEB |

***

### Checklist de Teste - US 004.1 (Busca de artigos por Texto)
| ID | Descrição | Resultado Esperado | Camada |
|:---|:---|:---|:---|
| 004.1 | Digitar um título de artigo existente e clicar em 'Buscar' | A lista é atualizada exibindo apenas o artigo encontrado | WEB |
| 004.2 | Digitar um título de artigo inexistente e clicar em 'Buscar' | A lista fica vazia e exibe 'Nenhum resultado encontrado' | WEB |

### Checklist de Teste - US 004.2 (Listagem de artigos)
| ID | Descrição | Resultado Esperado | Camada |
|:---|:---|:---|:---|
| 004.3 | Acessar o dashboard (quando existem artigos cadastrados) | A tela exibe a lista de artigos | WEB |
| 004.4 | Acessar o dashboard (quando não há artigos cadastrados) | A tela exibe a mensagem 'Nenhum resultado encontrado (Lista vazia)' | WEB |

***

### Checklist de Teste - US 005 (Registro de Novo Usuário)
| ID | Descrição | Resultado Esperado | Camada |
|:---|:---|:---|:---|
| 005.1 | Registrar novo usuário 'Admin' com dados válidos | Usuário é criado e redirecionado para o Login | WEB |
| 005.2 | Registrar novo usuário 'Normal' com dados válidos | Usuário é criado e redirecionado para o Login | WEB |
| 005.3 | Tentar registrar (Admin) com o campo 'Senha' vazio | Mensagem de erro 'Senha obrigatória' é exibida | WEB |
| 005.4 | Tentar registrar (Normal) com o campo 'Senha' vazio | Mensagem de erro 'Senha obrigatória' é exibida | WEB |
| 005.5 | Tentar registrar com senha inválida (Ex: < 6 chars) | Mensagem de erro 'Senha não cumpre requisitos' é exibida | WEB |
| 005.6 | Tentar registrar com o campo 'Usuário' (Email) vazio | Mensagem de erro 'Email obrigatório' é exibido | WEB |
| 005.7 | Tentar registrar com um 'Usuário' (Email) que já existe | Mensagem de erro 'Usuario já em uso' é exibida | WEB |

***

### Checklist de Teste - US 006 (Visualizar Detalhes do Artigo)
| ID | Descrição | Resultado Esperado | Camada |
|:---|:---|:---|:---|
| 006.1 | Clicar no botão 'Ver Detalhes' de um artigo na lista | Redireciona para a tela com os detalhes daquele artigo | WEB |
| 006.2 | Na tela de detalhes, clicar no botão 'Voltar' | Retorna para a tela de listagem de artigos (dashboard) | WEB |