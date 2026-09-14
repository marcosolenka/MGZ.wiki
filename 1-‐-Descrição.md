# Documentação do Projeto: MGZ

---
## Video de Apresentação: https://www.youtube.com/watch?v=MqLZBtq6AFY
## 1. Visão Geral do Projeto

O **MGZ** é uma solução interativa voltada para a digitalização e agilidade no processo de atendimento e pedidos. Inspirado na experiência fluida e intuitiva dos totens de *fast-food*, o sistema permite que o próprio cliente visualize o catálogo completo de produtos, personalize opções de sabores e complementos, gerencie seu carrinho e finalize o pedido de forma autônoma.

## 2. Motivação e Objetivos

### 2.1. Problemas Identificados

* **Filas e Tempo de Espera:** Em horários de pico, filas no balcão geram lentidão e potencial desistência de clientes.
* **Erros de Comunicação:** Pedidos de sorvetes envolvem muitas variáveis (sabores da massa, coberturas, tipo de produto). Pedidos anotados manualmente sofrem com erros de entrega.
* **Sobrecarga de Atendentes:** Funcionários dividem a atenção entre explicar o cardápio, registrar pedidos e montar os produtos.

### 2.2. Objetivos da Solução

* **Agilizar o Atendimento:** Reduzir o tempo médio de realização do pedido.
* **Eliminar Erros de Montagem:** Apresentação visual e detalhada de cada sabor, tamanho e adicional selecionado pelo cliente.
* **Melhorar a Experiência do Cliente:** Interface interativa, responsiva e com fotos atrativas que valorizam os produtos.
* **Otimização Operacional:** Direcionamento imediato da comanda detalhada para a linha de produção na cozinha/balcão.

---

## 3. Escopo do Sistema

### 3.1. O que está no escopo (In-Scope)

* Interface visual otimizada para telas sensíveis ao toque (*touchscreen* vertical/totem).
* Navegação por categorias:

  * Sorvetes
  * Milkshakes
  * Bebidas
  * Açaí
  * Etc.
* Seleção de sabores, coberturas e adicionais por item.
* Carrinho de compras interativo:

  * Adição de produtos
  * Edição de quantidade
  * Exclusão de itens
  * Resumo de valores e itens
* Tela de confirmação e finalização do pedido.
* Geração e exibição da senha de retirada.
* Integração para impressão:

  * Senha do cliente
  * Comanda da cozinha
* Painel/Módulo do Administrador para cadastro e gerenciamento de:

  * Produtos
  * Categorias
  * Sabores

### 3.2. O que está fora do escopo neste momento (Out-of-Scope)

* Processamento de pagamento eletrônico (TEF, cartão de crédito/débito, PIX integrado no totem).
* Módulo de delivery externo ou aplicativo para celular.
* Painel para chamada de senha.

---

## 4. Requisitos do Sistema

### 4.1. Requisitos Funcionais (RF)

#### Módulo Cliente (Totem de Autoatendimento)

| ID       | Nome                                 | Descrição                                                                                                                                     |
| -------- | ------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------- |
| **RF01** | **Autenticação Administrativa**           | O sistema deve permitir que o administrador realize login mediante usuário e senha criptografada para acessar o painel de gerenciamento do cardápio e produtos.                            |
| **RF02** | **Catálogo de Categorias**           | O sistema deve exibir as categorias de produtos em uma lista lateral, apresentadas por meio de cards para seleção.                            |
| **RF03** | **Listagem de Produtos**             | O sistema deve listar os produtos pertencentes a uma categoria selecionada, contendo imagem ilustrativa, título, descrição e preço base.      |
| **RF04** | **Gerenciamento do Carrinho**        | O sistema deve permitir adicionar produtos ao carrinho, alterar quantidades, visualizar subtotal e remover itens individuais.                 |
| **RF05** | **Limpeza / Cancelamento do Pedido** | O cliente deve ter a opção de cancelar o pedido em andamento ou limpar o carrinho a qualquer momento antes da confirmação.                    |
| **RF06** | **Revisão e Confirmação de Pedido**  | O sistema deve apresentar uma tela de resumo do pedido com todos os itens, sabores escolhidos, quantidades e valor total antes do fechamento. |
| **RF07** | **Geração de Senha de Atendimento**  | Ao confirmar o pedido, o sistema deve gerar um número sequencial e único de senha para acompanhamento.    
| **RF08** | **Impressão (Cliente)**            | Impressão automática de cupom térmico contendo: Número da Senha, Itens do Pedido, Data/Hora e Instruções de Retirada/Pagamento no balcão.                    |
| **RF09** | **Impressão (Cozinha/Produção)**   | Impressão automática da comanda de produção na área de montagem contendo a descrição minuciosa dos sabores e complementos para preparo imediato.                                     |

