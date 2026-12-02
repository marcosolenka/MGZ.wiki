# Documentação do Projeto: MGZ

---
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

* Processamento de pagamento eletrônico (TEF, cartão de crédito/débito, PIX integrado no totem).

### 3.2. O que está fora do escopo neste momento (Out-of-Scope)

* Módulo de delivery externo ou aplicativo para celular.
* Painel para chamada de senha.

---

## 4. Requisitos do Sistema

### 4.1. Requisitos Funcionais (RF)

#### Módulo Cliente (Totem de Autoatendimento)

| ID       | Nome                                 | Descrição                                                                                                                                     |
| -------- | ------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------- |
| **RF01** | **Catálogo de Categorias**           | O sistema deve exibir as categorias de produtos em uma lista lateral, apresentadas por meio de cards para seleção.                            |
| **RF02** | **Listagem de Produtos**             | O sistema deve listar os produtos pertencentes a uma categoria selecionada, contendo imagem ilustrativa, título, descrição e preço base.      |
| **RF03** | **Personalização de Produtos**             | O sistema deve permitir a seleção, caso exista para aquele produto, de tamanhos, extras e sabores personalizados.      |
| **RF04** | **Gerenciamento do Carrinho**        | O sistema deve permitir adicionar produtos ao carrinho, alterar quantidades, visualizar subtotal e remover itens individuais.                 |
| **RF05** | **Limpeza / Cancelamento do Pedido** | O cliente deve ter a opção de cancelar o pedido em andamento ou limpar o carrinho a qualquer momento antes da confirmação.                    |
| **RF06** | **Revisão e Confirmação de Pedido**  | O sistema deve apresentar uma tela de resumo do pedido com todos os itens, sabores escolhidos, quantidades e valor total antes do fechamento. |
| **RF07** | **Seleção e Processamento de Pagamento**  | O sistema deve permitir ao cliente escolher a forma de pagamento (Cartão de Débito, Crédito ou PIX via QR Code dinâmico, dinheiro) e processar a transação financeira integrada antes da emissão da senha. Caso seja pago em dinheiro, informar para dirigir-se ao balcão para efetuar o pagamento, onde o caixa confirma o pagamento no sistema pela senha gerada anteriormente. |
| **RF08** | **Geração de Senha de Atendimento**  | Ao confirmar o pedido, o sistema deve gerar um número sequencial e único de senha para acompanhamento.    
| **RF09** | **Impressão (Cliente)**            | Impressão automática de cupom térmico contendo: Número da Senha, Itens do Pedido, Data/Hora, Comprovante de Pagamento (quando pago via Cartão/PIX) ou Instruções para Pagamento no Caixa (quando em dinheiro) e Orientações de Retirada.      |
| **RF10** | **Impressão (Cozinha/Produção)**   | Impressão automática da comanda de produção na área de montagem contendo a descrição minuciosa dos sabores e complementos para preparo imediato.  Em pedidos com pagamento em dinheiro, a comanda impressa deve conter destaque visual 'AGUARDANDO PAGAMENTO NO CAIXA', até que o caixa confirme o pagamento no sistema.                                   |

#### Módulo Administrativo (Gestão de Produtos e Cardápio)

| ID       | Nome                                        | Descrição                                                                                                                                    |
| -------- | ------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| **RF11** | **Autenticação e Controle de Acesso por Perfil**           | O sistema deve autenticar usuários mediante login e senha criptografada, diferenciando as permissões conforme o perfil (admin ou totem): contas admin acessam o painel administrativo completo, enquanto contas totem ficam restritas às funcionalidades e endpoints do terminal de autoatendimento.  |
| **RF12** | **Cadastro de Produtos**                    | O administrador deve poder cadastrar novos produtos informando: nome, descrição, tamanho, categoria, preço base e imagem ilustrativa.                 |
| **RF13** | **Edição e Atualização de Produtos**        | O administrador deve poder alterar informações de produtos existentes (preço, nome, descrição, tamanho, imagem e categoria).                          |
| **RF14** | **Controle de Disponibilidade / Estoque**   | O administrador deve poder marcar produtos ou sabores específicos como "Disponível" ou "Indisponível", aparecendo como esgotado no totem e bloqueando temporariamente a seleção dele. |
| **RF15** | **Exclusão de Produtos**       | Permite ao administrador remover permanentemente um produto do sistema caso ele nunca tenha sido registrado em um pedido.                                                        |
| **RF16** | **Inativação de Produtos**       | Permite ao administrador remover o produto do catálogo do totem preservando seu histórico.                                                        |
| **RF17** | **Gerenciamento de Sabores e Complementos** | O administrador deve poder cadastrar, editar e remover opções de sabores de massa, tamanhos,  coberturas e adicionais vinculados aos produtos.          |
| **RF18** | **Gerenciamento de Categorias**             | O administrador deve poder criar, ordenar, editar e desativar categorias de produtos exibidas no menu principal.                             |
| **RF19** | **Visualização de dashboards**             | O sistema deve exibir ao administrador um painel (dashboard) com indicadores de [ex: vendas, acessos, chamados abertos], permitindo a filtragem por período.    |
| **RF20** | **Geração de relatórios**             | O administrador deve poder gerar e exportar relatórios detalhados sobre [ex: movimentações financeiras, desempenho] nos formatos PDF e CSV, com filtro por data.    |

---

### 4.2. Requisitos Não Funcionais (RNF)

