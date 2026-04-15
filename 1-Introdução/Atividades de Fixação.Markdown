1. Explique o que é o MySQL e cite ao menos três de suas vantagens.
R: O MySQL é um Sistema de Gerenciamento de Banco de Dados Relacional (SGBDR) de código aberto, baseado na linguagem SQL (Structured Query Language). Ele é amplamente utilizado para gerenciar e organizar dados em tabelas.
Vantagens:

Código aberto e gratuito: Possui uma versão comunitária gratuita com excelente desempenho.

Alta performance e escalabilidade: Consegue lidar desde pequenos projetos até bancos de dados massivos.

Multiplataforma: Funciona em diversos sistemas operacionais, como Linux, Windows e macOS.

2. Qual a diferença entre um banco de dados relacional e um banco de dados não relacional? Dê exemplos práticos de uso.
R:

Relacional (SQL): Armazena dados em tabelas estruturadas (linhas e colunas) com esquemas rígidos e relacionamentos definidos. Garante consistência e integridade (ACID). Exemplo de uso: Sistemas financeiros, ERPs e controle de estoque, onde uma venda precisa estar estritamente ligada ao cadastro do cliente e do produto.

Não relacional (NoSQL): Armazena dados em formatos flexíveis (documentos, chave-valor, grafos), sem um esquema fixo. Escala horizontalmente com mais facilidade. Exemplo de uso: Catálogos de produtos de e-commerce com atributos muito variados, feeds de redes sociais ou armazenamento de logs de servidores.

3. Cite e explique os principais componentes da arquitetura do MySQL.
R: * Camada de Conexão/Cliente: Gerencia as conexões dos usuários, autenticação e segurança.

Camada de Servidor (Core SQL): O cérebro do MySQL. Contém o Parser (que analisa a sintaxe SQL), o Optimizer (que decide a forma mais rápida de executar a query) e os Caches/Buffers (memória temporária).

Camada de Motores de Armazenamento (Storage Engines): Responsável por gravar, ler e atualizar os dados no disco físico (ex: InnoDB, MyISAM).

4. Qual a função do motor de armazenamento do MySQL? Explique a diferença entre InnoDB e MyISAM.
R: O motor de armazenamento (Storage Engine) dita como o MySQL grava, lê e organiza as informações no disco rígido.

InnoDB: É o motor padrão atual. Suporta transações (se der erro no meio de um processo, ele desfaz tudo), chaves estrangeiras (integridade referencial) e bloqueio em nível de linha (vários usuários podem editar a mesma tabela simultaneamente). É focado em segurança e integridade.

MyISAM: Motor mais antigo. Não suporta transações nem chaves estrangeiras. Bloqueia a tabela inteira durante uma escrita. É muito rápido para leituras, mas menos seguro em caso de falhas do sistema.

5. Identifique e explique a função de três ferramentas de interface gráfica utilizadas para o MySQL.
R:

MySQL Workbench: Ferramenta oficial da Oracle. Ideal para modelagem visual de dados (diagramas ER), desenvolvimento de queries e administração avançada do servidor.

DBeaver: Uma ferramenta universal de código aberto. Permite conectar não só ao MySQL, mas a quase qualquer outro banco de dados (PostgreSQL, SQLite, Oracle), sendo ótima para desenvolvedores que lidam com várias tecnologias.

phpMyAdmin: Ferramenta baseada em web (roda no navegador), escrita em PHP. É muito popular em painéis de hospedagem de sites (como o cPanel) para administração rápida e acessível.

6. Descreva o processo de conexão ao MySQL via terminal. Quais são os comandos necessários?
R: Você deve abrir o terminal do seu sistema operacional e digitar o comando de chamada do cliente MySQL, passando o usuário e a flag de senha. O comando é: mysql -u nome_do_usuario -p. Ao apertar Enter, o terminal solicitará que você digite a senha (os caracteres não aparecerão por segurança). Após inserir a senha e apertar Enter, você estará conectado.

