---
title: "Full table scan x índices no InnoDB: quando cada um vence"
description: "Com contas de páginas acessadas, veja quando o InnoDB prefere ler a tabela inteira e quando o índice compensa, e o papel do I/O e da CPU."
date: 2026-12-08 17:41:00 -0300
categories: [Desenvolvimento]
tags: [mysql, innodb, banco-de-dados, indices, otimizacao]
---

Quando uma consulta filtra por uma coluna, o InnoDB tem dois caminhos: ler a tabela inteira ou usar um índice. Nenhum dos dois é sempre melhor. Este artigo compara os dois e mostra, com contas, quando cada um vence.

## O mínimo sobre o InnoDB

O InnoDB lê e grava páginas de 16 KB, não linhas. Uma página guarda cerca de 100 linhas, considerando linhas de aproximadamente 160 bytes. Cada página lida fica numa área da memória RAM chamada *buffer pool*; se a mesma página for necessária de novo, ela vem da memória, não do disco. Os detalhes estão em [O que é o InnoDB?](/posts/o-que-e-o-innodb/).

## O que é o full table scan

Quando fazemos uma consulta sem índice, o InnoDB acessa cada página e compara linha por linha, procurando o que nos interessa, até o final da última página. Chamamos esse processo de *full table scan*.

Por exemplo, suponha que você tenha uma tabela de *pedidos* com 1 milhão de registros e queira encontrar os pedidos de um cliente específico.

```sql
-- pedidos com 1M de registros
-- consulta demora demais para retornar
SELECT * FROM pedidos WHERE cliente_id = 123; -- retorna cerca de 10 registros
```

Com cerca de 100 linhas por página, 1 milhão de registros ocupam aproximadamente 10 mil páginas. O *full table scan* lê todas elas para devolver 10 registros.

## O que é um índice

Um índice é uma estrutura separada, ordenada por uma coluna, que permite ir direto às linhas procuradas. No InnoDB ele é uma árvore de páginas (uma B+Tree) com poucos níveis, em geral três mesmo para milhões de linhas, porque cada página aponta para centenas de outras. Como essa árvore funciona está em [B-tree e B+tree](/posts/b-tree-e-b-plus-tree/).

```sql
CREATE INDEX idx_pedidos_cliente_id ON pedidos (cliente_id);
```

Um índice secundário como esse não guarda a linha inteira: cada entrada guarda o valor da coluna e a chave primária (PK). Para devolver a linha, o InnoDB faz dois passos: desce a árvore do índice até o valor e, para cada entrada encontrada, desce a árvore da tabela pela PK. Esse segundo passo é o que torna o índice caro em alguns casos.

## Custo: I/O x CPU

Para comparar os dois caminhos, conta-se quantas páginas cada um acessa. Mas cada acesso custa diferente conforme o lugar onde a página está: no disco ou no *buffer pool*.

*I/O* é o custo de ir ao disco físico buscar uma página e trazê-la para o *buffer pool*. CPU é o custo de processar a página já em memória: percorrer suas linhas, comparar valores e avaliar os filtros da consulta.

Com o cache frio, quando as páginas ainda não estão no *buffer pool*, cada uma precisa ser trazida do disco antes de ser processada. A CPU trabalha de forma intermitente: compara as linhas de uma página e espera a próxima chegar. A consulta é limitada pelo disco (*I/O-bound*).

Com o cache quente, quando os dados já estão no *buffer pool*, essa espera desaparece. A CPU passa a trabalhar sem intervalos e vira o gargalo (*CPU-bound*). É aí que o custo passa de I/O para CPU, em consultas que fazem *full table scan* sobre tabelas inteiras em memória ou que aplicam a milhões de linhas filtros caros de avaliar, como funções sobre a coluna no WHERE.

Há ainda a forma do acesso. O *full table scan* lê as páginas em sequência, o que o disco faz bem. As idas à PK a partir de um índice secundário saltam para páginas espalhadas pela tabela (acesso aleatório), que custam mais quando vêm do disco.

