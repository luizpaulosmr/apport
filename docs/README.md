# Aportt Platform — documentação de produto e construção

Esta pasta é a referência de construção da plataforma Aportt. Ela substitui o protótipo estático como fonte de verdade para a aplicação real.

## Leitura recomendada

1. [Contexto e requisitos de negócio](./01-contexto-e-requisitos.md)
2. [Arquitetura e decisões técnicas](./02-arquitetura.md)
3. [Modelo de dados e regras de domínio](./03-modelo-de-dados.md)
4. [Módulos e experiência do usuário](./04-modulos-e-fluxos.md)
5. [Segurança, autenticação e isolamento de tenants](./05-seguranca-multitenancy.md)
6. [Plano de implantação e backlog](./06-implantacao-e-backlog.md)

## Estado

- Produto: especificado para a primeira implementação persistente.
- Dados: os números de negócio estão marcados como **dados reais informados**; o protótipo ainda contém dados demonstrativos.
- Banco: PostgreSQL local será conectado somente após a instalação e o fornecimento de parâmetros de acesso pelo responsável.
- Integrações: Mercos ainda não será conectado nem alterado. A primeira importação será por exportação CSV validada.

## Decisões consolidadas

- Aplicação web responsiva, priorizando uso em campo pelo celular e gestão no desktop.
- Next.js + TypeScript como aplicação; PostgreSQL como banco relacional; Prisma ORM para acesso e migrações.
- Multi-tenant com `tenant_id` em todos os registros de domínio e Row-Level Security (RLS) no PostgreSQL como segunda barreira de isolamento.
- Login com usuários, papéis, sessões revogáveis e trilha de auditoria; senhas nunca são armazenadas em texto puro.

## Convenções

- Valores monetários: `numeric(14,2)` no banco e BRL no produto inicial.
- Datas e horas: UTC no banco; apresentação no fuso da empresa.
- Identificadores: UUID.
- Exclusão: lógica para dados comerciais; somente administradores podem arquivar ou restaurar.
