## Casos de Uso

**Caso de Uso Realizar Cadastro**

Identificador do requisito: Realizar cadastro.<br />
Descrição: Este caso de uso permite que o cliente realize seu cadastro.<br />
Evento Iniciador: Tela de cadastros disponíveis.<br />
Atores: Cliente.<br />
Pré-condição: Não há.<br />
Sequência de Eventos:<br />
1 – Usuário informa os dados de cadastro.<br />
2 – Sistema valida os dados e os inclui em um banco de dados.<br />
3 – Sistema retorna mensagem de cadastramento efetuado com sucesso.<br />
Pós-Condição: Dados inseridos no banco de dados.<br />
Extensões: Se dados forem informados incorretamente o sistema deverá pedir para que<br />
eles sejam informados novamente.<br />
Informações inválidas: Se a informação prescrita for inválida o
usuário deverá informá-la de novo.
Inclusões: Validar dados.<br />
Requisitos não funcionais: se o CPF (Cadastro de Pessoas Físicas) é inválido.<br />
Descrição: As informações descritas só poderão ser cadastras se estas forem validadas com sucesso<br />

**Caso de uso Buscar Livros**

Identificador do requisito: Buscar livros.<br />
Descrição: Este caso de uso permite que o cliente realize busca de produtos.<br />
Evento Iniciador: Tela de vitrine de produtos.<br />
Atores: Cliente.<br />
Pré-condição: não há.<br />

**Caso de uso Realizar Compras**

Identificador do requisito: Realizar compras.<br />
Descrição: Este caso de uso permite que o cliente efetue compras diretamente ou então inclua os itens selecionados no carrinho de compras para finalizar a compra posteriormente.<br />
Evento Iniciador: Tela de apresentação da vitrine de produtos.<br />
Atores: Cliente.<br />
Pré-condição: Para uma compra ser realizada deve haver saldo em estoque.<br />
Sequência de Eventos:<br />
1 – Cliente seleciona o Produto.<br />
2 – Cliente inclui o produto no carrinho de compra(se desejar).<br />
3 – Sistema calcula o Frete.<br />
4 – Cliente seleciona forma de pagamento.<br />
5 – Sistema finaliza Compra.<br />

**Caso de uso Rastrear Produtos**

Identificador do requisito: Realizar Produtos<br />
Descrição: Este caso de uso permite que o cliente rastreie o produto sempre que realizar uma compra.<br />
Evento Iniciador: Mapa de rastreio.<br />
Atores: Cliente.<br />
Pré-condição: Um cliente só consegue rastrear um pedido se realizar uma compra.<br />
Sequência de Eventos:<br />
1 – Cliente seleciona mapa de rastreio.<br />
2 - Consegue visualizar informações de onde seu pedido está.<br />

**Caso de uso Cadastrar Produtos.**

Identificador do requisito: Cadastrar produtos.<br />
Descrição: Este caso de uso permite que o administrador cadastre produtos.<br />
Evento Iniciador: Tela de cadastro de produtos disponíveis.<br />
Atores: Administrador.<br />
Pré-condição: não há.<br />
Sequência de Eventos:<br />
1 – Administrador informa dados.<br />
2 – Sistema valida estes dados e os inclui no banco de dados.<br />
3 – Sistema retorna mensagem de cadastramento efetuado com sucesso.<br />
Pós-Condição: Dados de cadastro de produtos incluídos no sistema.<br />

**Caso de uso Gerenciar Pedido.**

Identificador do requisito: Gerenciar pedido.<br />
Descrição: Este caso de uso permite que o administrador gerencie os pedidos.<br />
Evento Iniciador: Pedidos realizados por clientes<br />
Atores: Administrador.<br />
Pré-condição: clientes fizeram a compra de produtos<br />
Sequência de Eventos:<br />
1 – Recebe o pedido.<br />
2 – Separa o produto<br />
3 – Atualiza estoque<br />
Pós-Condição: Disponibiliza para o entregador.<br />

**Caso de uso Realizar Entrega**

Identificador do requisito: Realizar Entrega<br />
Descrição: Este caso de uso permite que o entregador realize a entrega do produto.<br />
Evento Iniciador: Origem e Destino<br />
Atores: Entregador.
Pré-condição: O entregador será acionado após a confirmação do pedido.<br />
Sequência de Eventos:<br />
1 – Entregador busca o produto na origem.<br />
2 - Consulta a melhor rota.<br />
3 - Entrega o produto ao destino.<br />

***

## Diagrama de casos de uso
![](https://github.com/Juliomtta/Projeto-DS/blob/45ef22626b890f9cb8366ebfe189e07274307c33/Caso_de_uso/Diagrama_Caso_de_Uso.png)

***
## Diagramas de sequência

Ator cliente: Caso de uso Buscar livro
![](https://github.com/Juliomtta/Projeto-DS/blob/main/Caso_de_uso/BucarProdutos.png)

Ator cliente: Caso de uso Realizar compras
![](https://github.com/Juliomtta/Projeto-DS/blob/main/Caso_de_uso/Sequencia_Realizar_Compra.png)

Ator administrador: Caso de uso Cadastrar produtos
![](https://github.com/Juliomtta/Projeto-DS/blob/main/Caso_de_uso/CadastrarProduto.png)

Ator administrador: Caso de uso Gerenciar pedidos
![](https://github.com/Juliomtta/Projeto-DS/blob/main/Caso_de_uso/GerenciarPedidos.png)

Ator entregador: Caso de uso Realizar entrega
![](https://github.com/Juliomtta/Projeto-DS/blob/main/Caso_de_uso/RealizarEntrega.png)