O otimizador do MySQL leva tudo isso em conta: o modelo de custo dele tem valores separados para ler uma página do disco (*io_block_read_cost*), ler uma página já em memória (*memory_block_read_cost*) e avaliar uma linha (*row_evaluate_cost*).

## Quando o full table scan vence

O caso mais simples são tabelas com poucos registros: elas ocupam poucas páginas, e um *full table scan* custa praticamente o mesmo que usar o índice.

O outro caso é quando a consulta devolve uma parte grande da tabela. Imagine a tabela *clientes* com 1 milhão de registros e o campo *sexo*, que só admite os valores M e F, e suponha que 300 mil clientes sejam do sexo F. Com cerca de 100 linhas por página, um *full table scan* lê as 10 mil páginas da tabela.

```sql
SELECT * FROM clientes WHERE sexo = 'F'; -- casam 300 mil registros
```

Agora imagine um índice no campo *sexo*. Tanto a árvore do índice quanto a da tabela têm cerca de três níveis. Uma estimativa simplificada de quantas páginas o InnoDB acessa é:

páginas acessadas ≈ níveis do índice + linhas encontradas × níveis da árvore da PK

Para a tabela *clientes*: 3 + 300 mil × 3 ≈ 900 mil acessos a páginas, contra 10 mil do *full table scan*. Por isso o otimizador escolhe o *full table scan*.

Essa conta mede acessos a páginas, não leituras de disco. As páginas do topo da árvore da PK ficam quase sempre no *buffer pool*, então o custo real é menor do que os 900 mil sugerem. Ainda assim o índice perde, porque as idas à PK são acessos aleatórios e o *full table scan* é sequencial.

### Cardinalidade e seletividade

Dois termos aparecem sempre nessa discussão. Cardinalidade é a quantidade de valores distintos que uma coluna possui. Um campo *status* com quatro valores possíveis (aprovado, cancelado, em andamento, concluído) tem cardinalidade baixa. O campo *cliente_id* tem tantos valores quanto clientes: cardinalidade alta.

Seletividade, aqui, é a fração de linhas que uma consulta retorna em relação ao total da tabela. Se na tabela *pedidos*, com 500 registros, a consulta por `cliente_id = 45` retorna 10 registros, a fração retornada é 10/500, ou 2%. Atenção ao termo: em boa parte da literatura, "seletividade alta" significa o oposto, um filtro que retorna poucas linhas. Para evitar confusão, falo em fração de linhas retornadas.

O que decide o uso do índice é a fração de linhas que casam com o valor procurado. Quanto maior essa fração, mais idas à PK e mais o *full table scan* compensa. A cardinalidade baixa é um sinal disso, mas não uma regra: numa coluna *status* em que 99% dos pedidos estão concluídos, buscar os cancelados pode usar bem o índice, porque esse valor é raro.

## Quando o índice vence

Voltando aos pedidos do cliente 123: com o índice em *cliente_id*, a consulta desce cerca de três níveis do índice e faz uma ida à tabela para cada um dos 10 pedidos encontrados. Pela mesma estimativa, são 3 + 10 × 3 ≈ 33 acessos a páginas, contra 10 mil do *full table scan*.

O índice vence com folga porque a consulta devolve uma fração mínima da tabela: 10 linhas em 1 milhão. Ele também vence em intervalos pequenos (`BETWEEN`, maior que, menor que) e na ordenação pela coluna indexada, porque a árvore já guarda os valores em ordem.

## Como ver a escolha do otimizador

Quem decide entre os dois caminhos é o otimizador, e o `EXPLAIN` mostra a decisão dele:

```sql
EXPLAIN SELECT * FROM pedidos WHERE cliente_id = 123;
-- type = ALL: full table scan
-- type = ref, key = idx_pedidos_cliente_id: busca pelo índice
```