#### Módulo Administrativo (Gestão de Produtos e Cardápio)

| ID       | Nome                                        | Descrição                                                                                                                                    |
| -------- | ------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| **RF10** | **Cadastro de Produtos**                    | O administrador deve poder cadastrar novos produtos informando: nome, descrição, categoria, preço base e imagem ilustrativa.                 |
| **RF11** | **Edição e Atualização de Produtos**        | O administrador deve poder alterar informações de produtos existentes (preço, nome, descrição, imagem e categoria).                          |
| **RF12** | **Controle de Disponibilidade / Estoque**   | O administrador deve poder marcar produtos ou sabores específicos como "Disponível" ou "Indisponível", refletindo instantaneamente no totem. |
| **RF13** | **Exclusão de Produtos**       | Permite ao administrador remover permanentemente um produto do sistema caso ele nunca tenha sido registrado em um pedido.                                                        |
| **RF14** | **Inativação de Produtos**       | Permite ao administrador ocultar temporariamente um produto do catálogo do totem preservando seu histórico.                                                        |
| **RF15** | **Gerenciamento de Sabores e Complementos** | O administrador deve poder cadastrar, editar e remover opções de sabores de massa, coberturas e adicionais vinculados aos produtos.          |
| **RF16** | **Gerenciamento de Categorias**             | O administrador deve poder criar, ordenar, editar e desativar categorias de produtos exibidas no menu principal.                             |

---

### 4.2. Requisitos Não Funcionais (RNF)

| ID        | Categoria                          | Descrição                                                                                                                                                    |
| --------- | ---------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |            
| **RNF01** | **Usabilidade (Touchscreen)**      | Interface projetada para toque com áreas de clique (*touch targets*), tipografia legível a 1 metro de distância e alto contraste.         |

### 4.3 Regras de Negócio

| ID        | Categoria                          | Descrição                                                                                                                                                    |
| --------- | ---------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |            
| **RN01** | **Timeout de Inatividade**      | Se o totem ficar inativo por 60 segundos com o carrinho aberto, deve exibir um aviso de 15 segundos e reiniciar para a tela inicial caso não haja interação.         |

## 5. Tecnologias

As tecnologias utilizadas no desenvolvimento do sistema foram escolhidas considerando os requisitos do projeto, a necessidade de uma aplicação leve e responsiva e a facilidade de manutenção.

### 5.1. Backend — PHP com Miniframework

O **PHP** será utilizado no desenvolvimento do backend, utilizando o **miniframework** da disciplina. 

A escolha do PHP se justifica por:

* **Simplicidade:** permite desenvolver APIs e regras de negócio de forma direta, utilizando uma linguagem amplamente conhecida.
* **Facilidade de hospedagem:** possui ampla compatibilidade com servidores web e ambientes Linux.
* **Integração com banco de dados:** oferece suporte consolidado para integração com MySQL.

### 5.2. Frontend — React

O **React** será utilizado no desenvolvimento da interface do totem de autoatendimento.

A escolha do React se justifica por:

* **Interface dinâmica:** permite atualizar partes da tela sem a necessidade de recarregar toda a página.
* **Componentização:** possibilita dividir a aplicação em componentes reutilizáveis, facilitando o desenvolvimento e a manutenção.
* **Boa experiência para touchscreen:** permite construir interfaces responsivas e adaptadas para telas verticais de totens.
* **Ecossistema consolidado:** possui ampla documentação, comunidade e disponibilidade de bibliotecas.
* **Facilidade de integração:** pode consumir facilmente APIs REST disponibilizadas pelo backend em PHP.

### 5.3. Banco de Dados — MySQL

O **MySQL** será utilizado como sistema gerenciador de banco de dados da aplicação.

A escolha do MySQL se justifica por:

* **Confiabilidade:** é um sistema de banco de dados amplamente utilizado em aplicações comerciais.
* **Bom desempenho:** atende adequadamente ao volume de dados esperado para o sistema.
* **Facilidade de utilização:** possui ferramentas e documentação amplamente disponíveis.
* **Integração com PHP:** possui excelente compatibilidade com o backend escolhido.
* **Modelo relacional:** permite organizar de forma estruturada as informações.
* **Baixo custo:** é uma solução adequada para o projeto sem a necessidade de licenciamento comercial.

## 6. Contribuidores

O desenvolvimento do projeto será realizado pelos seguintes Mantenedores:

* **Emilly Zatti**
* **Gabriel Campos Manzole**
* **Marcos Vinicius Olenka de Macedo**

---


