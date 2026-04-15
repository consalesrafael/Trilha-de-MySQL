1. Definição de Funções:
Funções no MySQL são blocos de código pré-programados que aceitam argumentos, processam algo e obrigatóriamente retornam um único valor. Os tipos mais comuns são:

Strings: Trabalhar com textos (UPPER, SUBSTRING, CONCAT).

Numéricas/Matemáticas: Fazer cálculos (ROUND, ABS, POWER).

Datas: Manipular calendários e horários (NOW, DATEDIFF, YEAR).

Agregação: Resumir muitos registros (SUM, MAX, AVG).

2. Função CONCAT:
Ela junta (concatena) duas ou mais strings em uma só. Em relatórios, isso é extremamente útil para criar formatações de leitura amigável, como juntar uma coluna "Nome" e "Sobrenome" em uma única coluna de relatório chamada "Nome Completo", ou formatar saídas como CONCAT('R$ ', preco).

3. Funções de Data e Hora (NOW vs CURDATE):

NOW(): Retorna a data E a hora atual (ex: 2026-03-10 15:30:00). Útil para registrar timestamps de acesso ou transações bancárias.

CURDATE(): Retorna APENAS a data atual (ex: 2026-03-10). Útil para registrar a data de nascimento ou de faturamento, onde a hora não importa.

4. Arredondamento (ROUND vs FLOOR vs CEIL):

ROUND(): Arredonda para o mais próximo matematicamente (se decimal for >= 5, sobe). Uso: Fechar centavos em relatórios financeiros.

FLOOR(): Arredonda para baixo (corta as casas decimais). Uso: Em lógicas de negócio, como "Só vendemos o produto inteiro (1,5 m de cano vira 1 m cobrado)".

CEIL(): Arredonda para cima (o teto). Uso: "Se a corrida de táxi deu 2,1 km, cobra-se por 3 km".

5. Vantagens dos Procedimentos Armazenados:

Redução de Tráfego de Rede: Você não precisa mandar 50 linhas de comandos SQL do programa para o banco; você manda só 1 comando curto chamando a procedure e passando 2 parâmetros.

Segurança Centralizada: O banco esconde a lógica real. Usuários podem ser permitidos a chamar a procedure de Pagar_Funcionario() sem terem permissão para fazer um UPDATE direto na tabela de pagamentos.

Reutilização de Código: Múltiplas aplicações (um app móvel e um site web) podem chamar o mesmo procedimento, garantindo que a lógica de negócio (ex: cálculo de imposto) nunca fique divergente entre eles.

6. Parâmetros de Procedimentos:

IN: É o padrão. A procedure recebe esse valor do usuário, mas não pode mudá-lo para enviar de volta.

OUT: A procedure exporta uma resposta através dessa variável para o programa que a chamou, sem precisar retornar uma tabela (ex: um OUT que diz "Sucesso").

INOUT: O usuário passa um valor, a procedure o recebe, faz um cálculo, modifica essa mesma variável e a devolve para o usuário.

7. Execução de Procedimentos:
Utiliza-se o comando CALL.
Exemplo: CALL nome_da_procedure(parametro1);. Ele funciona avisando ao motor do MySQL para pegar aquele pacote de código salvo na memória, substituir os parâmetros recebidos e executar todas as instruções em cadeia.

8. Funções Definidas pelo Usuário (UDFs):
UDFs (User-Defined Functions) são rotinas criadas pelo próprio programador para realizar um cálculo específico que não existe nas funções nativas do banco. A grande diferença para Procedures é que:

Uma UDF tem que retornar um único valor (RETURNS tipo).

Uma UDF pode ser usada diretamente dentro de um SELECT ou WHERE (ex: SELECT dbo.fn_CalcularImposto(salario)), enquanto Procedures não podem ser colocadas dentro de SELECTs.

9. Aplicações de Funções Personalizadas:
Uma situação vantajosa é um e-commerce com regras complexas de frete. Se o cálculo envolve peso, CEP e promoções em vigor, você não vai escrever essa fórmula gigantesca em todo SELECT do site. Você cria uma função fn_CalculaFrete(id_produto, cep) e a reutiliza em qualquer consulta de forma limpa.

10. Funções vs Procedimentos (Resumo de Comparação):

Retorno de Valores: Funções precisam retornar 1 valor obrigatoriamente. Procedimentos não são obrigados a retornar nada (mas podem retornar tabelas inteiras ou múltiplos parâmetros OUT).

Uso em Consultas: Funções são usadas no meio de comandos DML (SELECT, INSERT, WHERE). Procedimentos não podem ser encaixados em consultas; eles são "programas à parte" que precisam ser acionados explicitamente com o comando CALL.