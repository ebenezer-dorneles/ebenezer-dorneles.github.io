---
title: "B-tree e B+tree: a estrutura por trás dos índices do InnoDB"
description: "O que são B-tree e B+tree, por que a B+Tree guarda dados só nas folhas, uma implementação em Python e como ver a árvore no MySQL."
date: 2026-12-08 17:42:00 -0300
categories: [Desenvolvimento]
tags: [mysql, innodb, banco-de-dados, indices, estrutura-de-dados, python]
---

Achar um valor entre milhões de registros sem ler todos é o problema que as árvores B resolvem. O InnoDB guarda tanto as tabelas quanto os índices em B+Trees. Este artigo explica a B-tree, a B+Tree, a diferença entre elas e como ver essa estrutura num MySQL real.

## Conceito: a B-tree

A B-tree é uma árvore balanceada em que cada nó guarda várias chaves em ordem, e não só uma, como numa árvore binária. Entre duas chaves fica um ponteiro para o filho que contém os valores entre elas. Todas as folhas ficam na mesma profundidade, então qualquer busca percorre o mesmo número de níveis.

Como cada nó tem muitas chaves, cada nó também tem muitos filhos (o *fanout*). Uma árvore binária com 1 milhão de valores tem cerca de 20 níveis; uma B-tree com 500 filhos por nó guarda o mesmo volume em 3. Para um banco de dados, cada nível é uma página a mais para ler, então poucos níveis significam poucas leituras.

Na B-tree, os dados ficam junto das chaves em todos os nós, inclusive nos internos. Uma busca pode terminar no meio da árvore, se encontrar a chave num nó interno.

## B+Tree: dados só nas folhas

A B+Tree muda duas coisas. Os nós internos guardam apenas chaves, que servem para orientar a descida, e todos os dados ficam nas folhas. Além disso, cada folha aponta para a folha seguinte, formando uma lista encadeada em ordem.

As duas mudanças têm efeito prático. Como os nós internos não carregam dados, cabem mais chaves por página, o *fanout* cresce e a árvore fica ainda mais baixa. E como as folhas estão encadeadas, uma busca por intervalo desce a árvore uma única vez e depois só anda para o lado. Numa B-tree, o mesmo intervalo obriga a subir e descer entre os níveis para visitar os valores em ordem.

Uma B+Tree pequena, com uma raiz e três folhas:

```text
                  [ 10 | 20 ]
                /      |      \
  [1 4 7]  ->  [10 13 16]  ->  [20 25 30]
```

Para achar a chave 13, a busca compara com a raiz: 13 é maior ou igual a 10 e menor que 20, então desce para a folha do meio. Para o intervalo de 5 a 21, desce até a primeira folha e segue as setas até passar de 21.

## Exemplo em código

O código abaixo, em Python, implementa só a leitura de uma B+Tree: a busca e a busca por intervalo. Inserção e divisão de nós ficaram de fora, porque acrescentam pouco ao entendimento e alongam muito o código.

```python
# Uma B+Tree mínima, só de leitura: busca e busca por intervalo.
from bisect import bisect_right

class Folha:
    def __init__(self, chaves, valores):
        self.chaves = chaves      # chaves em ordem
        self.valores = valores    # dados (no InnoDB: a linha ou a PK)
        self.proxima = None       # ponteiro para a folha seguinte

class NoInterno:
    def __init__(self, chaves, filhos):
        self.chaves = chaves      # só orientam a descida
        self.filhos = filhos      # sempre um filho a mais que chaves

def descer(no, chave):
    """Desce da raiz até a folha onde a chave deveria estar."""
    while isinstance(no, NoInterno):
        i = bisect_right(no.chaves, chave)
        no = no.filhos[i]
    return no

def buscar(raiz, chave):
    folha = descer(raiz, chave)
    for k, v in zip(folha.chaves, folha.valores):
        if k == chave:
            return v
    return None

def intervalo(raiz, inicio, fim):
    """Desce uma vez e depois anda pelas folhas encadeadas."""
    folha = descer(raiz, inicio)
    while folha:
        for k, v in zip(folha.chaves, folha.valores):
            if k > fim:
                return
            if k >= inicio:
                yield k, v
        folha = folha.proxima
```

