# nodeChat
### Sistema de chat online para uso diverso em vários segmentos. Exemplo, sites de e-commerce, modulo  de sistemas de atendimento, etc.

* Será desenvolvido para interoperabilidade oferecendo uma api no formato json.
* Terá inicialmente como métas (issues) iniciais:

**1. Cadastro de usuário:**
Não será inicialmente nescessário a persistencia destas informações os usuários logaram pelo sistema informando e-mail e apelido.

**2. Cadastro de operadores:**
Os operadores serão cadastrados por nome, setor(atendimento, cobrança, etc...), email, senha, apelido.

**3. Cadastro de setores para atendimento:**
Tabela simples composta de id, nome do setor, e id_operadores.

**4. Fila de atendimento:**
Parte mais complexa pois será responsavel por calcular o número de ultilizadores, operadores e setores e ser capaz de equalizar em filas de atendimento.
