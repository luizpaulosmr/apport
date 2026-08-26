# Contexto e requisitos de negócio

## 1. Perfil real da Aportt

Os dados abaixo foram informados pelo proprietário na conversa de diagnóstico em agosto de 2026. Eles são requisitos de negócio, não dados inventados pelo mockup.

| Indicador | Valor informado |
|---|---:|
| Clientes cadastrados | 182 |
| Ativos | 87 |
| Inativos recentes | 35 |
| Inativos antigos | 60 |
| Prospects | 35, fora da carteira atual |
| Vendas representadas médias | R$ 120 mil/mês |
| Comissão atual | 6% |
| Receita média de comissão | R$ 7.200/mês |
| Meta da Pimenta Mendez | R$ 150 mil a R$ 170 mil/mês |
| Pedidos de referência | cerca de 100/mês |
| Ticket de referência | R$ 1.500 |
| Visitas em campo | 20–25/dia, segunda a sexta |
| Retorno por rota | 20–30 dias |
| Mix considerado bom | cerca de 10 SKUs |
| Concentração de vendas | ~80% nos Cremosos 490 ml, 215 ml e 80 ml |

### Contexto operacional

- Representação atual: **Pimenta Mendez**; ela concentra 100% da receita atual da Aportt.
- O representante atua em rotas por setor e cidade.
- A visita inclui estoque, pedido, precificação, concorrência, foto da gôndola, sugestão de mix e registro no Mercos.
- A decisão de pedido combina estoque, histórico e percepção de giro.
- Motivos recorrentes de inatividade: qualidade/frequência do atendimento e baixo giro de uma linha mais nichada.
- Comissão é recebida no dia 15 do mês subsequente, condicionada à liquidação dos pedidos.

## 2. Objetivo de produto

Transformar o conhecimento comercial hoje concentrado no proprietário em um processo seguro, mensurável e delegável. O sistema deve apoiar a Aportt a crescer sem ampliar proporcionalmente as horas em campo.

Metas de negócio a suportar:

- Evoluir vendas representadas para R$ 200 mil+/mês, com referência desejável de R$ 220–250 mil.
- Criar condições de pró-labore de R$ 10–12 mil e inclusão de uma pessoa operacional/administrativa.
- Permitir operar Pimenta Mendez e futuras indústrias não concorrentes.
- Manter cada empresa usuária isolada para viabilizar a comercialização futura da plataforma.

## 3. Escopo da primeira versão persistente

### Incluído

- Autenticação, empresa/tenant, usuários e papéis.
- Cadastro de indústrias, produtos, clientes, contatos e rotas.
- Visitas de campo: estoque observado, preço, concorrência, foto, observações, oportunidades e próxima ação.
- Pedidos e itens; histórico para métricas de ticket, clientes compradores, mix e vendas.
- Estoque registrado na visita e sugestão explicável de pedido.
- Funil de prospects e recuperação de inativos.
- Dashboard comercial e financeiro básico por indústria, rota, cliente e período.
- Importação assistida de CSV do Mercos, com pré-visualização, validação e relatório de erros.
- Auditoria de alterações relevantes.

### Não incluído inicialmente

- Integração automática, escrita ou leitura direta no Mercos.
- Pagamento online, emissão fiscal, WhatsApp, geolocalização e roteirização automática.
- Algoritmo de IA para previsão; a V1 usa fórmula auditável e ajustável.
- Aplicativo nativo: a aplicação web responsiva será a base para uso em celular.

## 4. Requisitos funcionais essenciais

| Código | Requisito |
|---|---|
| RF-01 | Exibir dashboard por período, indústria e rota sem misturar empresas. |
| RF-02 | Registrar clientes, contatos, classificação e potencial de mix. |
| RF-03 | Planejar rota e listar visitas atrasadas, devidas e oportunidades próximas. |
| RF-04 | Registrar visita mesmo em tela pequena, inclusive sem pedido. |
| RF-05 | Registrar pedido, itens, valor, situação e origem da visita. |
| RF-06 | Sugerir pedido por item com justificativa baseada em estoque, giro e data de retorno. |
| RF-07 | Medir mix atual, mix potencial e SKUs faltantes por cliente. |
| RF-08 | Priorizar inativos por recência, valor histórico e motivo de perda. |
| RF-09 | Operar o funil prospect → contato → visita → proposta → primeiro pedido → ativo. |
| RF-10 | Registrar comissão prevista, recebida, despesas e resultado operacional. |
| RF-11 | Importar dados via CSV sem sobrescrever registros sem aprovação explícita. |

## 5. Indicadores da V1

Vendas, meta, atingimento, pedidos, ticket médio, clientes compradores, novos clientes, clientes recuperados, clientes perdidos, mix médio, oportunidades de mix, vendas por produto, rota e cliente, comissão gerada, comissão recebida e resultado operacional.
