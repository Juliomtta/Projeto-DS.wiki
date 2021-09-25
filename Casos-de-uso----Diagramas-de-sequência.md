### Casos de Uso

**Caso de Uso Realizar Cadastro**

Identificador do requisito: Realizar cadastro.<br />
Descrição: Este caso de uso permite que o cliente realize seu cadastro.
Evento Iniciador: Tela de cadastros disponíveis.
Atores: Cliente.
Pré-condição: Não há.
Sequência de Eventos:
1 – Usuário informa os dados de cadastro.
2 – Sistema valida os dados e os inclui em um banco de dados.
3 – Sistema retorna mensagem de cadastramento efetuado com sucesso.
Pós-Condição: Dados inseridos no banco de dados.
Extensões: Se dados forem informados incorretamente o sistema deverá pedir para que
eles sejam informados novamente.
Informações inválidas: Se a informação prescrita for inválida o
usuário deverá informá-la de novo.
Inclusões: Validar dados.
Requisitos não funcionais: se o CPF (Cadastro de Pessoas Físicas) é inválido.
Descrição: As informações descritas só poderão ser cadastras se estas forem validadas com sucesso

Caso de uso Buscar Livros

Identificador do requisito: Buscar livros.
Descrição: Este caso de uso permite que o cliente realize busca de produtos.
Evento Iniciador: Tela de vitrine de produtos.
Atores: Cliente.
Pré-condição: não há.

Caso de uso Realizar Compras

Identificador do requisito: Realizar compras.
Descrição: Este caso de uso permite que o cliente efetue compras diretamente ou então inclua os itens selecionados no carrinho de compras para finalizar a compra posteriormente.
Evento Iniciador: Tela de apresentação da vitrine de produtos.
Atores: Cliente.
Pré-condição: Para uma compra ser realizada deve haver saldo em estoque.
Sequência de Eventos:
1 – Cliente seleciona o Produto.
2 – Cliente inclui o produto no carrinho de compra(se desejar).
3 – Sistema calcula o Frete.
4 – Cliente seleciona forma de pagamento.
5 – Sistema finaliza Compra.

Caso de uso Rastrear Produtos

Identificador do requisito: Realizar Produtos
Descrição: Este caso de uso permite que o cliente rastreie o produto sempre que realizar uma compra.
Evento Iniciador: Mapa de rastreio.
Atores: Cliente.
Pré-condição: Um cliente só consegue rastrear um pedido se realizar uma compra.
Sequência de Eventos:
1 – Cliente seleciona mapa de rastreio.
2 - Consegue visualizar informações de onde seu pedido está.

Caso de uso Cadastrar Produtos.

Identificador do requisito: Cadastrar produtos.
Descrição: Este caso de uso permite que o administrador cadastre produtos.
Evento Iniciador: Tela de cadastro de produtos disponíveis.
Atores: Administrador.
Pré-condição: não há.
Sequência de Eventos:
1 – Administrador informa dados.
2 – Sistema valida estes dados e os inclui no banco de dados.
3 – Sistema retorna mensagem de cadastramento efetuado com sucesso.
Pós-Condição: Dados de cadastro de produtos incluídos no sistema.

Caso de uso Gerenciar Pedido.

Identificador do requisito: Gerenciar pedido.
Descrição: Este caso de uso permite que o administrador gerencie os pedidos.
Evento Iniciador: Pedidos realizados por clientes
Atores: Administrador.
Pré-condição: clientes fizeram a compra de produtos
Sequência de Eventos:
1 – Recebe o pedido.
2 – Separa o produto
3 – Atualiza estoque
Pós-Condição: Disponibiliza para o entregador.

Caso de uso Realizar Entrega

Identificador do requisito: Realizar Entrega
Descrição: Este caso de uso permite que o entregador realize a entrega do produto.
Evento Iniciador: Origem e Destino
Atores: Entregador.
Pré-condição: O entregador será acionado após a confirmação do pedido.
Sequência de Eventos:
1 – Entregador busca o produto na origem.
2 - Consulta a melhor rota.
3 - Entrega o produto ao destino.




