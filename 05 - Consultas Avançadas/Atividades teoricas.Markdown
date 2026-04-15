1. Explique o que é um INNER JOIN e cite um exemplo prático onde ele seria utilizado.
É a junção mais comum. O INNER JOIN retorna apenas as linhas que possuem correspondência nas duas tabelas interligadas.

Exemplo prático: Um sistema escolar precisando listar as "Matrículas Aprovadas". Você uniria a tabela Alunos com a tabela Disciplinas e só veria quem de fato se matriculou; alunos sem matérias ou matérias sem alunos não apareceriam.

2. Qual a diferença entre LEFT JOIN e RIGHT JOIN? Cite um exemplo prático para cada um.

LEFT JOIN: Retorna todos os registros da tabela da esquerda, e apenas os registros correspondentes da tabela da direita (preenchendo com NULL onde não há vínculo).

Exemplo: Listar todos os clientes cadastrados em um E-commerce, mesmo os que nunca compraram nada, para mandar um cupom de primeira compra.

RIGHT JOIN: É o oposto; retorna todos os registros da tabela da direita, e apenas os da esquerda que correspondem.

Exemplo: Listar todos os chamados de suporte técnico de um sistema, preenchendo o nome do analista responsável (mesmo que o chamado ainda não tenha um analista atribuído).

3. Explique como o FULL OUTER JOIN pode ser emulado no MySQL. Por que ele não é nativo?
Ele é emulado fazendo a união dos resultados de um LEFT JOIN com os resultados de um RIGHT JOIN através do operador UNION. Ele não é nativo no MySQL por decisões históricas de design dos desenvolvedores do banco, que priorizaram a performance e consideraram que a emulação com UNION (que remove duplicatas automaticamente) era suficiente para os raros casos em que a junção total é necessária.

4. O que são subconsultas simples? Dê um exemplo onde uma subconsulta seria mais eficiente do que um JOIN.
Subconsultas simples são consultas (SELECT) embutidas dentro de outra consulta principal, executadas uma única vez antes da consulta externa. São muito eficientes (às vezes mais que JOINs) quando precisamos apenas de um valor escalar (um único resultado) para usar como filtro.

Exemplo: SELECT nome FROM produtos WHERE preco > (SELECT AVG(preco) FROM produtos). (Buscar produtos mais caros que a média da loja). Fazer isso com JOIN seria bem mais complexo.

5. Qual a diferença entre uma subconsulta simples e uma subconsulta correlacionada?

Simples: A subconsulta é independente; ela pode ser rodada sozinha, executa uma vez só e entrega o resultado para a consulta externa.

Correlacionada: A subconsulta depende de informações (uma coluna) da consulta externa. Ela é executada repetidas vezes, uma vez para cada linha que a consulta externa processa.

6. Explique o conceito de funções de agregação e liste as mais utilizadas no MySQL.
São funções matemáticas que executam cálculos em um conjunto de valores (várias linhas) e retornam um único valor resumido.

As mais utilizadas são: COUNT() (conta linhas), SUM() (soma valores), AVG() (média dos valores), MAX() (maior valor) e MIN() (menor valor).

7. Qual a função do GROUP BY em uma consulta SQL? Em quais casos ele deve ser utilizado?
Ele serve para agrupar linhas que têm os mesmos valores em uma ou mais colunas, transformando-as em "blocos". Deve ser utilizado sempre que quisermos usar funções de agregação divididas por categorias. (Ex: Somar as vendas agrupadas por mês; contar funcionários agrupados por departamento).

8. O que é a cláusula HAVING? Como ela difere da cláusula WHERE?
Ambas filtram dados, mas o tempo de execução é diferente.

O WHERE filtra as linhas individuais antes de serem agrupadas (não aceita funções de agregação).

O HAVING filtra os resultados depois que eles foram agrupados pelo GROUP BY. (Aceita funções de agregação, como HAVING SUM(vendas) > 1000).

9. Cite dois cenários práticos onde você utilizaria a combinação de GROUP BY e funções de agregação.

RH: Saber qual o salário médio de cada setor da empresa (SELECT setor, AVG(salario) GROUP BY setor).

Controle de Estoque: Contar quantos produtos diferentes existem dentro de cada categoria no armazém (SELECT categoria, COUNT(id_produto) GROUP BY categoria).

10. Explique a importância dos JOINs em bancos de dados relacionais. Como eles contribuem para evitar redundâncias e promover eficiência?
Bancos relacionais são baseados na normalização: os dados são fragmentados em tabelas separadas para não repetir informações (ex: você cria uma tabela "Clientes" e uma "Pedidos" para não ter que digitar o CPF do cliente em toda linha de pedido). O JOIN é a "cola" essencial que permite reunir essas peças de volta no momento de ler os dados, garantindo que o banco ocupe pouco espaço em disco (eficiência) e evite atualizações esquecidas (integridade).