| ID        | Nome                          | Descrição                                                                                                                                                    |
| --------- | ---------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |            
| **RNF01** | **Usabilidade (Touchscreen)**      | Interface projetada para toque com áreas de clique (*touch targets*), tipografia legível a 1 metro de distância e alto contraste.         |
| **RNF02** | **Tempo de Resposta**      | As requisições entre o frontend React e a API PHP devem responder em menos de 2 segundos para não dar sensação de travamento no touch.         |
| **RNF03** | **Segurança**      | Isolamento do frontend (modo Kiosk) para impedir que o cliente acesse atalhos do sistema operacional ou feche o navegador do totem.         |

### 4.3. Regras de Negócio

| ID        | Categoria                          | Descrição                                                                                                                                                    |
| --------- | ---------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |            
| **RN01** | **Timeout de Inatividade**      | Caso não ocorra nenhuma interação na tela por 60 segundos durante qualquer etapa da navegação, personalização ou pagamento, o sistema deve exibir uma contagem regressiva de 15 segundos ('Ainda está aí?'). Caso expire, o carrinho deve ser limpo e o sistema deve retornar à tela inicial do totem sem encerrar a sessão autenticada do usuário totem.         |
| **RN02** | **Esgotamento Concorrente de Estoque**      | Se algum item for inativado durante o pedido em que o cliente já tenha selecionado, ao confirmar os itens no carrinho, deve exibir um alerta destacando o item esgotado, removê-lo (ou zerar sua quantidade) no carrinho e permitir que o cliente escolha um substituto ou prossiga com os itens restantes. |
| **RNF03** | **Falta de Cupom Cliente**      | Em caso de falta de cupom na impressora do cliente, o sistema deve exibir uma mensagem que está sem bobina e pedir para o cliente dirigir-se ao caixa.        |
| **RNF04** | **Falta de Cupom Cozinha**      | Se o pedido já tiver sido pago e a impressora da cozinha falhar/ficar sem papel, o cupom impresso do cliente deve conter um alerta explícito solicitando a entrega do cupom diretamente ao atendente para preparo manual.        |
| **RNF05** | **Validação de perfil**      | Backend PHP deve validar o perfil (role) do usuário autenticado em todas as rotas da API, impedindo que uma sessão totem acesse endpoints administrativos.   |

## 5. Tecnologias

As tecnologias utilizadas no desenvolvimento do sistema foram escolhidas considerando os requisitos do projeto, a necessidade de uma aplicação leve e responsiva e a facilidade de manutenção.

### 5.1. Backend — PHP com Miniframework

O **PHP** será utilizado no desenvolvimento do backend, utilizando o **miniframework** da disciplina. 

A escolha do PHP se justifica por:

* **Simplicidade:** permite desenvolver APIs e regras de negócio de forma direta, utilizando uma linguagem amplamente conhecida.
* **Facilidade de hospedagem:** possui ampla compatibilidade com servidores web e ambientes Linux.
* **Integração com banco de dados:** oferece suporte consolidado para integração com MongoDB.

### 5.2. Frontend — React

O **React** será utilizado no desenvolvimento da interface do totem de autoatendimento.

A escolha do React se justifica por:

* **Interface dinâmica:** permite atualizar partes da tela sem a necessidade de recarregar toda a página.
* **Componentização:** possibilita dividir a aplicação em componentes reutilizáveis, facilitando o desenvolvimento e a manutenção.
* **Boa experiência para touchscreen:** permite construir interfaces responsivas e adaptadas para telas verticais de totens.
* **Ecossistema consolidado:** possui ampla documentação, comunidade e disponibilidade de bibliotecas.
* **Facilidade de integração:** pode consumir facilmente APIs REST disponibilizadas pelo backend em PHP.

### 5.3. Banco de Dados — MongoDB

O **MongoDB** será utilizado como sistema gerenciador de banco de dados NoSQL da aplicação.

A escolha do MongoDB se justifica por:

* **Modelo Orientado a Documentos (Flexibilidade de Esquema):** permite armazenar pedidos, produtos, sabores e adicionais em formato BSON/JSON de forma flexível e aninhada, ideal para a estrutura dinâmica de montagem de sorvetes e complementos.
* **Agilidade no Desenvolvimento:** dispensa migrações de esquema complexas sempre que novos tipos de adicionais ou variações de produtos precisarem ser incorporados ao cardápio.
* **Alto Desempenho em Escrita e Leitura:** oferece excelente rendimento na persistência concorrente de pedidos e na recuperação rápida do catálogo de produtos para o totem.
* **Integração Consolidada com PHP:** dispõe de extensão oficial e bibliotecas modernas para PHP, possibilitando consultas e manipulação direta de documentos de forma nativa.
* **Histórico Imutável de Pedidos:** permite registar o instantâneo (*snapshot*) completo do pedido realizado (com nomes de sabores, preços vigentes e adicionais aplicados no momento) como um documento independente, evitando que futuras alterações no cardápio quebrem o histórico de vendas.
* **Baixo Custo Operacional:** possui versão *Community Edition* gratuita e de código aberto, adequada ao escopo academico e comercial do projeto.

## 6. Contribuidores

O desenvolvimento do projeto será realizado pelos seguintes Mantenedores:

* **Emilly Zatti**
* **Gabriel Campos Manzole**
* **Marcos Vinicius Olenka de Macedo**

## 7. Uso de Inteligência Artificial

Foi utilizado gemni 4 neon para correção e validação final do documento.

---


