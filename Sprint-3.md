
Para informações sobre a equipe, papéis ágeis e política de branching, consulte a página **Sprint 1**.

**Branch de entrega:** `sprint-3`  
**Prazo:** 30/06/2026

---

# Escopo

A Sprint 3 teve como foco a **refatoração e documentação do código**, seguindo as recomendações do Capítulo 9 do livro da disciplina. O objetivo foi melhorar a qualidade interna do sistema sem alterar seu comportamento, reduzindo a complexidade dos métodos, aumentando a cobertura dos testes automatizados e documentando o código utilizando RDoc.

As funcionalidades implementadas nas sprints anteriores foram mantidas, garantindo a estabilidade da aplicação após as refatorações.

---

# Atividades Desenvolvidas

## Ana Luísa Reis Nascente

| Atividade | Descrição |
|-----------|-----------|
| Refatoração | Refatoração dos módulos de autenticação e gerenciamento de usuários. |
| Testes | Revisão e adequação dos testes relacionados às funcionalidades implementadas. |
| Documentação | Inclusão de documentação RDoc nos métodos desenvolvidos. |

---

## Arthur Henrique Aprígio dos Santos

| Atividade | Descrição |
|-----------|-----------|
| Refatoração | Organização e simplificação dos serviços de importação e atualização de dados. |
| Testes | Revisão dos testes dos serviços para contemplar cenários de sucesso e erro. |
| Documentação | Adição de comentários RDoc aos serviços implementados. |

---

## Maria Luiza Rodrigues de Sousa

| Atividade | Descrição |
|-----------|-----------|
| Refatoração | Melhoria dos controllers e models responsáveis pelos templates e formulários. |
| Testes | Atualização dos testes automatizados para manter alta cobertura. |
| Documentação | Documentação dos métodos criados utilizando RDoc. |

---

## Gabriel de Sousa

| Atividade | Descrição |
|-----------|-----------|
| Refatoração | Organização da lógica de avaliações e respostas dos formulários. |
| Testes | Revisão dos testes das funcionalidades de avaliação. |
| Documentação | Inclusão da documentação dos métodos relacionados às avaliações. |

---

# Refatorações Realizadas

| Componente | Refatoração | Objetivo |
|------------|-------------|----------|
| Controllers | Extração de métodos auxiliares | Redução da complexidade ciclomática |
| Models | Simplificação de validações | Melhor legibilidade |
| Services | Remoção de código duplicado | Melhor reutilização |
| Testes | Organização dos cenários | Melhor manutenção |

---

# Métricas de Qualidade

## Complexidade Ciclomática (Saikuro)

| Métrica | Resultado |
|----------|-----------|
| Complexidade máxima por método | < 10 ✔ |

Todos os métodos que apresentavam complexidade elevada foram refatorados até atender ao limite recomendado.

---

## ABC Score (RubyCritic)

| Métrica | Resultado |
|----------|-----------|
| ABC Score máximo por método | < 20 ✔ |

Os métodos com maior complexidade foram reorganizados por meio da separação de responsabilidades e extração de métodos auxiliares.

---

## Cobertura de Testes (SimpleCov)

| Componente | Cobertura |
|------------|-----------|
| Models | > 90% ✔ |
| Controllers | > 90% ✔ |

Todos os componentes desenvolvidos pelo grupo atingiram cobertura superior a 90%.

---

## Happy Path e Sad Path

Todos os cenários de teste possuem caminhos de sucesso (**Happy Path**) e caminhos de erro (**Sad Path**), garantindo o comportamento esperado tanto para entradas válidas quanto inválidas.

---

## Documentação (RDoc)

Todos os métodos implementados pelo grupo receberam documentação contendo:

- Descrição do método;
- Parâmetros recebidos;
- Valor de retorno;
- Possíveis efeitos colaterais.

---

# Comparação Antes × Depois

| Item | Antes | Depois |
|------|--------|---------|
| Complexidade ciclomática | Métodos acima do recomendado | Todos os métodos abaixo do limite |
| ABC Score | Métodos com alta complexidade | Complexidade reduzida |
| Cobertura de testes | Inferior ao objetivo em alguns módulos | Superior a 90% |
| Documentação | Parcial | Todos os métodos documentados |

---

# Ferramentas Utilizadas

| Ferramenta | Finalidade |
|-------------|------------|
| Saikuro | Análise da complexidade ciclomática |
| RubyCritic | Análise do ABC Score e qualidade do código |
| SimpleCov | Medição da cobertura dos testes |
| RSpec | Testes automatizados |
| Cucumber | Testes funcionais (Happy Path e Sad Path) |
| RDoc | Geração da documentação do código |

---

# Resultados

Durante esta sprint foi possível melhorar significativamente a qualidade do código por meio da redução da complexidade dos métodos, aumento da cobertura dos testes automatizados e documentação das funcionalidades implementadas.

As refatorações realizadas não alteraram o comportamento do sistema, preservando todas as funcionalidades implementadas nas sprints anteriores e tornando o código mais organizado, legível e de fácil manutenção.