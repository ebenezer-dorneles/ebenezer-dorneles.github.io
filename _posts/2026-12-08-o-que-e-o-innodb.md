---
title: "O que é o InnoDB: como o MySQL guarda, lê e organiza seus dados"
description: "Páginas de 16 KB, buffer pool, tabela organizada pela chave primária e índices secundários: o que o InnoDB faz por baixo do MySQL."
date: 2026-12-08 17:40:00 -0300
categories: [Desenvolvimento]
tags: [mysql, innodb, banco-de-dados, indices]
---

Quando você cria uma tabela no MySQL, quem decide como os dados vão parar no disco, como são lidos de volta e como sobrevivem a uma queda do servidor não é o MySQL em si, mas o motor de armazenamento (*storage engine*). O padrão é o InnoDB, e este artigo explica o que ele é, como funciona e quais estruturas ele mantém.

## Conceito

O MySQL funciona em duas camadas. A de cima recebe o SQL, analisa a consulta e escolhe um plano de execução. A de baixo, o motor de armazenamento, guarda e recupera os dados. O InnoDB é um desses motores: cuida da leitura, da escrita, das transações e da recuperação depois de uma falha.

Para ver qual motor uma tabela usa:

```sql
-- troque 'loja' e 'pedidos' pelo seu banco e pela sua tabela
SELECT TABLE_NAME, ENGINE
FROM information_schema.TABLES
WHERE TABLE_SCHEMA = 'loja' AND TABLE_NAME = 'pedidos';
```

## Como funciona: páginas

O InnoDB não grava linha por linha: ele usa páginas. Páginas são as menores unidades de armazenamento, com capacidade de 16 KB.

Cada página pode armazenar cerca de 100 linhas, considerando linhas de aproximadamente 160 bytes (linhas maiores cabem em menor número). Em uma consulta, o InnoDB não lê apenas as linhas de que precisa: ele lê a página inteira.

## Como funciona: buffer pool

Cada ida ao disco físico traz uma página inteira, que fica armazenada na memória RAM, numa área chamada *buffer pool*. Se outra consulta precisar da mesma página, ela é lida da memória, sem nova ida ao disco.

Isso pode parecer desperdício: ler 100 linhas para usar uma. Mas, ao acessar uma linha, há alta probabilidade de que linhas vizinhas também sejam acessadas em breve. Como a página inteira já está em memória, essas linhas não precisam fazer o mesmo percurso até o disco novamente.

O *buffer pool* tem um tamanho fixo, definido pela configuração `innodb_buffer_pool_size`. Quando ele enche, as páginas usadas há mais tempo saem para dar lugar às novas.

## Como funciona: escrita

Na escrita vale o mesmo raciocínio. Imagine que o banco leu uma página e 50 das suas linhas foram alteradas. Em vez de realizar 50 operações de escrita no disco, o InnoDB altera a página no *buffer pool* e, mais tarde, grava a página modificada de uma única vez (o chamado *flush*). A garantia de que nenhuma alteração se perde nesse meio-tempo vem de um log de alterações, o *redo log*, assunto para outro artigo.

Cada página tem ainda um cabeçalho com metadados de controle e um *checksum*, que o InnoDB usa para detectar se a página foi corrompida ao ser gravada ou lida do disco.

## As estruturas que o InnoDB mantém

Tudo no InnoDB é guardado em páginas, e as páginas se organizam em estruturas. As duas principais são a tabela e os índices, e as duas são árvores de páginas do tipo B+Tree, que tem um [artigo próprio](/posts/b-tree-e-b-plus-tree/). Para este artigo basta saber que a árvore é ordenada por uma chave e que, como cada página aponta para centenas de outras, ela tem poucos níveis.

### A tabela é o índice da chave primária

Esta foi a parte que mais me custou entender. O que chamamos de tabela, no InnoDB, nada mais é do que uma B+Tree organizada pela chave primária (PK). As folhas dessa árvore guardam as linhas completas, ordenadas pela PK. Essa estrutura se chama índice clusterizado (*clustered index*).

A PK é um campo único e não nulo. Se a tabela não tiver PK definida, o InnoDB usa o primeiro índice único cujas colunas sejam todas `NOT NULL` e, na falta dele, cria um identificador interno oculto. A PK pode ser alterada, mas isso é caro: a linha muda de lugar na árvore e todos os índices secundários precisam ser atualizados.

Por isso, toda consulta pela PK já é uma busca indexada. Suponha uma consulta na tabela *clientes* pelo id:

```sql
-- id é a PK da tabela clientes
SELECT * FROM clientes WHERE id = 2;
```

A consulta desce direto pela árvore da tabela até a folha onde está a linha, sem passar por nenhuma outra estrutura.

### Índices secundários

Qualquer outro índice que criamos é um índice secundário. Suponha uma tabela *pedidos* e um índice na coluna *cliente_id*:

```sql
-- O nome é livre, mas em geral gosto de usar idx_tabela_coluna
CREATE INDEX idx_pedidos_cliente_id ON pedidos (cliente_id);
```

O índice secundário também é uma B+Tree de páginas de 16 KB, ordenada pelo valor de *cliente_id*. A diferença está nas folhas: em vez da linha completa, cada entrada guarda apenas o par (*cliente_id*, PK).

Uma consulta por *cliente_id* funciona em dois passos:

1. Desce a árvore do índice secundário até as entradas com o *cliente_id* procurado.
2. Para cada entrada, usa a PK para descer a árvore da tabela (*clustered index*) e buscar a linha completa.

Você pode achar que isso é ruim, e eu também achei: é uma busca a mais para cada linha. A vantagem é que o índice secundário não guarda a posição física da linha, só a PK. Quando a linha muda de página dentro da tabela, o índice secundário não precisa ser atualizado.

Esse segundo passo tem um custo, e é ele que às vezes faz o banco preferir ler a tabela inteira. A comparação está em [Full table scan x índices](/posts/full-table-scan-x-indices-innodb/).

## Quem utiliza

O InnoDB é o motor padrão do MySQL desde a versão 5.5, de 2010. Também é o padrão do MariaDB, e o Percona Server usa uma versão dele com ajustes próprios. Na prática, se você usa MySQL ou um desses derivados e nunca escolheu outro motor, suas tabelas estão no InnoDB.

O motor que era padrão antes, o MyISAM, não tem transações e trava a tabela inteira para cada escrita. Por isso caiu em desuso.
