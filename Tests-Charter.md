# Relatório de Sessão - baseada na Heuristica de Sabedoria em Testes com foco em Adotar a Abordagem Contrária
_Inspirado no artigo de John Bach sobre Session-Based Test Management (2001)_

| Data e Hora de Início     | Nome do Testador | Módulo          |
|----------------------------|------------------|-----------------|
| 02 de novembro de 2025 19:33 PM | Pedro Oliverio    | Geral  |

---

## Test Charter:
**Explorar a Funcionalidade de Transferência de Valores**  
Com a Heurística de Sabedoria em Testes com foco em Adotar a Abordagem Contrária  
_Para descobrir se o software lida bem com situações onde o usuário tenta ações contrárias à regra de negócios._

---

### Tamanho da Sessão:
10 minutos

---

## Notas:
1. Na tela de cadastro, realizar uma ajuste para todo usuário que se cadastrar venha como 'normal' por default, pois qualquer um pode se cadastrar como admin.  
2. Apesar deu não conseguir apagar um artigo cadastrado por outro usuário o botão fica visível, o ideal seria ele não aparecer quando não possuo permissão.  
---

## Defeitos:
1. Quando vou cadastrar um artigo e insiro a URL de uma imagem, a imagem não é exibida após o cadastro do artigo

---

## Perguntas:

---

# Relatório de Sessão - baseado na Heuristica de Testes de UI
Inspirado no artigo de John Bach sobre Session-Based Test Management (2001)

| Data e Hora do Início | Nome do Testador | Módulo |
|:---|:---|:---|
| 02 de novembro de 2025 | Pedro Oliverio | Geral |


**Test Charter:** **Explorar a Funcionalidade de Transferência de Valores**  
Com a Heurística de Teste de UI com foco  
Para descobrir se o software lida bem com questões de usabilidade
**Tamanho da Sessão:** 10 minutos


***

### Tamanho da Sessão:
20 minutos

## Notas:
1. Quando realizo o cadastro de usuário, o sistema não retorna uma mensagem informando o sucesso, apenas redireciona para o login .
2. Ao realizar a busca de um artigo, a tela não possui um botão para limpar os filtros.
3. As telas de login e registrar se adequam bem a telas menores, porém a tela de artigos não fica com um layout amigável.
4. Quando removo um artigo seria ideal ter uma mensagem indicando que a exclusão foi feita com sucesso

## Defeitos
1. Deve possuir um feedback visual ao usuário ao se cadastrar na plataforma, indicando sucesso
2. Deve possuir uma mensagem após o login indicando que o login foi feito com sucesso
3. Ao excluir um artigo, uma mensagem indicando a exclusão deveria ser exibida

## Perguntas

