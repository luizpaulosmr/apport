# Plano de implantação e backlog

## Pré-requisitos para conectar ao PostgreSQL

Após instalar o PostgreSQL, serão necessários apenas estes dados (não envie senhas em chat público): host, porta, nome do banco desejado, usuário administrador temporário ou usuário com permissão de criar banco/role, e a forma segura escolhida para informar a credencial. Local padrão: `localhost:5432`.

Na primeira conexão serão criados, separadamente:

- banco da aplicação;
- role de migração (cria/altera estrutura);
- role de runtime (permissões mínimas, sem superuser e sem `BYPASSRLS`);
- schema, extensões necessárias, migrações Prisma e políticas RLS;
- primeiro tenant Aportt e usuário Owner.

Nada será criado no PostgreSQL antes da confirmação explícita de que a instalação está pronta e das credenciais de acesso autorizadas.

## Fases de entrega

### Fase 0 — Fundação

- Criar projeto Next.js/TypeScript, padrão de variáveis, lint, testes e CI local.
- Configurar PostgreSQL, Prisma, migrações, RLS, autenticação e auditoria.
- Criar tenant Aportt e Owner inicial.

**Aceite:** login seguro, rotas protegidas, dois tenants de teste isolados e migração reproduzível.

### Fase 1 — Operação comercial

- Indústrias, catálogo, clientes, contatos, rotas e visitas.
- Pedidos/itens e dashboard inicial.
- Importador CSV com prévia e log de lote.

**Aceite:** registrar uma visita e pedido real; dashboard reflete o pedido; importação não cria duplicidade sem decisão explícita.

### Fase 2 — Inteligência comercial

- Estoque em visita, sugestão explicável, mix, recuperação e funil de prospects.
- Prioridades de rota e métricas de crescimento.

**Aceite:** o representante vê por que a sugestão foi feita e pode alterá-la; inativos e prospects entram no roteiro de forma priorizada.

### Fase 3 — Financeiro e escala

- Regras de comissão por indústria, recebimentos, despesas e DRE gerencial.
- Convites de usuários, papéis detalhados e recursos para novas indústrias.

**Aceite:** conciliação de comissão e relatório por indústria sem cruzamento de dados entre empresas.

## Backlog inicial priorizado

| Prioridade | Item |
|---|---|
| P0 | Banco, RLS, autenticação, tenant e auditoria |
| P0 | Clientes, produtos, rotas, visitas, pedidos e importação CSV |
| P0 | Dashboard: vendas, pedidos, ticket, clientes compradores e meta |
| P1 | Mix, estoque, sugestão de pedido, recuperação e prospecção |
| P1 | Comissão, recebimento e despesas |
| P2 | Fotos, offline, roteirização, integrações e alertas |
| P2 | App nativo, IA preditiva e integrações diretas com Mercos |

## Decisões ainda abertas

1. Critérios exatos de ativo/inativo recente/inativo antigo por tipo de cliente.
2. Lista oficial de rotas, cidades e sequência de atendimento.
3. Catálogo, SKU, embalagens e preços vigentes da Pimenta Mendez.
4. Formato e campos exportáveis do Mercos.
5. Política de convite e responsáveis além do Owner.
6. Hospedagem de produção e política de backup/retenção.

Essas decisões não bloqueiam a fundação técnica. Elas serão refinadas durante importação e validação com a operação.
