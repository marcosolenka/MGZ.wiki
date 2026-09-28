# 1. Tema e Escopo do Projeto

O sistema tem como objetivo reduzir as filas durante o atendimento e o pagamento dos clientes, tornando o processo mais rápido, eficiente e organizado. Além disso, busca diminuir a ocorrência de erros nos pedidos, que podem acontecer quando o atendente registra ou interpreta incorretamente as solicitações dos clientes. Dessa forma, o sistema também contribui para reduzir a sobrecarga dos atendentes, que poderão se concentrar principalmente na preparação e na entrega dos pedidos, enquanto o próprio cliente realiza o processo de escolha e registro de forma autônoma. Os usuários principais são cliente, administrador do estabelecimento, atendente e cozinha.

# 2. Entidades e coleções

O sistema é composto por 7 coleções principais, integrando subdocumentos embutidos e arrays com controle de tipos BSON:

## 2.1 Coleção Users

Representa os usuários cadastrados para administração do sistema e o usuário do totem de venda.
  - "_id": ObjectId -- Identificador único do usuário
  - "name": String -- nome descritivo do usuário
  - "user": String UNIQUE -- nome único para identificar o usuario(username)
  - "hashPassword": String --Senha do usuario
  - "role": String -- Perfil de acesso (Ex. ["admin", "totem"]) para que o backend PHP consiga diferenciar as permissões da API de forma explícita.
  - "active": Boolean -- Status de operação no sistema
  - "createdAt": Date -- Data de criação. (formato DD/MM/YYYY HH:MM:SS)
  - "updatedAt": Date -- Data de Atualização. (formato DD/MM/YYYY HH:MM:SS)

## 2.2 Coleção Categories

Representa as categorias dos produtos do sistema.

  - "_id": ObjectId -- Identificador único da categoria
  - "name": String -- Nome descritivo da categoria(Ex. ["Sorvete", "Milkshake", "Hambúrguer"])
  - "active": Boolean -- Status de permissão de utilização no sistema
  - "position": number -- Posição da categoria na tela incial do totem. (se não informado, ficará sempre após as categorias com posição definida).
  - "createdAt": Date -- Data de criação. (formato DD/MM/YYYY HH:MM:SS)
  - "updatedAt": Date -- Data de Atualização. (formato DD/MM/YYYY HH:MM:SS)