Montando a árvore do desenho e fazendo as duas buscas:

```python
# Montando a árvore do desenho: três folhas e uma raiz
f1 = Folha([1, 4, 7], ["ana", "bia", "caio"])
f2 = Folha([10, 13, 16], ["davi", "eva", "fabio"])
f3 = Folha([20, 25, 30], ["gil", "hugo", "ines"])
f1.proxima, f2.proxima = f2, f3
raiz = NoInterno([10, 20], [f1, f2, f3])

print(buscar(raiz, 13))              # eva
print(list(intervalo(raiz, 5, 21)))  # de 7 (caio) até 20 (gil)
```

A função `descer` é a mesma para as duas buscas e visita um nó por nível. A diferença está em `intervalo`: depois de descer, ela não volta para cima, só segue `folha.proxima` até passar do fim do intervalo. É esse encadeamento que a B-tree não tem.

## No InnoDB

No InnoDB, cada nó da árvore é uma página de 16 KB. A tabela é uma B+Tree ordenada pela chave primária, com as linhas completas nas folhas (o índice clusterizado). Cada índice secundário é outra B+Tree, ordenada pela coluna indexada, com o par (valor, PK) nas folhas. As páginas de um mesmo nível são encadeadas nos dois sentidos, o que permite percorrer o índice também em ordem decrescente.

Um detalhe de nome: a documentação do MySQL chama essas estruturas de "B-tree". A implementação do InnoDB é uma B+Tree, e os dois nomes aparecem misturados em artigos e livros. Mais sobre tabela e índices em [O que é o InnoDB?](/posts/o-que-e-o-innodb/).

## Vendo na prática

O `EXPLAIN` mostra quando uma consulta aproveita as folhas encadeadas:

```sql
EXPLAIN SELECT * FROM pedidos
WHERE cliente_id BETWEEN 100 AND 200;
-- em geral: type = range, key = idx_pedidos_cliente_id
```

`type = range` indica que o InnoDB desceu a árvore até `cliente_id = 100` e percorreu as folhas até passar de 200. Se o intervalo cobrir boa parte da tabela, o otimizador pode trocar o índice por um full table scan; a comparação de custos está em [Full table scan x índices](/posts/full-table-scan-x-indices-innodb/).

Também dá para ver o tamanho da árvore. O InnoDB guarda estatísticas de cada índice na tabela `mysql.innodb_index_stats`:

```sql
SELECT index_name, stat_name, stat_value
FROM mysql.innodb_index_stats
WHERE database_name = 'loja'
  AND table_name = 'pedidos'
  AND stat_name IN ('size', 'n_leaf_pages');
```

`size` é o total de páginas do índice e `n_leaf_pages`, o número de folhas; a diferença são as páginas internas. Se um índice tem 10 mil folhas e cada página interna aponta para cerca de 500 filhos, bastam 20 páginas internas no nível acima e uma raiz: três níveis. Essas estatísticas são estimativas, atualizadas de tempos em tempos, e não a cada escrita.

## Utilidade

A B+Tree ajuda sempre que a consulta consegue aproveitar a ordem da árvore:

- Igualdade: `WHERE cliente_id = 123`.
- Intervalo: `BETWEEN`, maior que, menor que.
- Ordenação: `ORDER BY` na coluna indexada dispensa ordenar o resultado.
- Prefixo: `LIKE 'abc%'`, porque os valores que começam com abc estão juntos na árvore.

E não ajuda quando a consulta impede a descida pela ordem:

- `LIKE '%abc'`: o começo do valor é desconhecido, então não há por onde descer.
- Função sobre a coluna, como `WHERE YEAR(criado_em) = 2026`: a árvore está ordenada por criado_em, não pelo ano.
- Índice composto usado fora de ordem: um índice em (cliente_id, criado_em) não ajuda uma busca só por criado_em.
