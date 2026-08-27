# Documentação do Projeto: Totem de Autoatendimento para Sorveteria

---

## 1. Visão Geral do Projeto

O **MGZ** é uma solução interativa voltada para a digitalização e agilidade no processo de atendimento e pedidos. Inspirado na experiência fluida e intuitiva dos totens de redes de *fast-food*, o sistema permite que o próprio cliente visualize o catálogo completo de produtos, personalize opções de sabores e complementos, gerencie seu carrinho e finalize o pedido de forma autônoma.

> **Nota de Escopo:** Neste modelo, o totem **não realiza processamento de pagamentos**. O fluxo concentra-se no registro, personalização e transmissão do pedido, emitindo o comprovante/senha para o cliente e a comanda de produção para a equipe da cozinha/balcão.

---

## 2. Motivação e Objetivos

### 2.1. Problemas Identificados
* **Filas e Tempo de Espera:** Em horários de pico, filas no balcão geram lentidão e potencial desistência de clientes.
* **Erros de Comunicação:** Pedidos de sorvetes envolvem muitas variáveis (sabores da massa, coberturas, tipo de produto). Pedidos anotados manualmente sofrem com erros de entrega.
* **Sobrecarga de Atendentes:** Funcionários dividem a atenção entre explicar o cardápio, registrar pedidos e montar os produtos.

### 2.2. Objetivos da Solução
* **Agilizar o Atendimento:** Reduzir o tempo médio de realização do pedido por
* **Eliminar Erros de Montagem:** Apresentação visual e detalhada de cada sabor, tamanho e adicional selecionado pelo cliente.
* **Melhorar a Experiência do Cliente:** Interface interativa, responsiva e com fotos atrativas que valorizam os produtos.
* **Otimização Operacional:** Direcionamento imediato da comanda detalhada para a linha de produção na cozinha/balcão.

---

## 3. Escopo do Sistema

### 3.1. O que está no escopo (In-Scope)
* Interface visual otimizada para telas sensíveis ao toque (*touchscreen* vertical/totem).
* Navegação por categorias (Sorvetes, Milkshakes, Bebidas, Açaí, etc.).
* Seleção de sabores, coberturas e adicionais por item.
* Carrinho de compras interativo (adição, edição de quantidade, exclusão e resumo de valores/itens).
* Tela de confirmação e finalização do pedido.
* Geração e exibição da senha de retirada.
* Integração para impressão da senha do cliente e da comanda da cozinha.
* Painel/Módulo do Administrador para cadastro e gerenciamento de produtos, categorias e sabores.

### 3.2. O que está fora do escopo neste momento (Out-of-Scope)
* Processamento de pagamento eletrônico (TEF, cartão de crédito/débito, PIX integrado no totem).
* Módulo de delivery externo ou aplicativo para celular.
* Painel para chamada de senha.

---

## 4. Requisitos do Sistema

### 4.1. Requisitos Funcionais (RF)

#### Módulo Cliente (Totem de Autoatendimento)
| ID | Nome | Descrição |
| :--- | :--- | :--- |
| **RF01** | **Catálogo de Categorias** | O sistema deve exibir as categorias de produtos de forma visual e de fácil navegação (ex: Sorvetes, Açaís, Milkshakes, Bebidas...). |
| **RF02** | **Listagem de Produtos** | O sistema deve listar os produtos pertencentes a uma categoria selecionada, contendo imagem ilustrativa, título, descrição e preço base. |
| **RF03** | **Gerenciamento do Carrinho** | O sistema deve permitir adicionar produtos ao carrinho, alterar quantidades, visualizar subtotal e remover itens individuais. |
| **RF04** | **Limpeza / Cancelamento do Pedido** | O cliente deve ter a opção de cancelar o pedido em andamento ou limpar o carrinho a qualquer momento antes da confirmação. |
| **RF05** | **Revisão e Confirmação de Pedido** | O sistema deve apresentar uma tela de resumo do pedido com todos os itens, sabores escolhidos, quantidades e valor total antes do fechamento. |
| **RF06** | **Geração de Senha de Atendimento** | Ao confirmar o pedido, o sistema deve gerar um número sequencial e único de senha para acompanhamento. |

#### Módulo Administrativo (Gestão de Produtos e Cardápio)
| ID | Nome | Descrição |
| :--- | :--- | :--- |
| **RF09** | **Cadastro de Produtos** | O administrador deve poder cadastrar novos produtos informando: nome, descrição, categoria, preço base e imagem ilustrativa |
| **RF10** | **Edição e Atualização de Produtos** | O administrador deve poder alterar informações de produtos existentes (preço, nome, descrição, imagem e categoria). |
| **RF11** | **Controle de Disponibilidade / Estoque** | O administrador deve poder marcar produtos ou sabores específicos como "Disponível" ou "Esgotado/Indisponível", refletindo instantaneamente no totem. |
| **RF12** | **Exclusão / Inativação de Produtos** | O administrador deve poder inativar ou excluir produtos do cardápio visível no totem. |
| **RF13** | **Gerenciamento de Sabores e Complementos** | O administrador deve poder cadastrar, editar e remover opções de sabores de massa, coberturas e adicionais vinculados aos produtos. |
| **RF14** | **Gerenciamento de Categorias** | O administrador deve poder criar, ordenar, editar e desativar categorias de produtos exibidas no menu principal. |

---

### 4.2. Requisitos Não Funcionais (RNF)

| ID | Categoria | Descrição |
| :--- | :--- | :--- |
| **RNF01** | **Impressão (Cliente)** | Impressão automática de cupom térmico contendo: Número da Senha, Itens do Pedido, Data/Hora e Instruções de Retirada/Pagamento no balcão. |
| **RNF02** | **Impressão (Cozinha/Produção)** | Impressão automática da comanda de produção na área de montagem contendo a descrição minuciosa dos sabores e complementos para preparo imediato. |
| **RNF03** | **Usabilidade (Touchscreen)** | Interface projetada para toque com áreas de clique (*touch targets*) mínimas de 48x48px, tipografia legível a 1 metro de distância e alto contraste. |
| **RNF04** | **Tempo de Resposta** | Transições de tela e respostas ao toque inferiores a 100ms para evitar toques duplicados acidentais. |
| **RNF05** | **Timeout de Inatividade** | Se o totem ficar inativo por 60 segundos com o carrinho aberto, deve exibir um aviso de 15 segundos e reiniciar para a tela inicial caso não haja interação. |
| **RNF06** | **Disponibilidade / Modo Offline** | O catálogo local deve continuar funcional mesmo em oscilações momentâneas de rede interna. |

---