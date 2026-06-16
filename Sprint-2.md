# Sprint 2

> Para informações sobre a equipe, papéis ágeis e política de branching, consulte a página [Sprint 1](Sprint-1).

**Branch de entrega:** `sprint-2`
**Prazo:** 09/06/2026

---

## Escopo

Implementação de todas as funcionalidades cujos cenários BDD foram especificados na Sprint 1, com testes RSpec cobrindo caminhos feliz e triste de cada feature.

---

## Funcionalidades Implementadas

### Ana Luísa Reis Nascente

| Issue | Funcionalidade | Regras de Negócio |
| :--- | :--- | :--- |
| #104 | Sistema de Login | Autenticação por e-mail ou matrícula. Menu de gerenciamento visível apenas para admin. |
| #100 | Cadastrar usuários via importação | Usuários importados do SIGAA via JSON. Docentes criados como admin, discentes como user. Duplicados ignorados. |
| #107 | Redefinição de senha | Usuário recebe e-mail com token. Token expira após uso. |
| #106 | Gerenciamento por departamento | Admin visualiza e gerencia apenas turmas do seu próprio departamento. |

### Arthur Henrique Aprigio dos Santos

| Issue | Funcionalidade | Regras de Negócio |
| :--- | :--- | :--- |
| #105 | Definição de senha (1º acesso) | Usuário define senha no primeiro acesso via link enviado no cadastro. Nova senha e confirmação devem coincidir. |
| #98  | Importar dados do SIGAA | Importa turmas, disciplinas e participantes via JSON. Registros existentes não são duplicados. |
| #108 | Atualizar dados do SIGAA | Atualiza registros existentes com dados mais recentes sem criar duplicatas. |
| #101 | Exportar resultados em CSV | Admin exporta respostas de uma avaliação em CSV. Exportação bloqueada se não houver respostas. |

### Maria Luiza Rodrigues de Sousa

| Issue | Funcionalidade | Regras de Negócio |
| :--- | :--- | :--- |
| #102 | Criar template de formulário | Template deve ter título e ao menos uma questão. Questões adicionadas/removidas dinamicamente. |
| #103 | Criar formulário de avaliação | Formulário vinculado a template, turma e período (data início/fim obrigatórias). |
| #111 | Visualizar templates | Listagem com nome e número de questões. Mensagem de estado vazio quando não há templates. |
| #112 | Editar e deletar templates | Edição livre; exclusão bloqueada se template tiver avaliações vinculadas. Deve manter ao menos uma questão. |

### Gabriel de Sousa

| Issue | Funcionalidade | Regras de Negócio |
| :--- | :--- | :--- |
| #109 | Visualizar formulários pendentes | Exibe apenas formulários não respondidos das turmas em que o participante está matriculado. |
| #99  | Responder formulário | Participante responde uma única vez. Submissão duplicada e respostas em branco são bloqueadas. |
| #110 | Visualizar resultados | Admin visualiza respostas agrupadas por questão e total de respondentes. |
| #113 | Formulário para docentes ou discentes | Admin define o público-alvo (docentes ou discentes) ao criar o formulário. |

---

## Testes RSpec

| Grupo | Exemplos | Falhas |
| :--- | :---: | :---: |
| Models (User, Template, Avaliacao, Resposta) | 24 | 0 |
| Admin::Turmas | 5 | 0 |
| Admin::Users (importação) | 8 | 0 |
| Templates (CRUD) | 18 | 0 |
| Avaliacoes (criar, responder, resultados) | 20 | 0 |
| Users::Sessions (login/logout) | 7 | 0 |
| Users::Passwords (redefinição e definição) | 12 | 0 |
| ImportDataService | 9 | 0 |
| UpdateDataService | 9 | 0 |
| **Total** | **112** | **0** |

---

## Velocity

| Responsável | Issues | Pontos |
| :--- | :--- | :---: |
| Ana Luísa | #104, #100, #107, #106 | 11 |
| Arthur | #105, #98, #108, #101 | 11 |
| Maria Luiza | #102, #103, #111, #112 | 16 |
| Gabriel | #109, #99, #110, #113 | 14 |
| **Total** | **16 issues** | **51** |
