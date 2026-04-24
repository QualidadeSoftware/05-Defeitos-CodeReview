# 📦 Relatório Final

> **Atividade:** Bug Report Profissional + Code Review Guiado
> **Curso:** Qualidade de Software
> **Professor:** Prof. Claudio Nunes

---

## 👥 Identificação da dupla

| Nome completo | RA | GitHub |
|---|---|---|
| Guilherme Venancio | 231505 | venanc1o |
| Leandro Henrique | 226924 | LeandroBeranger |

**Ambiente de testes:** [Descreva brevemente o setup — ex: Chrome 121 no Windows 11, GitHub Pages do fork, editor web do GitHub]

Chrome 140 no Windows 10, GitHub Pages do fork, editor web do GitHub
---

## 📋 Sumário

- [Parte A — Bug Reports](#parte-a--bug-reports)
- [Parte B — Code Review](#parte-b--code-review)
- [Reflexão final](#-reflexão-final)
- [Declarações](#-declarações)

---

## Parte A — Bug Reports

# 🐛 Bug Reports — Parte A

> Preencha uma seção completa para cada defeito encontrado. O mínimo
> exigido é **3 bug reports**. Apague este bloco antes de entregar.

**Dupla:** Guilherme 231505 + Leandro 226924
**Data da exploração:** 23/04/2026
**Navegador usado:** [Chrome 140]
**Sistema operacional:** [Windows 10]

---

## BUG-001

**Título:** Tarefa pendente duplicando

**Severidade:**  Alta 
**Justificativa da severidade:** Pois o usuário pode se confundir ao ver o número de tarefas pendentes maior do que o total.

**Prioridade:** P2
**Justificativa da prioridade:** Pois trata-se de um erro visual, que pode gerar confusão.

**Ambiente:**
- Navegador: Chrome 140.0
- Sistema Operacional: Windows 10
- Versão da aplicação: TarefaQS v1.0.0

**Passos para reprodução:**
1. Adicionar tarefa
2. Verificar o número total e o número de pendentes

**Resultado esperado:**
Aparecer o mesmo número.

**Resultado obtido:**
Número de tarefas pendentes o dobro.

**Evidência:**
![Descrição da evidência](evidencias/bug-001-captura.png)
<img width="1281" height="1005" alt="image" src="https://github.com/user-attachments/assets/f6d39ab0-df8a-44e7-8a6f-f72f8a8042e3" />


> Se preferir anexar um GIF ou arquivo de log, crie uma pasta
> `evidencias/` ao lado deste arquivo e referencie o arquivo aqui.

**Sugestão de causa raiz (opcional):**
wwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwwww

---

## BUG-002

**Título:** Adicionando tarefa em branco (sem título e sem prazo)

**Severidade:** Média
**Justificativa da severidade:** Pois não faz sentido adicionar uma tarefa sem título e prazo

**Prioridade:** P3
**Justificativa da prioridade:** É um problema que não impacta muito, mas é algo a ser alterado.

**Ambiente:**
- Navegador: Chrome 140
- Sistema Operacional: Windows 10
- Versão da aplicação: TarefaQS v1.0.0

**Passos para reprodução:**
1.Não mudar os campos preenchíveis 
2.Clicar em Adicionar Tarefa
3.

**Resultado esperado:**
Não permitir adicionar tarefa.
**Resultado obtido:**
Adiciona tarefa em branco.
**Evidência:**
<img width="1376" height="998" alt="image" src="https://github.com/user-attachments/assets/b1e110c5-65e3-4c9a-8bfb-969474d1a614" />

**Sugestão de causa raiz (opcional):**

---

## BUG-003

**Título:** Após refresh o as tarefas adicionadas somem.

**Severidade:** Crítica
**Justificativa da severidade:** O usuário precisa ter o controle das suas tarefas.

**Prioridade:** P1
**Justificativa da prioridade:** Precisa resolver para que o usuário tenha a melhor experiência com o produto.

**Ambiente:**
- Navegador: Chrome 140
- Sistema Operacional: Windows 10
- Versão da aplicação: TarefaQS v1.0.0

**Passos para reprodução:**
1.Adicionar uma tarefa
2.Dar F5(Refresh) 
3.

**Resultado esperado:**
Tarefas se manterem mesmo após refresh.
**Resultado obtido:**
Tarefas sumirem.
**Evidência:**
<img width="1801" height="995" alt="image" src="https://github.com/user-attachments/assets/6d6626e9-2a2d-4c10-8691-2da6023b8dc3" />
<img width="1811" height="1018" alt="image" src="https://github.com/user-attachments/assets/a70828f8-d896-4e46-bf85-9ff9f55cea00" />


**Sugestão de causa raiz (opcional):** 
Falta de um banco de dados e login para que o usuário possa salvar suas tarefas.
---

<!-- Para reports adicionais, copie o bloco acima trocando o número. -->

---

## Parte B — Code Review

# 🔎 Formulário — Parte B

> Preencha uma seção por finding. O mínimo esperado é **6 findings**.

**Dupla:** Guilherme 231505  + Leandro 226924
**Data da revisão:** 23/04/2026

---

### Finding #1

**📍 Linha(s):** 10
**🏷 Rótulo:** SQL Injection
**📂 Dimensão:** Segurança
**⚠️ Severidade:** Crítica

**🐛 Problema:**
A query é construída com concatenação de string, permitindo SQL Injection.
**💡 Sugestão de correção:**
// usar query parametrizada
async function buscarUsuarioPorNome(nome) {
  const query = "SELECT * FROM usuarios WHERE nome = ?";
  return db.executarQuery(query, [nome]);
}

**📚 Referência (opcional):**

---

### Finding #2

**📍 Linha(s):** 3
**🏷 Rótulo:** Validação Ausente
**📂 Dimensão:** Validação
**⚠️ Severidade:** média

**🐛 Problema:**
Não há validação dos dados em cadastrarUsuario (ex: tipo inválido, email malformado, senha vazia).
**💡 Sugestão de correção:**
if (!TIPOS_VALIDOS.includes(dados.tipo)) {
  throw new Error('Tipo de usuário inválido');
}
if (!dados.email || !dados.senha) {
  throw new Error('Dados obrigatórios ausentes');
}

---

---
### Finding #3

**📍 Linha(s):** 27
**🏷 Rótulo:** Null pointer
**📂 Dimensão:** Robustez
**⚠️ Severidade:**Alta

**🐛 Problema:**
Na função atualizarEmail, o retorno de db.buscarPorId pode ser null/undefined, causando erro ao acessar u.email.
**💡 Sugestão de correção:**
if (!u) {
  throw new Error('Usuário não encontrado');
}

---

### Finding #4

**📍 Linha(s):**60
**🏷 Rótulo:**Inconsistência
**📂 Dimensão:**Lógica
**⚠️ Severidade:**Alta

**🐛 Problema:**
Inconsistência entre calcularLimiteEmprestimo e calcularLimiteComSuspensao (regras diferentes para casos semelhantes, especialmente atrasos/multa).
**💡 Sugestão de correção:**
Centralizar a regra de negócio ou garantir que ambas sigam a mesma lógica (talvez extrair funções auxiliares ou unificar em uma só função).

---

### Finding #5

**📍 Linha(s):**40
**🏷 Rótulo:**Complexidade alta 
**📂 Dimensão:**Manutenibilidade
**⚠️ Severidade:**Média

**🐛 Problema:**
A função calcularLimiteEmprestimo tem alta complexidade ciclomática (muitos if/else aninhados), dificultando manutenção.
**💡 Sugestão de correção:**
Refatorar usando:

early returns
funções auxiliares
ou tabela de regras

Exemplo:

function calcularProfessor(usuario) { ... }
function calcularAluno(usuario) { ... }

---

### Finding #6

**📍 Linha(s):**Geral
**🏷 Rótulo:**Falta de tratamento
**📂 Dimensão:**Confiabilidade
**⚠️ Severidade:**Média

**🐛 Problema:**
Falta de tratamento de erros nas operações assíncronas (DB, hash, etc.), o que pode causar falhas silenciosas ou crashes.
**💡 Sugestão de correção:**
try {
  await db.insert('usuarios', usuario);
} catch (err) {
  logger.error('Erro ao cadastrar usuário', err);
  throw err;
}

---

### Resumo
| # | Linha | Dimensão         | Rótulo              | Severidade |
| - | ----- | ---------------- | ------------------- | ---------- |
| 1 | ~10   | Segurança        | SQL Injection       | Alta       |
| 2 | ~3    | Validação        | Validação ausente   | Média      |
| 3 | ~27   | Robustez         | Null pointer        | Alta       |
| 4 | ~60   | Lógica           | Inconsistência      | Alta       |
| 5 | ~40   | Manutenibilidade | Complexidade alta   | Média      |
| 6 | Geral | Confiabilidade   | Falta de tratamento | Média      |


### Findings detalhadas

Finding #1 — SQL Injection

🐛 Problema:
A função buscarUsuarioPorNome constrói a query concatenando diretamente o valor recebido (nome). Isso permite que um atacante injete código SQL malicioso (ex: ' OR 1=1 --), podendo acessar ou manipular dados indevidamente. Esse tipo de vulnerabilidade compromete totalmente a segurança do banco de dados.

Finding #2 — Validação Ausente

🐛 Problema:
A função cadastrarUsuario não valida os dados de entrada. Isso permite inserir informações inválidas ou inconsistentes, como tipo fora do padrão, email vazio ou senha inexistente. Pode causar problemas de integridade de dados e falhas futuras no sistema.

Finding #3 — Null Pointer (Erro de referência)

🐛 Problema:
Na função atualizarEmail, o resultado de db.buscarPorId pode ser null ou undefined caso o usuário não exista. O código assume que o objeto sempre existe e tenta acessar u.email, o que pode gerar erro em tempo de execução.

Finding #4 — Inconsistência de Lógica

🐛 Problema:
As funções calcularLimiteEmprestimo e calcularLimiteComSuspensao implementam regras semelhantes, porém com comportamentos diferentes para cenários parecidos (ex: atrasos, multa, suspensão). Isso pode gerar resultados inconsistentes dependendo de qual função é utilizada.

Finding #5 — Alta Complexidade Ciclomática

🐛 Problema:
A função calcularLimiteEmprestimo possui muitos blocos if/else aninhados, tornando o código difícil de entender, testar e manter. Pequenas mudanças podem introduzir novos bugs.

Finding #6 — Falta de Tratamento de Erros

🐛 Problema:
As operações assíncronas (acesso ao banco, hash de senha, etc.) não possuem tratamento de erro. Caso algo falhe, a aplicação pode quebrar ou falhar silenciosamente, dificultando diagnóstico e afetando a confiabilidade.

## 💭 Reflexão final

> Responda em 1-2 parágrafos. Esta reflexão **é obrigatória**.

**Qual dimensão do checklist foi mais difícil aplicar? Por quê?**

A dimensão mais difícil de aplicar foi a de lógica e manutenibilidade, pois exige uma análise mais profunda do comportamento do código e não apenas identificar erros evidentes.

**O que vocês fariam diferente se revisassem o código novamente?**

Se revisássemos o código novamente, dedicaríamos mais tempo a analisar cenários de uso e possíveis casos de borda antes de classificar os problemas.

---

## 📣 Declarações
Boa atividade.

### Uso de IA como parceiro de trabalho

- [ ] Não usamos IA nesta atividade.
- [ ] Usamos IA para esclarecer conceitos teóricos.
- [X] Usamos IA para revisar a redação dos bug reports.
- [X] Usamos IA para discutir se um achado era ou não um defeito.
- [ ] Uso específico: Para realizar a parte B da atividade

### Declaração de autoria

Declaramos que este relatório é de autoria da dupla, que exploramos
pessoalmente a aplicação da Parte A e lemos o código da Parte B. As
findings aqui registradas representam nosso próprio julgamento
técnico juntamente com a IA.
