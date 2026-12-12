<img width="1600" style="height:auto; border-radius: 12px;" alt="banner" src="image/banner.png" />

# 💀 Detecção de Bad Smells e Refatoração Segura

> Trabalho prático de detecção de *Bad Smells* com ESLint + SonarJS e refatoração guiada por testes de uma classe geradora de relatórios (CSV/HTML) em JavaScript, em 4 passos pequenos e com a suíte de testes sempre verde.

**Curso:** Engenharia de Software
**Disciplina:** Teste de Software
**Professor:** Cleiton Tavares
**Aluno:** Marcos Alberto Ferreira Pinto — Matrícula 857547
**Instituição:** PUC Minas

![JavaScript](https://img.shields.io/badge/JavaScript-ES_Modules-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Node.js](https://img.shields.io/badge/Node.js-ESM-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Jest](https://img.shields.io/badge/Jest-29-C21325?style=for-the-badge&logo=jest&logoColor=white)
![ESLint](https://img.shields.io/badge/ESLint-8-4B32C3?style=for-the-badge&logo=eslint&logoColor=white)
![SonarJS](https://img.shields.io/badge/SonarJS-Cognitive_Complexity-CB2029?style=for-the-badge&logo=sonarqubeserver&logoColor=white)

---

## Sumário

- [Contexto](#-contexto)
- [Resultados em números](#-resultados-em-números)
- [Estrutura do repositório](#-estrutura-do-repositório)
- [Como executar](#️-como-executar)
- [Bad Smells identificados](#-bad-smells-identificados)
- [Detecção automática com ESLint](#-detecção-automática-com-eslint)
- [Refatoração passo a passo](#-refatoração-passo-a-passo)
- [Antes e depois](#-antes-e-depois)
- [Validação do comportamento](#-validação-do-comportamento)
- [Ajustes feitos no repositório original](#-ajustes-feitos-no-repositório-original)
- [Entrega](#-entrega)
- [Referências bibliográficas](#-referências-bibliográficas)

---

## 🎯 Contexto

O arquivo `src/ReportGenerator.js` funciona, mas foi escrito de forma "mal cheirosa": um único método longo, condicionais aninhadas, código duplicado e números soltos no meio da lógica. Ele é difícil de ler, de manter e de estender.

A suíte em `tests/ReportGenerator.test.js` é a **rede de segurança**. Ela testa o *comportamento* (a string do relatório), não a implementação, e por isso permite reescrever o interior da classe sem medo de quebrar o resultado.

O desafio tem três partes:

1. **Analisar:** rodar o ESLint com `eslint-plugin-sonarjs` e identificar os smells, usando a ferramenta e a leitura manual.
2. **Refatorar:** criar `src/ReportGenerator.refactored.js` sem os smells, mantendo a mesma API pública.
3. **Validar:** duplicar o teste (`tests/ReportGenerator.refactored.test.js`), apontá-lo para o arquivo novo e garantir que **todos os testes continuem passando**.

> 📌 **Regra principal:** os testes não podem ser alterados, só duplicados. Na cópia, a única mudança é o `import` da linha 1.

---

## 📊 Resultados em números

| Métrica | Antes | Depois |
|---|:---:|:---:|
| Erros do ESLint (`npx eslint src/`) | 2 | **0** no arquivo refatorado |
| Complexidade cognitiva de `generateReport` | 27 (limite 15) | abaixo do limite |
| Testes passando | 5 de 5 | **10 de 10** (2 suítes) |
| Cadeia `if (reportType === ...)` repetida | 4 vezes | **0** (um formatter por formato) |
| Entradas com saída idêntica ao original | — | **7.200 de 7.200** |

---

## 🗂️ Estrutura do repositório

```
.
├── src/
│   ├── ReportGenerator.js              # código original (com os smells)
│   └── ReportGenerator.refactored.js   # código refatorado
├── tests/
│   ├── ReportGenerator.test.js             # testes originais (não alterados)
│   └── ReportGenerator.refactored.test.js  # cópia, só o import muda
├── scripts/
│   └── comparar-original-refatorado.mjs    # compara as duas versões em 7.200 entradas
├── notas/
│   ├── NOTAS_SMELLS.md                 # análise manual dos smells
│   ├── ESLINT_ANTES.txt                # saída do ESLint antes
│   └── ESLINT_DEPOIS.txt               # saída do ESLint depois
├── prints/                             # capturas de tela usadas no relatório
├── entrega/
│   └── Relatorio_Bad_Smells.pdf        # relatório escrito (4 páginas)
├── image/                              # banners deste README
├── .eslintrc.json                      # ESLint + SonarJS (complexidade cognitiva 15)
├── LEIA-ME.md                          # índice da entrega, item a item
└── package.json
```

> ℹ️ O enunciado cita a pasta `__tests__/`, mas este repositório guarda os testes em `tests/`. Por isso o teste refatorado ficou ao lado do original.

---

## ⚙️ Como Executar

**Pré-requisito:** Node.js com suporte a módulos ES (o projeto usa `"type": "module"`).

```bash
# 1. Instalar as dependências
npm install

# 2. Rodar os testes (rede de segurança): 2 suítes, 10 testes
npm test

# 3. Análise estática do código original: 2 erros
npx eslint src/

# 4. Análise estática só do arquivo refatorado: sem erros
npx eslint src/ReportGenerator.refactored.js

# 5. Comparar original × refatorado em 7.200 entradas
node scripts/comparar-original-refatorado.mjs
```

Saída esperada do passo 5: `casos: 7200, diferenças: 0`.

---

## 🔍 Bad Smells Identificados

A análise manual completa está em [`notas/NOTAS_SMELLS.md`](notas/NOTAS_SMELLS.md). Resumo:

| # | Smell | Onde | Impacto | Técnica aplicada |
|:-:|---|---|---|---|
| 1 | **Long Method** | `generateReport`, ~58 linhas | Cabeçalho, corpo e rodapé misturados; não dá para testar cada parte isolada | Extract Method |
| 2 | **Switch Statements** (condicionais aninhadas) | laço com 4 níveis de `if` | Adicionar um formato (ex.: JSON) exige editar 4 pontos | Decompose Conditional + Replace Conditional with Polymorphism |
| 3 | **Duplicated Code** | linha CSV (2×), linha HTML (2×), `total +=` (4×) | Mudar o formato da linha exige editar dois lugares | Extract Method |
| 4 | **Magic Numbers** | `1000`, `500` e strings `'ADMIN'`, `'USER'`, `'CSV'`, `'HTML'` | O significado só aparece em comentários | Replace Magic Number with Symbolic Constant |

**Observação extra:** o método altera o objeto recebido (`item.priority = true`), um efeito colateral na entrada do chamador. A refatoração preservou esse comportamento porque os testes dependem dele.

**Smell mais crítico:** as condicionais aninhadas (smell 2). Elas pesam mais na complexidade cognitiva, concentram a duplicação e são o maior obstáculo para estender o código.

---

## 🤖 Detecção Automática com ESLint

Saída de `npx eslint src/` antes da refatoração:

| Linha | Regra | Mensagem |
|:-:|---|---|
| 11:3 | `sonarjs/cognitive-complexity` | Complexidade cognitiva 27, limite 15 |
| 43:14 | `sonarjs/no-collapsible-if` | `if` aninhado pode ser fundido com o externo |

**Comparação manual × ferramenta:**

| Smell | A ferramenta apontou? |
|---|---|
| Long Method | Indiretamente (pela complexidade, não pelo tamanho) |
| Condicionais aninhadas | ✅ Sim |
| Duplicated Code | ❌ Não (as regras só comparam funções inteiras idênticas) |
| Magic Numbers | ❌ Não (sem regra ativa) |
| Mutação de `item.priority` | ❌ Não |

A ferramenta quantificou o problema (complexidade exata de 27) e achou um `if` colapsável que a leitura manual não tinha visto. A leitura manual achou o que a ferramenta não cobre. **Os dois métodos se complementam.**

<details>
<summary>📸 Prints da execução</summary>

| ESLint antes | ESLint depois | `npm test` |
|:-:|:-:|:-:|
| ![ESLint antes](prints/print_eslint_antes.jpeg) | ![ESLint depois](prints/print_eslint_depois.jpeg) | ![npm test](prints/print_npm_test.jpeg) |

</details>

---

## 🔧 Refatoração Passo a Passo

Cada técnica virou **um commit**, com `npm test` verde antes de seguir para o próximo. Se um passo quebrasse algum teste, o problema estaria no último commit.

| Commit | Técnica | Smell tratado | O que mudou |
|:-:|---|---|---|
| `f419227` | Replace Magic Number with Symbolic Constant | Magic Numbers | `PRIORITY_THRESHOLD`, `USER_MAX_VALUE`, `ROLE`, `REPORT_TYPE` |
| `0a12208` | Extract Method | Long Method, duplicação | `buildHeader`, `buildRow`, `buildFooter` |
| `7db0956` | Decompose Conditional | Condicionais aninhadas | `markPriority`, `canSee`, `isHighlighted` |
| `a0c0f9c` | Replace Conditional with Polymorphism | Switch Statements | `CsvFormatter`, `HtmlFormatter`, `EmptyFormatter` |

A classe exportada continua com a mesma API do original: só `constructor` e `generateReport`. Todos os helpers são internos ao módulo.

---

## 🔄 Antes e Depois

### ❌ Antes: um método, quatro níveis de aninhamento

```js
for (const item of items) {
  if (user.role === 'ADMIN') {
    if (item.value > 1000) {
      item.priority = true;
    }
    if (reportType === 'CSV') {
      report += `${item.id},${item.name},${item.value},${user.name}\n`;
      total += item.value;
    } else if (reportType === 'HTML') {
      // ... linha HTML com style
      total += item.value;
    }
  } else if (user.role === 'USER') {
    if (item.value <= 500) {
      if (reportType === 'CSV') {
        report += `${item.id},${item.name},${item.value},${user.name}\n`; // duplicado
        total += item.value;
      } else if (reportType === 'HTML') {
        // ... linha HTML sem style (duplicada)
        total += item.value;
      }
    }
  }
}
```

### ✅ Depois: um laço curto e uma classe por formato

```js
generateReport(reportType, user, items) {
  const formatter = FORMATTERS.get(reportType) ?? EMPTY_FORMATTER;
  let report = formatter.header(user);
  let total = 0;

  for (const item of items) {
    markPriority(user, item);
    if (!canSee(user, item)) continue;

    const row = formatter.row(item, user, isHighlighted(user, item));
    if (row !== '') {
      report += row;
      total += item.value;
    }
  }

  report += formatter.footer(total);
  return report.trim();
}
```

**Ganho prático:** para criar o formato JSON, basta escrever um `JsonFormatter` com `header`, `row` e `footer` e registrá-lo no `Map` de formatters. `generateReport` não muda.

---

## ✅ Validação do Comportamento

A refatoração só vale se o comportamento ficar idêntico. Foram usadas duas camadas de verificação:

1. **Suíte de testes:** as duas suítes (original e refatorada) passam, 10 de 10.
2. **Comparação em massa:** o script [`comparar-original-refatorado.mjs`](scripts/comparar-original-refatorado.mjs) executa as duas versões com **7.200 combinações** de entrada e compara a string gerada e a mutação de `item.priority`.
   - tipos de relatório: `CSV`, `HTML`, `JSON`, vazio, `constructor`, `undefined`
   - perfis: `ADMIN`, `USER`, `GUEST`, `undefined`
   - valores-limite: `0`, `499`, `500`, `501`, `1000`, `1001`, negativo e texto
   - resultado: **0 diferenças**

---

## 🩹 Ajustes Feitos no Repositório Original

Dois ajustes foram necessários antes de refatorar (commit `1de9305`). Um terceiro, de configuração, veio no commit `16d5a2c`:

1. **`package.json`:** o script `test` passou a ser `NODE_OPTIONS=--experimental-vm-modules jest`. O projeto usa módulos ES e o Jest não carregava o `import` sem essa opção.
2. **`src/ReportGenerator.js`:** corrigido um espaço sobrando em `<tr ${style}>`, que gerava `<tr >` e fazia 1 dos 5 testes falhar. O teste não foi alterado.
3. **`.eslintrc.json`:** trocado pelo conteúdo do enunciado (complexidade cognitiva com limite 15; o do repositório estava em 5).

---

## 📦 Entrega

| Item | Arquivo |
|---|---|
| Código refatorado | [`src/ReportGenerator.refactored.js`](src/ReportGenerator.refactored.js) |
| Teste do código refatorado | [`tests/ReportGenerator.refactored.test.js`](tests/ReportGenerator.refactored.test.js) |
| Relatório escrito (PDF, 4 páginas) | [`entrega/Relatorio_Bad_Smells.pdf`](entrega/Relatorio_Bad_Smells.pdf) |
| Análise manual dos smells | [`notas/NOTAS_SMELLS.md`](notas/NOTAS_SMELLS.md) |
| Índice completo da entrega | [`LEIA-ME.md`](LEIA-ME.md) |

---

## 📚 Referências Bibliográficas

FOWLER, M. **Refactoring: Improving the Design of Existing Code**. 2. ed. Boston: Addison-Wesley, 2018.

SONARSOURCE. **Cognitive Complexity: A new way of measuring understandability**. 2017. Disponível em: https://www.sonarsource.com/docs/CognitiveComplexity.pdf.

ESLINT. **ESLint: Find and fix problems in your JavaScript code**. Disponível em: https://eslint.org/docs/latest/.

SONARSOURCE. **eslint-plugin-sonarjs**. Disponível em: https://github.com/SonarSource/SonarJS.

JEST. **Jest: Delightful JavaScript Testing**. Disponível em: https://jestjs.io/docs/getting-started.

---

<div align="center">
  <img width="70%" alt="pucminas" src="image/banner-institucional.svg"/>
</div>
<p align="center">Fonte do banner: <a href="https://github.com/joaopauloaramuni">João Paulo Carneiro Aramuni</a></p>

---