7. Como é possível listar todos os bancos de dados existentes no MySQL? Escreva o comando SQL correspondente.
R: O comando para listar os bancos de dados do servidor é:
SHOW DATABASES;

8. Como criar uma conexão no MySQL Workbench? Liste o passo a passo.
R:

Abra o MySQL Workbench.

Na tela inicial, clique no ícone de "+" ao lado de "MySQL Connections".

Dê um nome para a conexão no campo "Connection Name".

Verifique o "Hostname" (geralmente 127.0.0.1 ou localhost para uso local) e a porta (padrão 3306).

Insira o nome de usuário no campo "Username" (ex: root).

Clique em "Test Connection", insira a senha e clique em "OK".

9. O que é e para que serve o comando USE nome_do_banco; no MySQL?
R: Serve para "selecionar" ou "entrar" em um banco de dados específico. Como um servidor MySQL pode hospedar vários bancos de dados ao mesmo tempo, você precisa usar o comando USE para informar ao sistema em qual banco de dados as suas próximas consultas (como criar tabelas ou buscar dados) devem ser executadas.

10. No MySQL, qual é o comando para listar todas as tabelas de um banco de dados? Escreva o comando e um exemplo prático.
R: O comando é SHOW TABLES;.
Exemplo prático:
USE sistema_vendas; (primeiro você seleciona o banco)
SHOW TABLES; (depois você lista as tabelas dentro dele, que retornarão nomes como "clientes", "produtos", "pedidos").

11. Dê um exemplo prático de conexão ao MySQL utilizando o DBeaver. Quais são os parâmetros necessários para essa conexão?
R: No DBeaver, você clica em "Nova Conexão" (ícone de tomada) e seleciona o "MySQL". Os parâmetros necessários são:

Host: localhost (ou o IP do servidor remoto).

Porta: 3306.

Database: (Opcional) o nome de um banco específico para já abrir nele.

Username: root (ou outro usuário configurado).

Password: Sua senha de acesso.

12. Durante a conexão via terminal, o comando mysql -u root -p é utilizado. Explique o que cada parte desse comando significa.
R: * mysql: Chama o programa cliente do MySQL no terminal.

-u root: A flag -u especifica o usuário (user) que está tentando conectar, que neste caso é o administrador root.

-p: A flag -p indica que o acesso exige senha (password). Ela faz com que o terminal exiba um prompt seguro pedindo a senha logo após você pressionar Enter.

13. Cite as principais diferenças entre o MySQL Workbench, o DBeaver e o phpMyAdmin. Qual deles é mais indicado para o uso web?
R: * Workbench é um aplicativo desktop oficial, excelente para criar arquiteturas visuais e diagramas do MySQL.

DBeaver é um aplicativo desktop universal, focado em desenvolvedores que precisam gerenciar múltiplos tipos de bancos de dados além do MySQL em um só lugar.

phpMyAdmin roda em um navegador web, não exigindo instalação pesada na máquina do cliente.

Mais indicado para uso web: phpMyAdmin.

14. Suponha que você precise garantir que apenas usuários autenticados possam acessar um banco de dados MySQL. Que práticas de segurança você aplicaria?
R: 1.  Nunca usar o usuário root nas aplicações; criar usuários específicos para cada aplicação.
2.  Aplicar o "Princípio do Menor Privilégio" usando o comando GRANT (ex: um usuário de relatório só tem permissão de leitura SELECT, não podendo deletar dados).
3.  Exigir senhas fortes e complexas.
4.  Desativar o acesso remoto (bind-address em localhost) ou liberar o acesso apenas para os IPs específicos (firewall) dos servidores que precisam conectar.

15. Explique o conceito de buffer de memória no MySQL e sua importância para a performance do banco de dados.
R: O buffer de memória (especialmente o Buffer Pool do InnoDB) é uma área reservada na memória RAM do servidor onde o MySQL guarda cópias das tabelas e índices frequentemente acessados.