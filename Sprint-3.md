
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

| Métrica | Valor |
|----------|-------|
| Maior complexidade antes da refatoração | **X** |
| Maior complexidade após a refatoração | **X** |
| Quantidade de métodos acima do limite | **X** |
| Limite estabelecido | **< 10** |

**Análise:**  
Após a execução do Saikuro, foram identificados **X** métodos com complexidade ciclomática superior ao recomendado. Após a refatoração, todos os métodos passaram a apresentar complexidade inferior a 10.

---

## ABC Score (RubyCritic)

| Métrica | Valor |
|----------|-------|
| Maior ABC Score antes da refatoração | **X** |
| Maior ABC Score após a refatoração | **X** |
| Quantidade de métodos refatorados | **X** |
| Limite estabelecido | **< 20** |

**Análise:**  
Os métodos com maior ABC Score foram reorganizados por meio da separação de responsabilidades e extração de métodos auxiliares, reduzindo sua complexidade.

---

## Cobertura de Testes (SimpleCov)

| Componente | Cobertura |
|------------|-----------|
| Models | **X%** |
| Controllers | **X%** |
| Cobertura total | **X%** |

**Análise:**  
Após a execução do SimpleCov, os componentes implementados pelo grupo atingiram cobertura superior a 90%.

---

## Happy Path e Sad Path

| Item | Situação |
|------|----------|
| Happy Path | ✔ |
| Sad Path | ✔ |
| Total de cenários executados | **X** |

Todos os cenários de teste possuem caminhos de sucesso (**Happy Path**) e caminhos de erro (**Sad Path**), garantindo o comportamento esperado tanto para entradas válidas quanto inválidas.

---

## Documentação (RDoc)

| Item | Valor |
|------|-------|
| Métodos documentados | **X** |
| Controllers documentados | **X** |
| Models documentados | **X** |
| Services documentados | **X** |

Todos os métodos implementados pelo grupo receberam documentação contendo:

- Descrição do método;
- Parâmetros recebidos;
- Valor de retorno;
- Possíveis efeitos colaterais.

---

# Comparação Antes × Depois

| Item | Antes | Depois |
|------|--------|---------|
| Complexidade ciclomática máxima | **X** | **X** |
| ABC Score máximo | **X** | **X** |
| Cobertura dos testes | **X%** | **X%** |
| Métodos documentados | **X** | **X** |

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

Os resultados obtidos nas ferramentas foram:

- **Maior complexidade ciclomática:** X → X
- **Maior ABC Score:** X → X
- **Cobertura total dos testes:** X%
- **Métodos documentados:** X
- **Métodos refatorados:** X

As refatorações realizadas não alteraram o comportamento do sistema, preservando todas as funcionalidades implementadas nas sprints anteriores e tornando o código mais organizado, legível e de fácil manutenção.