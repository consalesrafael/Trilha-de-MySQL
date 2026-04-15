1. Explique a diferença entre os comandos GRANT e REVOKE no MySQL.

GRANT: Concede (dá) privilégios a um usuário. Exemplo: Um novo funcionário entra no setor de vendas; você usa o GRANT para permitir que ele leia a tabela de produtos.

REVOKE: Revoga (retira) privilégios previamente concedidos. Exemplo: O funcionário de vendas é transferido para o RH; você usa o REVOKE para remover o acesso dele à tabela de produtos.

2. O que é o princípio do menor privilégio? Por que ele é importante?
É a prática de segurança onde um usuário recebe apenas as permissões estritamente necessárias para realizar o seu trabalho, e nada mais. É vital porque minimiza os danos. Se um usuário sofre um ataque hacker ou comete um erro (como digitar um comando de exclusão acidental), o impacto será limitado apenas àquilo que ele tem acesso, protegendo o resto do sistema.

3. Qual é a importância de usar senhas fortes em bancos de dados? Cite características.
Senhas fortes previnem ataques de força bruta (onde robôs tentam milhares de combinações por segundo) e roubo de credenciais. Uma senha segura deve ter:

Pelo menos 12 caracteres.

Mistura de letras maiúsculas e minúsculas.

Números.

Caracteres especiais (ex: @, #, !, &).

Nenhuma informação pessoal óbvia (nome, data de nascimento) ou palavras de dicionário comuns.

4. Por que é recomendável evitar o uso de usuários compartilhados?
Para garantir a auditoria e responsabilização (accountability). Se cinco pessoas usam a mesma conta admin e uma tabela importante é apagada, é impossível rastrear no log do sistema qual das cinco pessoas executou o comando. Usuários individuais garantem rastreabilidade.

5. Quais são os riscos de conceder permissões desnecessárias? Como evitar?
Os riscos incluem vazamento de dados confidenciais (se um estagiário tiver acesso à tabela de salários), perda de dados (alguém com permissão de DROP apagar uma tabela sem querer) ou corrupção do banco. Evita-se isso aplicando rigorosamente o Princípio do Menor Privilégio e fazendo revisões periódicas de acesso.

6. Como a restrição de acesso por host aumenta a segurança?
Mesmo que um cibercriminoso roube a senha do banco de dados, ele não conseguirá se conectar se não estiver fisicamente ou virtualmente (VPN) na máquina autorizada. Se um usuário é 'user'@'192.168.1.50', conexões vindas da internet aberta ou de qualquer outro IP serão rejeitadas imediatamente.

7. Descreva as permissões comuns e dê exemplos (SELECT, INSERT, UPDATE, DELETE).

SELECT: Permite ler dados. Exemplo: Um gerente gerando um relatório de vendas mensais.

INSERT: Permite adicionar novas linhas. Exemplo: O sistema de um site salvando um novo cliente que acabou de se cadastrar.

UPDATE: Permite alterar dados existentes. Exemplo: Um usuário mudando sua foto de perfil ou redefinindo sua senha.

DELETE: Permite excluir linhas. Exemplo: O cancelamento de um pedido e sua remoção do carrinho de compras.

8. O que é uma auditoria de usuários e permissões? Por que realizá-la?
É a revisão sistemática de quem tem acesso ao banco de dados e o que podem fazer. É importante fazê-la regularmente para identificar e remover contas órfãs (de ex-funcionários) e corrigir o "acúmulo de privilégios" (quando um funcionário muda de cargo várias vezes e acumula permissões antigas que não precisa mais).

9. Quais práticas devem ser seguidas ao conceder permissões em ambiente multiusuário?

Nunca usar o usuário root para a operação diária.

Criar contas individuais nominais (não genéricas).

Usar Roles (papéis/grupos) para agrupar permissões (ex: papel vendedores, papel rh) e atribuir os usuários aos papéis, facilitando a gestão.

Aplicar o princípio do menor privilégio.

10. Ambiente de Produção: Desenvolvedores x Administradores. Como configurar?

Desenvolvedores: Devem ter apenas acesso de leitura (SELECT) aos dados de produção para fins de investigação de bugs. Eles nunca devem ter permissão de alteração (INSERT, UPDATE, DELETE) direta no banco de produção. Modificações na estrutura do banco de produção devem ser feitas via scripts automatizados de deploy.

Administradores (DBAs): Terão privilégios elevados (ALL PRIVILEGES), mas devem acessá-los apenas através de redes seguras (VPN, Bastion Hosts), usando autenticação multifator (MFA) e com auditoria rigorosa (logs) de todas as ações estruturais tomadas no ambiente.