# nodeChat

> Sistema de chat online para uso diverso em vários segmentos. Exemplo, sites de e-commerce, modulo  de sistemas de atendimento, etc.

**Características:**
* Será desenvolvido para interoperabilidade oferecendo uma API no formato Json.
* Visa inicialmente ser simples de configurar e operar.
* Sistema desenvolvido com NodeJs, WebSocket e MongoDB.

**1. Cadastro de usuário:**
* Não será inicialmente necessário a persistência destas informações os usuários logaram pelo sistema informando e-mail e apelido.

**2. Cadastro de operadores:**
* Os operadores serão cadastrados por nome, setor(atendimento, cobrança, etc...), e-mail, senha, apelido.

**3. Cadastro de setores para atendimento:**
* Tabela simples composta de id, nome do setor, e id_operadores.

**4. Fila de atendimento:**
* Parte mais complexa pois será responsável por calcular o número de utilizadores, operadores e setores e ser capaz de equacionar em filas de atendimento.
