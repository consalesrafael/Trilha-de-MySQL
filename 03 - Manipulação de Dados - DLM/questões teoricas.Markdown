1. Explique a diferença entre INSERT INTO e UPDATE. Em que situações cada um deve ser usado?

INSERT INTO: É usado para criar/inserir novos registros (linhas) em uma tabela. Você usa quando um novo dado passa a existir (ex: cadastrar um novo cliente).

UPDATE: É usado para alterar/modificar dados que já existem na tabela. Você usa quando precisa corrigir ou atualizar uma informação (ex: o cliente mudou de endereço).

2. Qual a função do comando DELETE e como ele se diferencia do comando TRUNCATE?
Ambos servem para apagar dados, mas funcionam de forma diferente:

O DELETE apaga linhas específicas baseado em uma condição (cláusula WHERE). Ele apaga linha por linha e gera logs, sendo um processo mais lento, mas que pode ser desfeito (rollback) em uma transação.

O TRUNCATE limpa a tabela inteira de uma vez. Ele não aceita a cláusula WHERE, é muito mais rápido que o DELETE e reseta contadores de auto-incremento (como IDs).

3. Por que é importante usar a cláusula WHERE em comandos como UPDATE e DELETE?
Porque sem o WHERE, o banco de dados aplicará a alteração ou a exclusão em todas as linhas da tabela. Esquecer o WHERE em um UPDATE mudará o salário de todos os funcionários para o mesmo valor, e em um DELETE apagará o banco de dados inteiro por acidente.

4. Descreva a utilidade da cláusula ORDER BY e como ela pode ser aplicada em consultas.
O ORDER BY serve para organizar o resultado de uma consulta (SELECT) em uma ordem específica. Ele pode ser aplicado de forma crescente (ASC - do menor para o maior, ou A-Z) ou decrescente (DESC - do maior para o menor, ou Z-A). Pode ser usado em textos, números e datas.

5. O que significa a palavra-chave DEFAULT no contexto de inserção de dados? Dê um exemplo de uso.
Significa "Padrão". Se uma coluna tiver a restrição DEFAULT, o banco de dados preencherá essa coluna automaticamente com o valor padrão estipulado caso o usuário não envie nenhuma informação para ela durante um INSERT.
Exemplo: status VARCHAR(20) DEFAULT 'Ativo'. Se ao criar um usuário o status não for informado, ele será salvo como 'Ativo'.

6. Qual a finalidade da cláusula DISTINCT e em que situações ela é útil?
O DISTINCT remove resultados duplicados de uma consulta, retornando apenas valores únicos. É muito útil quando você quer saber as categorias de algo, mas não a quantidade. Por exemplo, para saber de quais cidades são seus clientes, um SELECT DISTINCT cidade trará "São Paulo" apenas uma vez, mesmo que existam 100 clientes de lá.

7. Explique como a cláusula GROUP BY funciona e cite um exemplo prático de sua aplicação.
O GROUP BY agrupa linhas que têm os mesmos valores em colunas específicas e permite usar funções de agregação (como COUNT, SUM, AVG) nesses grupos.
Exemplo prático: Um e-commerce quer saber quanto vendeu por dia. Ele usaria SELECT data, SUM(valor_compra) FROM vendas GROUP BY data; para somar as vendas agrupadas por cada dia específico.

8. Qual é o impacto de não usar índices no banco de dados durante consultas que utilizam filtros (WHERE)?
Sem um índice, o banco de dados precisa fazer o que chamamos de Full Table Scan (varredura completa da tabela). Ele terá que ler linha por linha, do começo ao fim, para encontrar os registros que combinam com o filtro. Em tabelas com milhões de registros, isso causa extrema lentidão e consome muito processamento.

9. Cite dois operadores de comparação e dois operadores lógicos em SQL, explicando como funcionam.

Operadores de Comparação:

= (Igual): Verifica se o valor da esquerda é exatamente igual ao da direita (ex: idade = 18).

> (Maior que): Verifica se o valor da esquerda é numericamente superior ao da direita (ex: preco > 50).

Operadores Lógicos:

AND (E): Exige que todas as condições sejam verdadeiras para retornar o registro (ex: cargo = 'Gerente' AND salario > 5000).

OR (OU): Exige que pelo menos uma das condições seja verdadeira para retornar o registro (ex: cidade = 'Joinville' OR cidade = 'Curitiba').

10. Qual a diferença entre HAVING e WHERE? Por que o HAVING é usado em conjunto com o GROUP BY?

O WHERE filtra as linhas antes delas serem agrupadas. Ele não aceita funções de agregação (como SUM ou COUNT).

O HAVING filtra os resultados depois que eles foram agrupados pelo GROUP BY. É por isso que ele é usado em conjunto com o GROUP BY: ele permite colocar condições nos totais/agrupamentos (ex: GROUP BY departamento HAVING COUNT(*) > 10 para mostrar apenas departamentos com mais de 10 funcionários).