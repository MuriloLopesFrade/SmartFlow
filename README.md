# SmartFlow

> **A sua Gestão Financeira de uma forma mais Inteligente**

![Status](https://img.shields.io/badge/status-em%20desenvolvimento-yellow)
![.NET](https://img.shields.io/badge/.NET-10-512BD4)
![Oracle](https://img.shields.io/badge/Oracle-Database-F80000)

API de gestão financeira pessoal desenvolvida em **C# / ASP.NET Core**, com **segurança de nível profissional** (JWT + autenticação de dois fatores) e **Inteligência Artificial** para reduzir o trabalho de registrar gastos e transformar dados em decisões.

> Projeto de estudo e portfólio. Não é um serviço financeiro e não substitui orientação profissional.

---

## Sobre o projeto

Quem tenta controlar as finanças costuma desistir pelo mesmo motivo: **registrar cada gasto dá trabalho**. E, mesmo com tudo registrado, os números brutos não dizem o que fazer.

O SmartFlow ataca esses dois problemas:

1. **Menos atrito no cadastro.** O usuário escreve uma frase normal, como "Gastei 54 reais no almoço no restaurante do Zé hoje", e a IA transforma em um lançamento estruturado, pronto para confirmar.
2. **Dados que viram decisão.** Relatórios, alertas de orçamento e insights mostram para onde o dinheiro está indo e onde dá para melhorar.

O objetivo técnico é ir além de um CRUD tradicional: uma aplicação **segura, organizada e testável**, com IA integrada de forma responsável. O foco do projeto é o **back-end**.

## Funcionalidades

### Núcleo
- **Cadastro e login** com senha criptografada e autenticação via JWT.
- **Isolamento de dados:** cada usuário só enxerga, edita e exclui os próprios registros.
- **Cadastro manual de transações:** o usuário sempre pode criar, listar, editar e excluir lançamentos manualmente, com valor, data, descrição, local, tipo (Despesa, Receita ou Investimento) e categoria (Alimentação, Moradia, Lazer, Locomoção, Investimentos, Saúde, Outros). A IA é um atalho opcional, nunca obrigatório.
- **Filtros por período** (semana ou mês) e consolidado do que foi investido.
- **Relatórios para gráficos:** receitas vs. despesas com saldo, distribuição de despesas por categoria e acompanhamento de investimentos.

### Diferenciais
- **Autenticação de dois fatores (2FA)** com TOTP, compatível com apps autenticadores.
- **Entrada em linguagem natural** com IA, como alternativa opcional ao cadastro manual.
- **Orçamento por categoria** com **alertas preditivos** de estouro.
- **Insights financeiros** gerados a partir do histórico real do usuário.

### Exemplo da entrada em linguagem natural

Texto digitado pelo usuário:

```text
Gastei 54 reais no almoço no restaurante do Zé hoje
```

Prévia devolvida pela API, para o usuário confirmar antes de salvar:

```json
{
  "amount": 54.00,
  "description": "Almoço",
  "place": "Restaurante do Zé",
  "type": "Expense",
  "category": "Food",
  "date": "2026-12-11"
}
```

## Regras de negócio

- **Saldo** = receitas − despesas − investimentos. O investimento sai do caixa, mas não conta como gasto.
- **Taxa de poupança** = (receitas − despesas) ÷ receitas. O valor investido é exibido separadamente.
- **Projeção do mês** = gasto até hoje ÷ dias decorridos × dias do mês. Se a projeção ultrapassar o limite do orçamento da categoria, o sistema gera um alerta. Os limiares dos alertas são definidos nas regras do projeto.

## Arquitetura

```mermaid
flowchart LR
    Cliente["Front-end (a partir do contrato OpenAPI)"] -->|HTTPS + JWT| API["SmartFlow API (ASP.NET Core)"]
    API --> Servicos["Serviços de aplicação"]
    Servicos --> DB[("Oracle Database via EF Core")]
    Servicos --> IA["Serviço de IA (interface ITransactionParser)"]
    IA -->|HTTP| LLM["API de LLM (Claude ou Gemini)"]
```

Estrutura de pastas planejada:

```text
SmartFlow/
├── src/
│   └── SmartFlow.Api/
│       ├── Controllers/
│       ├── Services/
│       ├── Entities/
│       ├── Data/
│       ├── DTOs/
│       └── Program.cs
├── tests/
│   └── SmartFlow.Tests/
├── docs/
│   ├── openapi.json
│   └── guia-de-integracao.md
├── docker-compose.yml
└── README.md
```

## Modelo de dados

```mermaid
erDiagram
    USER ||--o{ TRANSACTION : registra
    USER ||--o{ BUDGET : define
    USER ||--o{ MONTHLY_INSIGHT : recebe

    USER {
        guid Id
        string Email
    }
    TRANSACTION {
        guid Id
        guid UserId
        decimal Amount
        date Date
        string Description
        string Place
        string Type
        string Category
        datetime CreatedAtUtc
        datetime UpdatedAtUtc
    }
    BUDGET {
        int Id
        guid UserId
        string Category
        int Year
        int Month
        decimal LimitAmount
    }
    MONTHLY_INSIGHT {
        int Id
        guid UserId
        int Year
        int Month
        string Content
        datetime GeneratedAtUtc
    }
```

Tipo da transação e categoria são **enums** gravados como texto. A chave do autenticador e os códigos de recuperação do 2FA ficam nas tabelas do ASP.NET Core Identity.

## Stack

| Camada | Tecnologia | Motivo |
|---|---|---|
| Linguagem e framework | C# + ASP.NET Core Web API (.NET 10) | Versão LTS, com suporte até novembro de 2028 |
| Acesso a dados | Entity Framework Core (Code First) + migrations | Modelagem no código e consultas com LINQ |
| Banco de dados | Oracle Database + `Oracle.EntityFrameworkCore` | Banco corporativo amplamente usado, com provider oficial para EF Core |
| Autenticação | ASP.NET Core Identity + JWT + TOTP | Solução padrão da plataforma, com 2FA nativo |
| IA | API de LLM (Claude ou Gemini) via `HttpClient`, atrás de uma interface própria | Trocar de provedor sem mexer no resto do código |
| Contrato da API | OpenAPI (Swagger) | Documenta a API e serve de base para o front-end |
| Testes | xUnit + Testcontainers (Oracle) | Testar com um banco real e descartável |
| Infra | Docker Compose, GitHub Actions | Subir tudo com um comando e rodar os testes a cada commit |

## Front-end

O foco deste projeto é o back-end. O front-end é construído com apoio de IA, a partir do contrato **OpenAPI** (`docs/openapi.json`) e de um **guia de integração** (`docs/guia-de-integracao.md`) que descreve o fluxo de login com 2FA, o formato dos erros e as regras de negócio. A chave do provedor de IA fica **somente no back-end**.

## Segurança

- Senhas armazenadas com hash (ASP.NET Core Identity), nunca em texto puro.
- Autenticação via JWT, com tempo de expiração definido.
- 2FA por TOTP, com códigos de recuperação e bloqueio após tentativas falhas.
- **Isolamento por usuário:** o `UserId` vem sempre do token e um filtro global do EF Core impede consultas sem o filtro de usuário. Testes automatizados verificam que um usuário não acessa dados de outro.
- CORS restrito, *rate limiting* nos endpoints sensíveis e HTTPS.
- Chaves de API e segredos fora do repositório (user-secrets e variáveis de ambiente).
- Dados financeiros não são gravados em logs.

## Inteligência Artificial

A IA é usada onde agrega valor e com salvaguardas:

- **A IA sugere, o usuário confirma.** O lançamento só é salvo depois da confirmação.
- **Resposta validada no servidor:** valor numérico, categoria dentro da lista permitida e data válida. Campos ambíguos voltam vazios para o usuário completar.
- **Texto do usuário é tratado como não confiável**, para reduzir riscos de prompt injection.
- **Alertas preditivos não usam LLM.** São cálculo em C#, mais barato, preciso e testável.
- **Insights usam apenas dados agregados** (totais por categoria, taxa de poupança). O cálculo é feito em C#, e a IA só descreve e sugere.
- **Privacidade e custo:** envio do mínimo necessário ao provedor, com cache dos insights por mês.
- **Resiliência:** timeout, retry e fallback. Se a IA falhar, o cadastro manual continua funcionando.
- **Qualidade medida:** conjunto de frases de teste para avaliar a taxa de acerto da extração.

## Decisões técnicas

- **`decimal` para dinheiro**, nunca `double`, para evitar erros de arredondamento. No Oracle, a coluna é `NUMBER(18,2)` (`HasPrecision(18, 2)`).
- **`DateOnly` para a data da transação**, porque ela é uma data do calendário do usuário. Como o provider do Oracle para EF Core não suporta `DateOnly` diretamente, o mapeamento converte para a coluna `DATE`. **UTC (`DateTime.UtcNow`) apenas nos campos de auditoria**, como `CreatedAtUtc`.
- **Filtros de período por intervalo** (`>= início` e `< fim`), e não por partes da data, para que a consulta seja traduzida corretamente e aproveite o índice.
- **Enums** para tipo e categoria na v1, gravados como texto no banco, para não quebrar dados antigos se a lista mudar.
- **IA atrás de uma interface (`ITransactionParser`)**, para trocar de provedor e mockar nos testes.
- **Arquitetura em camadas simples** (pastas dentro de um projeto), com interfaces e injeção de dependência. Pode evoluir para projetos separados se o sistema crescer.
- **LINQ em vez de SQL específico de Oracle**, para manter o projeto portável.

## Notas sobre o Oracle

- Recomenda-se uma versão do Oracle Database **acima da 21c**: o provider documenta limitações de algumas consultas LINQ em versões 21c ou anteriores.
- O EF Core cria os nomes de tabelas e colunas **entre aspas**, e o Oracle diferencia maiúsculas e minúsculas nesse caso. Em consultas manuais, use aspas e a capitalização exata (por exemplo, `SELECT * FROM "Transactions"`).
- `Guid` é armazenado como `RAW(16)` e aparece em hexadecimal nos clientes SQL.
- O DDL do Oracle não é transacional: uma migration que falha no meio pode deixar o banco parcialmente alterado. Por isso, as migrations são mantidas pequenas.

## Roadmap

- [x] Ideia, escopo e modelagem inicial
- [ ] **Fase 0:** ambiente, repositório e prova de conceito do Oracle com EF Core
- [ ] **Fase 1:** projeto base, banco com migrations e CRUD de transações
- [ ] **Fase 2:** registro, login com JWT e isolamento de dados por usuário
- [ ] **Fase 3:** endpoints de relatórios
- [ ] **Fase 4:** autenticação de dois fatores (TOTP)
- [ ] **Fase 5:** entrada em linguagem natural com IA
- [ ] **Fase 6:** orçamentos, alertas preditivos e insights
- [ ] **Fase 7:** endurecimento de segurança, contrato OpenAPI e guia de integração
- [ ] **Fase 8:** Docker, CI, deploy e README final

**Fora do escopo da v1:** integração com bancos, parcelamento, recorrência, múltiplas moedas e aplicativo mobile.

## Como executar

> Em construção. Esta seção será preenchida quando a primeira versão estiver rodando.

Pré-requisitos previstos: .NET 10 SDK, Docker (para o Oracle Database) e um cliente de banco, como SQL Developer ou DBeaver.

## O que este projeto me ensina

Este projeto é também o meu laboratório de aprendizado em back-end: modelagem de dados, APIs REST, autenticação e autorização, consultas com LINQ/EF Core sobre Oracle, testes automatizados e integração com IA generativa.

## Autor

**Murilo Frade**
[LinkedIn](www.linkedin.com/in/murilolopesfrade) · [GitHub]([https://github.com/seu-usuario](https://github.com/MuriloLopesFrade))
