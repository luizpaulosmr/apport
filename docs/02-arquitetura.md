# Arquitetura e decisões técnicas

## Visão geral

```text
Navegador (desktop/celular)
        │ HTTPS
Next.js / TypeScript ── autenticação e autorização ── Prisma ORM
        │                                               │
        ├── arquivos de gôndola (fase posterior)         └── PostgreSQL
        └── importador CSV do Mercos                          ├─ dados do domínio
                                                               ├─ RLS por tenant
                                                               └─ auditoria
```

## Stack proposta

| Camada | Escolha | Motivo |
|---|---|---|
| Frontend e backend | Next.js + TypeScript | Uma aplicação responsiva com rotas protegidas e API no mesmo projeto. |
| Dados | PostgreSQL | Integridade relacional, transações, índices e RLS nativo. |
| ORM | Prisma ORM | Schema tipado, migrações versionadas e produtividade em CRUD. |
| Autenticação | Biblioteca de autenticação compatível com Next.js, com sessões em banco | Login seguro, expiração, revogação e controle de sessão. A escolha final será fixada no início da implementação. |
| Senhas | Argon2id | Hash moderno e resistente; nunca armazenar senha original. |
| Arquivos | Storage S3 compatível, futuro | Fotos não devem ficar no banco; o banco guarda metadados e chave do arquivo. |

Prisma possui conector oficial para PostgreSQL. O PostgreSQL oferece Row-Level Security para restringir quais linhas uma conexão pode visualizar ou alterar; esta será uma defesa adicional ao filtro na aplicação. [Prisma PostgreSQL](https://docs.prisma.io/docs/orm/v6/overview/databases/postgresql), [PostgreSQL RLS](https://www.postgresql.org/docs/current/ddl-rowsecurity.html).

## Tenancy: escolha inicial

Será usado **um banco PostgreSQL, um schema de aplicação e isolamento lógico forte por tenant**. Cada tabela de domínio contém `tenant_id`; o banco aplica RLS e a aplicação aplica autorização. É a melhor relação entre segurança, operação e capacidade de escalar para o SaaS inicial.

Não será adotado “um banco por empresa” agora: aumenta backup, migração, observabilidade e custo sem necessidade comprovada. Se um cliente enterprise exigir isolamento físico, a arquitetura permite uma implantação dedicada posterior.

## Princípios não negociáveis

- O tenant da requisição vem da sessão e da associação usuário–empresa; nunca do corpo da requisição ou query string.
- Cada transação de domínio configura o contexto de tenant no PostgreSQL antes da consulta.
- A conta usada pela aplicação não terá `BYPASSRLS`, não será superusuária e não será proprietária das tabelas de produção.
- Prisma é a camada de acesso usual; SQL parametrizado e encapsulado será usado somente para configurar o contexto transacional/RLS e relatórios que o exijam.
- Toda migração, política RLS e índice entra no repositório e passa por revisão.

## Ambientes

| Ambiente | Finalidade | Dados |
|---|---|---|
| Local | Desenvolvimento na máquina | Dados sintéticos ou mascarados |
| Homologação | Validar migrações e importação | Cópia mascarada, quando existir |
| Produção | Uso real | Dados reais, backups e acesso restrito |

## Dados reais e importação

O primeiro carregamento será uma importação CSV do Mercos. A aplicação deve:

1. aceitar arquivo sem gravar nada;
2. mapear colunas e apontar erros de formato/duplicidade;
3. mostrar quantos registros serão criados, atualizados ou ignorados;
4. exigir confirmação do administrador;
5. registrar o lote, usuário, horário e resultados;
6. permitir reverter o lote quando não houver alterações posteriores dependentes.

Não haverá conexão automática ao Mercos nem alterações externas sem autorização expressa.
