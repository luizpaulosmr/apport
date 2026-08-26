# Modelo de dados e regras de domínio

## Entidades principais

| Área | Entidades |
|---|---|
| Identidade | tenants, users, memberships, sessions, audit_logs |
| Catálogo | industries, product_categories, products, commission_rules |
| Comercial | customers, customer_contacts, routes, route_stops, visits, visit_stock_items, opportunities |
| Pedido | orders, order_items, order_status_history |
| Relacionamento | prospects, prospect_activities, recovery_cases |
| Financeiro | commission_receivables, financial_entries, financial_categories |
| Integração | import_batches, import_rows, external_references |

Todas as entidades comerciais e financeiras carregam `tenant_id`, `created_at`, `updated_at` e, quando aplicável, `archived_at`.

## Relações essenciais

```text
Tenant 1─N Membership N─1 User
Tenant 1─N Industry 1─N Product
Tenant 1─N Customer 1─N Contact
Tenant 1─N Route 1─N RouteStop N─1 Customer
Customer 1─N Visit 1─N VisitStockItem N─1 Product
Customer 1─N Order 1─N OrderItem N─1 Product
Customer 1─N Opportunity / RecoveryCase
Industry 1─N CommissionRule / CommissionReceivable
```

## Campos mínimos por entidade

### Tenant e acesso

- `tenants`: id, name, legal_name, document, timezone, status.
- `users`: id, name, email normalizado, password_hash, email_verified_at, last_login_at, status.
- `memberships`: id, tenant_id, user_id, role (`OWNER`, `ADMIN`, `MANAGER`, `REPRESENTATIVE`, `OPERATIONS`, `VIEWER`), status.

### Cliente e prospect

- `customers`: id, tenant_id, legal_name, trade_name, document, city, state, segment, status, route_id opcional, last_order_at, next_visit_at, mix_target_skus, loss_reason.
- Estados: `ACTIVE`, `INACTIVE_RECENT`, `INACTIVE_OLD`, `SUSPENDED`, `ARCHIVED`.
- `prospects`: dados de empresa e contato, origem, potencial estimado, pipeline_stage e próxima ação. Um prospect convertido gera cliente e preserva seu histórico.

### Catálogo e indústria

- `industries`: nome, categoria, status e regras comerciais.
- `products`: industry_id, SKU único dentro da indústria, nome, categoria, embalagem, unidade, ativo e custo/preço de referência quando fornecido.
- Para a Aportt, cadastrar inicialmente os três Cremosos como produtos prioritários, mas o catálogo completo entrará por importação validada.

### Visita e estoque

- `visits`: customer_id, route_id, responsável, data/hora, resultado, preço observado, concorrência, foto, notas, próxima ação e próxima visita.
- `visit_stock_items`: visit_id, product_id, quantidade observada, giro informado/estimado, ruptura, preço observado.
- Visita pode não gerar pedido. Todo registro mantém autor e horário.

### Pedido

- `orders`: customer_id, industry_id, visit_id opcional, data, status, valor bruto, desconto, valor líquido, origem e observação.
- `order_items`: order_id, product_id, quantidade, preço unitário, total.
- Status: `DRAFT`, `SUBMITTED`, `CONFIRMED`, `INVOICED`, `LIQUIDATED`, `CANCELLED`.
- Valores financeiros são calculados de itens e protegidos por transação; não confiar em total enviado pelo navegador.

## Regras comerciais

### Classificação de inatividade

A regra deve ser configurável por tenant. Padrão inicial: cliente ativo quando comprou dentro de sua frequência esperada; inativo recente e antigo conforme faixas que o administrador define. Não fixar 30/90 dias sem validar o ciclo real da Aportt.

### Mix

`mix_atual` = número de SKUs distintos em pedidos do cliente em janela configurável. `mix_potencial` é definido por cliente/segmento. `oportunidade_mix` = máximo(0, potencial − atual). A referência Aportt é 10 SKUs, mas não uma regra universal.

### Sugestão de pedido V1

Para cada produto:

```text
demanda_do_ciclo = giro_diario_estimado × dias_ate_proxima_visita
quantidade_sugerida = max(0, ceil(demanda_do_ciclo + estoque_seguranca − estoque_observado))
```

`giro_diario_estimado` vem, por ordem: estoque/giro registrado na visita; média de vendas confirmadas; ou estimativa manual. A interface sempre deve apresentar os insumos, a fonte e permitir ajuste. Para produtos de baixo giro, o administrador pode limitar quantidade por item ou aplicar fator conservador.

### Comissão

Comissão prevista = valor liquidado elegível × percentual vigente da regra da indústria. A taxa padrão da Mendez é 6%, mas a regra precisa ter vigência para comportar contratos futuros. Comissão recebida deve ser lançada separadamente e conciliada com a prevista.
