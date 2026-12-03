# Notas: Dataset Olist (E-commerce Brasil)

## Visão geral
- Fonte: Kaggle, "Brazilian E-Commerce Public Dataset by Olist"
- Quantidade de tabelas: 9
- Período: pedidos de 2016 a 2018

## Tabelas exploradas (Dia 1)

| Tabela | Linhas | Colunas | Observações |
|---|---|---|---|
| orders | 99.441 | 8 | Tabela central: um registro por pedido |
| customers | 99.441 | 5 | Sem nulos |

## Chaves de ligação

- `orders.customer_id` liga com `customers.customer_id`
- `customers.customer_unique_id` identifica a pessoa (um mesmo cliente pode ter mais de um `customer_id`)

## Observações do `.info()`

**orders**
- Todas as colunas de data estão como texto (`str`) e precisam virar `datetime`.
- Valores nulos:
  - `order_approved_at`: 160
  - `order_delivered_carrier_date`: 1.783
  - `order_delivered_customer_date`: 2.965
- Hipótese: os nulos de entrega são de pedidos que não foram entregues (cancelados, indisponíveis etc.). A verificar cruzando com `order_status`.

**customers**
- Nenhum valor nulo.
- `customer_zip_code_prefix` foi lido como número inteiro. CEPs que começam com 0 perdem o zero (ex.: 1151 deveria ser 01151). Ao usar essa coluna, ler como texto.
- Nomes de cidade em minúsculas e sem acento.

## Dúvidas para investigar
- Quantos `customer_unique_id` distintos existem? (`customers["customer_unique_id"].nunique()`)
- Quais são os valores de `order_status` e quantos pedidos tem cada um?
- Os nulos de `order_delivered_customer_date` coincidem com status diferente de "delivered"?