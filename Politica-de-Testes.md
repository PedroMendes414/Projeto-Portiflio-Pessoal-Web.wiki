Baseado na ISO-29119-3.

## Histórico de Mudanças

| ID | Autor | Mudanças | Data e Hora | Aprovadores |
|:---|:---|:---|:---|:---|
| 1.0 | Pedro Oliverio (QA Lead) | Criação inicial da Política de Testes. | 02/11/2025 | N/A |

## Escopo
Esta política se aplica a todas as atividades de teste relacionadas ao sistema de cadastro de artigos QA, abrangendo todos as suas funcionalidades (ex: Registro de usuario, Login, Cadastro de Artigos). O documento define os padrões para testes funcionais, não-funcionais etc.

## Objetivos dos Testes
Os principais objetivos do processo de testes são:

* **Identificar Defeitos Cedo:** Encontrar e reportar defeitos o mais cedo possível.
* **Garantir a Funcionalidade Core:** Assegurar que as regras de negócio críticas (ex: Cadastro de artigos, Permissão de exclusão de artigos funcionem conforme especificado.
* **Mitigar Riscos de Negócio:** Reduzir o risco de falhas.
* **Validar a Qualidade Não-Funcional:** Garantir que o sistema atenda aos requisitos de usabilidade e design.

## Processo de Testes
O processo de testes segue a metodologia Ágil.

1.  **Planejamento:** O QA analisa as User Stories (US) priorizadas e define a estratégia de teste (níveis de teste, tipos de teste necessários) e estima o esforço no "Plano de Testes" .
2.  **Modelagem :** Casos de teste são derivados das US e seus Critérios de Aceite, utilizando técnicas formais (Partição de Equivalência, Valor Limite, Tabela de Decisão). 
3.  **Execução:**
    * **QA:** Executa os testes funcionais (Web) e exploratórios(utilizando de heuristicas e tests charters). Testes automatizados de regressão são executados (CI/CD) antes de subir para a branch principal. Serão utilizados mocks para poder isolar os testes do frontend.
4.  **Report:** Defeitos encontrados são registrados no aba 'Issues', classificados por prioridade (Crítico, Alto, Médio, Baixo) e severidade.
5.  **Melhorias e ajustes:** Melhorias serão registrar na aba 'Issues' porém com uma tag especifica para se diferenciar das tarefas de BUG

## Estrutura da Organização de Testes

* **QA:** Responsavel por testes de ponta-a-ponta (E2E), testes exploratórios, criação e manutenção da suíte de testes automatizados de regressão.

## Mentalidade dos Testadores

* **Mentalidade Destrutiva (Foco no Risco):** O objetivo dos testes nessa aplicação é focar nos cenários negativos, inválidos e inesperados.

## Mensuração do Valor dos Testes

* **Defeitos encontrados** .
* **Cobertura de Testes Automatizados:** % de testes em relação aos requisitos.

## Arquivamento e Reutilização de Artefatos de Teste

* **Planos e Checklists de Teste:** Devem ser armazenados na Wiki do projeto (GitHub Wiki), vinculados às User Stories ou Épicos correspondentes.
* **Scripts de Automação:** Devem ser versionados no repositório Git do projeto, em uma pasta `/tests`.

## Melhoria do Processo de Testes
O processo de testes não é estático e deve ser melhorado continuamente:

1.  **Refatoração da Automação:** Os scripts de teste devem ser revisados e refatorados a para remover testes redundantes e otimizar a velocidade de execução.
2.  **Revisão da Política: ** 