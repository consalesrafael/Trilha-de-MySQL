1. Conceito de Triggers
Triggers (gatilhos) são blocos de código SQL atrelados a uma tabela que são executados automaticamente quando um evento específico ocorre (INSERT, UPDATE ou DELETE).

Vantagens: Garantem a integridade dos dados de forma automática (mesmo que a aplicação tenha um bug e envie dados errados) e centralizam regras de negócios complexas diretamente no banco de dados.

2. Tipos de Triggers (BEFORE e AFTER)

BEFORE (Antes): Executa antes de o dado ser salvo fisicamente no disco. Uso: Validar dados, aplicar formatação (ex: forçar uma string a ficar em maiúscula) ou abortar operações inválidas (ex: impedir um cadastro de cliente menor de idade).

AFTER (Depois): Executa logo após a operação ser concluída com sucesso. Uso: Atualizar outras tabelas baseadas na ação (ex: baixar estoque após a venda) ou gerar registros em tabelas de log/auditoria.

3. Vantagens dos Eventos (em relação a cron jobs externos)

Nativos: Rodam direto no motor do banco, sem depender do sistema operacional (Linux/Windows).

Portabilidade: Ao migrar o banco de dados (fazer um dump), os eventos vão junto. Com cron jobs, você tem que lembrar de reconfigurar o servidor físico.

Acesso Direto: Têm acesso direto e otimizado às tabelas, sem precisar abrir novas conexões externas a cada execução.

4. Validação com Triggers
Um trigger usa condicionais (IF / ELSE) para avaliar a variável NEW (o novo dado que está entrando). Se o dado não passar na regra, usa-se o comando SIGNAL SQLSTATE para lançar uma exceção.

Exemplo teórico: Um trigger BEFORE UPDATE na tabela funcionarios. Se NEW.salario < OLD.salario, o trigger bloqueia a ação, impedindo a redução salarial na empresa.

5. Impacto de Triggers na Performance
Triggers rodam de forma síncrona dentro da transação principal. Isso significa que, se um INSERT disparar um trigger que demora 2 segundos, o seu INSERT vai demorar 2 segundos.

Cuidados: Evite laços de repetição (WHILE) dentro de triggers, não faça buscas em tabelas gigantes sem índices e cuidado com o "efeito cascata" (um trigger dispara outro, que dispara outro, sobrecarregando a CPU).

6. Automatização de Tarefas com Eventos
Eventos são o "despertador" do banco de dados para tarefas de rotina.

Exemplo prático: Em um e-commerce, o cliente tem 30 minutos para pagar um boleto. Um evento que roda a cada 5 minutos (EVERY 5 MINUTE) busca os pedidos com status "Aguardando Pagamento" criados há mais de 30 minutos e altera o status para "Cancelado", liberando o estoque automaticamente.

7. Ativação do Agendador de Eventos
Ele costuma vir desativado por padrão para economizar recursos de CPU e memória RAM em ambientes onde não há eventos programados. Para ativá-lo, roda-se o comando SET GLOBAL event_scheduler = ON;. Para tornar a mudança permanente, deve-se adicionar event_scheduler=ON no arquivo de configuração do MySQL (my.cnf ou my.ini).

8. Exclusão de Triggers
A sintaxe é DROP TRIGGER [IF EXISTS] nome_do_trigger;.

O que acontece com os dados: Absolutamente nada. Os dados que já foram inseridos, alterados ou registrados no log no passado por causa desse trigger permanecem intactos. Apenas as operações futuras deixarão de ativar a regra.

9. Melhores Práticas para Triggers

Seja minimalista: Triggers devem ser curtos e rápidos.

Evite regras de interface: Não coloque lógica de UI no banco de dados.

Documentação explícita: Documente a existência deles. O maior problema dos triggers é que eles são "invisíveis" para um programador novato, que pode ficar confuso sem saber por que um dado está mudando sozinho. Centralizar as regras beneficia a consistência, mas exige comunicação na equipe.

10. Planejamento de Eventos
Planejar eventos é crucial para gerenciar os recursos de hardware (I/O de disco).

Problemas: Se um evento mal configurado (como uma exclusão em massa de milhões de logs antigos) for agendado para rodar às 14h de uma Black Friday, ele vai bloquear tabelas (Table Lock), consumir toda a memória e fazer o sistema travar para os usuários reais. Eles devem ser planejados para janelas de manutenção (madrugadas).