## 2.3 Coleção Products
Representa os produtos cadastrados no sistema.

  - "_id": ObjectId -- Identificador único do produto.
  - "categoryId": ObjectId -- Referência à categoria do produto.
  - "name": String -- Nome do produto.
  - "description": String -- Frase ou texto curto para apresentar o produto.
  - "price": Number -- Preço do produto.
  - "images": Array de Strings -- Caminho/nome das imagens do produto. (Ex. ["/images/products/milkshake.jpg", "/images/products/milkshake-2.jpg"])
  - "active": Boolean -- Status de permissão de utilização no sistema
  - "available": Boolean -- Status de disponibilidade de venda do produto(Possui o produto para venda ou não)
  - "createdAt": Date -- Data de criação. (formato DD/MM/YYYY HH:MM:SS)
  - "updatedAt": Date -- Data de Atualização. (formato DD/MM/YYYY HH:MM:SS)
  - "flavors": Array de objetos: Sabores disponíveis do produto. (Ex. ["Morango", "Chocolate"])
    - "flavorId": ObjectId -- Referência ao sabor do produto.
    - "name": String -- Nome do sabor
  - "extras": Array de objetos -- Adicionais disponíveis para o produto(Ex. ["Nutella", "Leite em Pó"]).
    - "extraId": ObjectId -- Referência ao adicional
    - "name": String -- Nome do adicional
    - "additionalPrice": Number -- Preço Adicional
    - "size": Array de String -- Tamanhos de produto(Ex. ["500ml", "250ml", "100ml"]

## 2.4 Coleção Order

Representa os pedidos dos clientes.

  - "_id": ObjectId -- Identificador único do pedido
  - "requestNumber": String -- Senha do pedido (Ex. Senha impressa para o cliente)
  - "items": Array de Objetos -- Produtos embutidos no pedido
    - "name": String -- Nome do produto
    - "productId": ObjectId -- Referência ao produto
    - "unitaryPrice": Number -- Preço unitário do produto
    - "quantity": Number -- Quantidade pedida daquele produto
      - "flavors": Array de objetos -- Sabores embutidos no produto do pedido
        - "name": String -- Nome do sabor
      - "extras": Array de objetos -- Adicionais embutidos no produto do pedido
        - "name": String -- Nome do adicional
        - "additionalPrice": Number -- Preço adicional
    - "subtotal": Number -- Valor daquele(s) produto(s) solicitado
  - "total": Number -- Valor total do pedido
  - "createdAt": Date -- Data de criação do pedido. (formato DD/MM/YYYY HH:MM:SS)
  - "doneAt": Date -- Data de finalização do pedido. (formato DD/MM/YYYY HH:MM:SS)

## 2.5 Coleção Payment

Representa o pagamento do cliente para o pedido.

  - "_id": ObjectId -- Identificador único do pagamento
  - "orderId": ObjectId -- Referência ao pedido
  - "method": String -- Método de pagamento
  - "status": String -- Status do pagamento(Ex. ["Efetuado", "Cancelado", "Recusado"])
  - "amount": Number -- Quantidade Paga
  - "transactionId": String -- ID da transação retornado pelo meio de pagamento.
  - "paidAt": Date -- Data de pagamento. (formato DD/MM/YYYY HH:MM:SS)

## 2.6 Coleção Flavors

Representa os sabores disponíveis para os produtos.
  - "_id": ObjectId -- Identificador único do sabor
  - "name": String -- Nome do sabor
  - "available": Boolean -- Status de disponibilidade de sabor(Possui o sabor para venda ou não)
  - "active": Boolean -- Status de permissão de utilização no sistema
  - "createdAt": Date -- Data de criação. (formato DD/MM/YYYY HH:MM:SS)
  - "updatedAt": Date -- Data de Atualização. (formato DD/MM/YYYY HH:MM:SS)

## 2.7 Extras

Representa os adicionais dos produtos.

  - "_id": ObjectId -- Identificador único do adicional
  - "name": String -- Nome do adicional
  - "additionalPrice": Number -- Valor adicional
  - "available": Boolean -- Status de disponibilidade de adicional do produto(Possui o adicional para venda ou não)
  - "active": Boolean -- Status de permissão de utilização no sistema
  - "createdAt": Date -- Data de criação. (formato DD/MM/YYYY HH:MM:SS)
  - "updatedAt": Date -- Data de Atualização. (formato DD/MM/YYYY HH:MM:SS)


# 3. Justificativa Técnica: Embedding vs. Referencing 

Relacionamento	Decisão Adotada	Justificativa Técnica e Trade-offs

## Categories → Products	Referencing (categoryId)	
Uma categoria pode possuir diversos produtos e cada produto pertence a uma categoria. Os produtos possuem ciclo de vida independente e podem ser cadastrados, alterados ou desativados sem modificar o documento da categoria. Manter a categoria em uma coleção própria evita duplicação de dados e permite consultar ou alterar seus dados de forma independente.

## Products → Flavors	Referencing (flavorId) com dados complementares embutidos	
Um mesmo sabor pode ser utilizado por diversos produtos, enquanto cada produto pode disponibilizar diversos sabores. Por isso, os sabores possuem existência independente e são mantidos na coleção Flavors. O produto armazena o flavorId como referência e também o name, facilitando a leitura das opções disponíveis sem precisar depender exclusivamente da consulta à coleção de sabores.

## Products → Extras	Referencing (extraId) com dados complementares embutidos	
Os adicionais podem ser compartilhados entre diferentes produtos e possuem cadastro próprio na coleção Extras. O uso de extraId evita a criação de cópias independentes do mesmo adicional. Os campos name e additionalPrice presentes no produto facilitam a apresentação das opções disponíveis para o cliente.

## Orders → Items	Embedding (Array de subdocumentos)	Os itens pertencem diretamente ao pedido e não possuem existência independente dentro do contexto da venda. Normalmente, os itens são consultados junto com o pedido, portanto mantê-los embutidos permite recuperar a comanda completa em uma única leitura. Além disso, evita a necessidade de uma coleção específica para itens de pedido e reduz operações de junção entre documentos.

## Order Item → Product	Referencing (productId) + Snapshot	
O productId mantém a referência ao produto original para rastreabilidade e consultas posteriores. Ao mesmo tempo, name e unitaryPrice são armazenados dentro do item como um snapshot do momento da compra. Dessa forma, alterações futuras no cadastro do produto não modificam o histórico de pedidos já realizados.

## Order Item → Flavors	Embedding (Snapshot Histórico)	
Os sabores selecionados fazem parte da configuração específica daquele item do pedido. Por isso, apenas o name é armazenado no pedido. Essa abordagem preserva o estado da compra mesmo que o sabor seja posteriormente renomeado, desativado ou removido da coleção Flavors.

## Order Item → Extras	Embedding (Snapshot Histórico)	
Os adicionais escolhidos pertencem à configuração específica do item comprado. O pedido armazena name e additionalPrice para preservar exatamente o adicional e o preço aplicado no momento da venda. Dessa forma, alterações futuras no cadastro de Extras não afetam pedidos antigos.

## Orders → Payment	Referencing (orderId)	
O pagamento possui ciclo de vida e informações próprias, como método, status, valor e identificador da transação. Mantê-lo em uma coleção separada permite atualizar o status do pagamento sem alterar diretamente o documento do pedido. O orderId estabelece a relação entre o pagamento e o pedido correspondente.


# 4- Relacionamentos e Cardinalidade
<img width="1080" height="642" alt="diagram" src="https://github.com/user-attachments/assets/3c11ef29-4687-42bf-83b2-c969df85ac63" />



## Uso de Inteligência Artificial (Entrega 3)

Foi utilizado gemni flash 3.8 para analisar nossa estrutura do banco de dados previamente definida, comparar com os requisitos funcionais, não funcionais e regras de negócio. Após o cruzamento de dados, o próprio gemni gerou o diagrama do banco de dados no formato dbml.