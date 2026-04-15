1. Definição de Backup e Restauração

Importância: Backups são a principal linha de defesa contra perda de dados. Eles garantem a continuidade do negócio caso algo dê errado.

Riscos da ausência: Exclusão acidental por um funcionário, falhas no disco rígido, desastres naturais (incêndio no servidor) ou ataques de ransomware (sequestro de dados). Sem backup, a empresa pode ir à falência.

2. Comando mysqldump
É um utilitário de backup lógico que gera um arquivo de texto com comandos SQL (como CREATE TABLE e INSERT). Quando executado, esse arquivo recria o banco de dados.

Quando usar: Migração entre servidores, backups agendados e cópias de segurança de bancos pequenos e médios.

Principais opções: --routines (inclui funções e procedures), --triggers e --single-transaction (garante um backup consistente sem bloquear as tabelas do InnoDB).

3. Diferença entre Backup Completo e Backup Incremental

Completo: Faz uma cópia de tudo. Vantagem: Muito fácil de restaurar (basta rodar um arquivo). Desvantagem: Demora muito e consome muito espaço em disco.

Incremental: Faz backup apenas dos dados alterados desde o último backup. Vantagem: Super rápido e arquivo pequeno. Desvantagem: Restauração mais complexa e demorada (é preciso restaurar o último backup completo + todos os incrementais em sequência).

4. Logs Binários no MySQL
São arquivos que registram todas as instruções de alteração de dados (INSERT, UPDATE, DELETE) feitas no banco. Eles são a base dos backups incrementais e da replicação (sincronizar um servidor mestre com um escravo). Para fazer backup, basta salvar os logs gerados após o último mysqldump.

5. Importação de Arquivos CSV
O comando LOAD DATA INFILE é a forma mais rápida de importar arquivos de texto para o MySQL. Ele lê o arquivo direto do disco do servidor. É necessário configurar os separadores para que o MySQL entenda o texto. Ex: FIELDS TERMINATED BY ',' (diz que a vírgula separa colunas) e LINES TERMINATED BY '\n' (diz que a quebra de linha separa os registros).

6. Exportação de Dados com SELECT INTO OUTFILE
Este comando pega o resultado de uma consulta SELECT e grava em um arquivo no servidor, em vez de mostrar na tela. É excelente para gerar relatórios. Suas principais opções são as mesmas do LOAD DATA: definir delimitadores (TERMINATED BY) e aspas para textos (ENCLOSED BY).

7. Boas Práticas de Backup

Regra 3-2-1: Tenha 3 cópias dos dados, em 2 mídias diferentes, com 1 delas fora do ambiente de TI da empresa (nuvem).

Criptografia: Backups contêm dados sensíveis; eles devem ser criptografados, especialmente se forem para a nuvem.

Rotatividade (Retenção): Configure sistemas para apagar backups muito antigos automaticamente, evitando que o disco do servidor lote.

8. Testes de Restauração
Um backup só é válido se puder ser restaurado. É vital realizar testes porque arquivos de backup podem corromper, senhas podem mudar e versões do banco podem se tornar incompatíveis. Os testes identificam esses problemas antes de uma emergência real, garantindo que o tempo de recuperação (RTO) seja aceitável.

9. Formatos de Exportação (CSV) e Integração
O formato CSV (Valores Separados por Vírgula) é usado massivamente porque é texto puro, universal e extremamente leve. Quase qualquer linguagem de programação (Python, PHP, Java), banco de dados (Oracle, SQL Server) e software de planilhas (Excel, Google Sheets) consegue ler e gerar arquivos CSV sem precisar de drivers ou softwares proprietários.

10. Automatização de Backups

Vantagens: Elimina o erro humano (o esquecimento), garante que as cópias sejam feitas fora do horário de pico (ex: madrugada) e padroniza o formato dos arquivos.

Cuidados: É essencial criar um sistema de alertas. O administrador deve ser notificado (por e-mail, Slack, etc.) caso o script do cron job falhe ou o disco fique sem espaço. Automatizar o backup e nunca checar se ele está funcionando é um risco gigantesco.