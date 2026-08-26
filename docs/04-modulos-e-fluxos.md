# Módulos e fluxos de uso

## Dashboard comercial

Filtros: período, indústria, rota e responsável. Cartões: vendas, meta, atingimento, pedidos, ticket, compradores, novos, recuperados, mix, comissão prevista/recebida. Abaixo, prioridades operacionais: estoque crítico, atraso de visita, oportunidade de mix, inativos e prospects de alto potencial.

## Clientes e rotas

- Busca rápida por nome, cidade, rota, contato e documento.
- Ficha única mostra compras, itens, mix, visitas, estoque mais recente, oportunidades e recuperação.
- Rota possui cidades/setores, frequência de referência e sequência de paradas.
- Roteiro diário combina clientes devidos, inativos priorizados e prospects próximos; não obriga aumento de quilometragem.

## Visita de campo

Fluxo móvel: abrir cliente → conferir itens/estoque → informar preço/concorrência/foto → ver sugestão → registrar pedido ou motivo sem pedido → criar próxima ação e data de retorno.

Requisitos de experiência: botões grandes, salvamento explícito, operação em poucos campos e aviso de dados pendentes. Suporte offline só entra quando houver necessidade validada; na V1 será necessária conexão para persistir.

## Pedidos, estoque e mix

- Pedido pertence a cliente e indústria; itens pertencem ao catálogo daquela indústria.
- Tela de sugestão mostra cálculo por SKU e não faz pedido automaticamente.
- Estoque é uma observação em campo, com data e autor; não representa estoque fiscal do cliente.
- Mix mostra itens comprados, itens faltantes e oportunidade contextual; não deve pressionar produto sem giro.

## Prospecção e recuperação

Prospect: `NEW → CONTACTED → VISIT_SCHEDULED → VISITED → PROPOSAL → WON/LOST`. Motivo de perda é obrigatório ao encerrar.

Recuperação cria um caso para cliente inativo com motivo, prioridade, responsável, plano, contatos e resultado. A prioridade inicial pondera: inativo recente > ticket histórico > recorrência > potencial de mix. O sistema deve distinguir reativação por atendimento de problema de giro para orientar a abordagem.

## Financeiro

No início, o financeiro é gerencial da Aportt: comissão, impostos, pró-labore, combustível, veículo, CRM/internet, contador, alimentação e demais despesas. Ele não substitui contabilidade nem emissão fiscal. O painel deverá separar venda representada de receita de comissão.

## Matriz de permissões inicial

| Ação | Owner/Admin | Gerente | Representante | Operações | Viewer |
|---|---|---|---|---|---|
| Configurar tenant/usuários | Sim | Não | Não | Não | Não |
| Clientes, visitas e pedidos próprios | Sim | Sim | Sim | Sim | Leitura |
| Ver todos os resultados | Sim | Sim | Conforme equipe | Conforme delegação | Leitura |
| Financeiro | Sim | Sim | Não por padrão | Não por padrão | Não |
| Importar/exportar | Sim | Sim | Não | Conforme delegação | Não |

Permissões detalhadas serão regras de aplicação; RLS garante, no mínimo, a separação entre tenants.
