# Projeto CAMAAR - Sprint 1

**Escopo do Projeto:** Sistema para avaliação de atividades académica.

## Membros da Equipe
* Ana Luísa Reis Nascente - [211045688]
* Arthur Henrique Aprigio dos Santos - [23200048]
* Gabriel de Sousa - [211056000]
* Maria Luiza Rodrigues - [221007223]

## Papéis Ágeis
* **Scrum Master:** [Ana Luísa]
* **Product Owner:** [Maria Luiza]

## Funcionalidades e Regras de Negócio

| Issue | Funcionalidade | Responsável | Regras de Negócio | Pontos (Velocity) |
| :--- | :--- | :--- | :--- | :--- |
| #104 | Sistema de Login | [Ana Luísa] | Acesso por e-mail/matrícula e senha. O menu de gestão deve ficar visível apenas para o administrador. | [3] |
| #105 | Definição de Senha | Arthur] | As palavras-passe nova e de confirmação devem coincidir. | [2] |
| #102 | Criar Template de Formulário | Maria Luiza | O modelo criado deve conter obrigatoriamente, pelo menos, uma questão associada. | [3] |
| #109 | Visualizar Formulários | [Gabriel] | O sistema deve renderizar apenas os formulários pendentes das turmas em que o participante tem vínculo ativo. | [2] |

## Política de Branching
1. **Repositório de Trabalho:** O desenvolvimento colaborativo ocorre num *fork* do repositório original do CAMAAR, onde todos os membros da equipa têm acesso de escrita.
2. **Nomenclatura e Criação de Branches:** Para o desenvolvimento das funcionalidades de cada fase, criamos uma branch isolada cujo nome corresponde à sprint em curso (ex: `sprint-1`) no nosso *fork*.
3. **Commits Individuais e Partilha:** Cada membro da equipa é responsável por codificar a sua respetiva *feature* e efetuar os seus próprios *commits* diretamente nesta branch partilhada da sprint.
4. **Integração e Pull Request Único:** Uma vez que todos os elementos da equipa concluam os seus *commits*, um único Pull Request é enviado a partir da nossa branch (ex: `<fork>/CAMAAR:sprint-1`) para o repositório base (`EngSwCIC/CAMAAR:main`).
5. **Congelamento da Branch:** Após a submissão do Pull Request, a branch da sprint correspondente fica estritamente congelada, não sendo permitida a adição de quaisquer novos *commits*.
