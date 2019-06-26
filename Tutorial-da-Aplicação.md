Este tutorial tem como objetivo explicar como sera a interação do usuário com a aplicação. A navegação é baseada em menus.
No menu principal haverá os seguintes itens:

### Cadastro
No cadastro existe um submenu com os seguintes itens:

* Cadastrar Locatário 
                                                                                                       
Nesse item o usuário pode cadastrar um locatário informando seus dados: nome, categoria (Aluno, Professor ou Técnico), e uma senha. Logo apos o sistema gera automaticamente um numero de matricula único para aquele locatário.

* Cadastrar Exemplar

Nesse item o usuário pode cadastrar um exemplar, sendo ele um livro ou um artigo, haverá um submenu para escolher o tipo de exemplar, para o livro são pedidos os seguintes dados: titulo, autor, volume, numero de paginas e a quantidade desse exemplar. Para artigo são pedidos os seguintes dados: titulo, autor, revista e a quantidade. Logo apos o sistema gera um código de identificação único do exemplar.

* Cadastrar Configuração

No cadastro de configuração deverá ser informado o valor da multa a ser aplicada diariamente no caso de atraso na devolução de um exemplar, seguido do prazo para a devolução de acordo com as categorias (aluno, professor e técnico).

### Empréstimo
Para realização de um empréstimo é pedido o numero da matricula do locatário e o código do exemplar que o locatário deseja alugar, apos isso é mostrado uma mensagem de sucesso e a data em que o exemplar deverá ser devolvido.

### Devolução
para devolver um exemplar é pedido a matricula do locatário e o código do exemplar a ser devolvido, no intuito do Professor poder testar quando poderá haver uma possível devolução fora do prazo é pedido o dia e mês da devolução, caso esteja em atraso é mostrado uma mensagem com o valor da multa a ser cobrado.

### Relatórios
haverá um menu com os tipo de relatório que o usuário deseja ver que são:
* Relatório de locatário

É mostrada uma lista com todas as informações dos locatários que foram cadastrados.
* Relatório de exemplares

É mostrada uma lista com todas as informações de todos os exemplares que foram cadastrados.
* Relatório de empréstimos

A visualização dos empréstimos pode ser geral, mostrando todos os empréstimos, ou mostrando apenas empréstimo de um locatário especifico haverá um submenu para essa escolha, caso escolha mostrar empréstimos por locatário é pedido o numero da matricula.
* Relatório de empréstimos em atraso

Da mesma forma do item anterior mas exibindo apenas os empréstimos que estão com atraso.

### Pesquisar
Pode ser pesquisado as informações de locatários e de exemplar, quando selecionado o pesquisar locatário é pedido a matricula do locatário, quando é selecionado o pesquisar exemplar, haverá opções de pesquisar por código e pesquisar por detalhes, detalhes poderão ser alguma informação do exemplar como titulo, autor etc.

### Alterar Configurações
O usuário pode alterar informações da configuração que foi cadastrada sera exibido um submenu mostrados qual dos itens da configuração deseja ser alterada.

# Executando a aplicação
para abrir o arquivo .jar deve ser utilizado o cmd do windows, na pasta onde se localiza o arquivo executar o seguinte comando: `java -jar arquivo.jar` . Lembrando que deve ter o java instalado na maquina para executar esse comando.
