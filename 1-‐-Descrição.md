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

* Busca textual rápida de produtos e itens (por nome, descrição, categoria, sabor ou adicional) com suporte a motor de busca dedicado (Elasticsearch) e aceleração de leitura do catálogo via cache em memória (Redis).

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
  * Comanda da cozinha (opcional quando utilizada a Tela da Cozinha/KDS)

* Tela da Cozinha (KDS — tablet ou monitor de produção) opcional, como alternativa ou complemento à impressão do ticket da cozinha, com exibição em tempo real dos pedidos pagos (`Em Preparo`), detalhamento de itens/sabores/adicionais, tempo de espera e marcação de pedido pronto.

* Painel de Chamada de Senhas (TV/monitor de retirada) com exibição de pedidos em preparo, prontos para retirada e alerta sonoro.

* Painel/Módulo do Caixa (Balcão) para:
  * Consulta de pedidos aguardando pagamento em dinheiro (por senha)
  * Confirmação ou cancelamento de pagamentos em dinheiro
  * Consulta de CPF informado pelo cliente (para emissão de Nota Paraná/NFC-e no caixa)
  * Reimpressão de cupom do cliente ou comanda da cozinha
  * Controle de status de preparo, chamada e baixa (entrega) de senhas (via leitor de código de barras ou acionamento manual) 

* Painel/Módulo do Administrador para cadastro e gerenciamento de:
  * Produtos
  * Categorias
  * Sabores
  * Dashboards e relatórios do sistema

* Painel/Módulo Root (Configuração e Implantação) para:
  * Personalização da identidade visual e sonora do estabelecimento (nome, logotipo, tamanho de exibição da logo na tela inicial, frase de   boas-vindas do totem e áudio personalizado de alerta sonoro com limite configurável de upload)    
  * Configuração das credenciais e parâmetros da API de pagamento (TEF/maquininha e PIX)
  * Cadastro de agentes locais de impressão (CUPS), roteamento dinâmico de destinos (cliente, cozinha e caixa), monitoramento de status e teste de impressão.
  * Parâmetros operacionais (tempos de timeout, CPF na nota, modo de operação da cozinha — Impressora Térmica, Tela KDS ou Híbrido — e chaves API Key dos terminais)
  * Visualização de logs técnicos de integração e gestão de administradores
  * Geração e download manual de backup do banco de dados 

* Processamento de pagamento eletrônico (TEF, cartão de crédito/débito, PIX integrado no totem).

### 3.2. O que está fora do escopo neste momento (Out-of-Scope)

* Módulo de delivery externo ou aplicativo para celular.
* Emissão de documentos fiscais eletrônicos (NFC-e / Cupom Fiscal).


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
| **RF05** | **Limpeza / Cancelamento do Pedido** | O cliente deve ter a opção de cancelar o pedido em andamento ou limpar o carrinho a qualquer momento antes da confirmação.  |
| **RF06** | **Revisão e Confirmação de Pedido**  | O sistema deve apresentar uma tela de resumo do pedido com todos os itens, sabores escolhidos, quantidades e valor total antes do fechamento. |
| **RF07** | **Informação Opcional de CPF** | Antes da etapa de pagamento, o sistema deve oferecer ao cliente a opção de informar seu CPF (para inclusão no comprovante/nota fiscal) ou prosseguir sem informá-lo, validando o formato e os dígitos verificadores caso preenchido. |
| **RF08** | **Seleção e Processamento de Pagamento**  | O sistema deve permitir ao cliente escolher a forma de pagamento (Cartão de Débito, Crédito ou PIX via QR Code dinâmico, dinheiro) e processar a transação financeira integrada antes da emissão da senha. Caso seja pago em dinheiro, o pedido é registrado com pagamento pendente e o sistema informa ao cliente para dirigir-se ao balcão, onde o operador de caixa confirma o pagamento pela senha gerada. |
| **RF09** | **Geração de Senha de Atendimento**  | Ao confirmar o pedido, o sistema deve gerar um número sequencial e único de senha para acompanhamento, de 1 até 999999, com reinício diário da sequência.   |
| **RF10** | **Impressão (Cliente)** | Impressão automática de cupom térmico contendo: Número da Senha, CPF mascarado ou informado (quando solicitado), Itens do Pedido, Data/Hora, Comprovante de Pagamento (quando pago via Cartão/PIX) ou Instruções para Pagamento no Caixa (quando em dinheiro) e Orientações de Retirada.      |
| **RF11** | **Impressão (Cozinha/Produção)**   | Quando o estabelecimento operar com impressora térmica para a cozinha (modo `Impressora Térmica` ou `Híbrido`), realiza a impressão automática da comanda de produção na área de montagem contendo a descrição minuciosa dos sabores e complementos para preparo imediato, além de um código de barras identificador do pedido para leitura rápida na conclusão do preparo. Em pedidos com pagamento em dinheiro, a comanda só será impressa após confirmação do pagamento pelo caixa. Caso o estabelecimento opte exclusivamente pela Tela da Cozinha (KDS), a impressão física da comanda é dispensada e o pedido é exibido automaticamente na tela.  |

#### Módulo Administrativo (Gestão de Produtos e Cardápio)

| ID       | Nome                                        | Descrição                                                                                                                                    |
| -------- | ------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| **RF12** | **Autenticação e Controle de Acesso por Perfil**  | O sistema deve autenticar usuários mediante login e senha criptografada, diferenciando as permissões conforme o perfil (`admin`, `root` ou `caixa`): contas `admin` fazem a gestão comercial/operacional (cardápio, usuários admin/caixa, dashboards e relatórios). Contas `caixa` fazem atendimento de balcão (pagamentos em dinheiro, chamada/entrega de senhas e reimpressões). Contas `root` têm acesso total, incluindo o Módulo Root (configurações técnicas, integrações e identidade visual).  |
| **RF13** | **Cadastro de Produtos**                    | O administrador deve poder cadastrar novos produtos informando: nome, descrição, tamanho, categoria, preço base e imagem ilustrativa.                 |
| **RF14** | **Edição e Atualização de Produtos**        | O administrador deve poder alterar informações de produtos existentes (preço, nome, descrição, tamanho, imagem e categoria).                          |
| **RF15** | **Controle de Disponibilidade / Estoque**   | O administrador deve poder marcar produtos ou sabores específicos como "Disponível" ou "Indisponível", aparecendo como esgotado no totem e bloqueando temporariamente a seleção dele. |
| **RF16** | **Exclusão de Produtos**       | Permite ao administrador remover permanentemente um produto do sistema caso ele nunca tenha sido registrado em um pedido.                                                        |
| **RF17** | **Inativação de Produtos**       | Permite ao administrador remover o produto do catálogo do totem preservando seu histórico.                                                        |
| **RF18** | **Gerenciamento de Sabores e Complementos** | O administrador deve poder cadastrar, editar e remover opções de sabores de massa, tamanhos,  coberturas e adicionais vinculados aos produtos.          |
| **RF19** | **Gerenciamento de Categorias**             | O administrador deve poder criar, ordenar, editar e desativar categorias de produtos exibidas no menu principal.                             |
| **RF20** | **Visualização de dashboards** | O sistema deve exibir ao administrador um painel (dashboard) com indicadores de vendas, faturamento, produtos/sabores mais vendidos e métodos de pagamento, permitindo a filtragem por período. | 
| **RF21** | **Geração de relatórios**             | O administrador deve poder gerar e exportar relatórios detalhados sobre faturamento, histórico de pedidos e desempenho de produtos nos formatos PDF e CSV, com filtro por data.    |
| **RF22** | **Gerenciamento de Usuários** | O administrador deve poder cadastrar, editar e inativar usuários do sistema(`admin` e `caixa`), definindo seu perfil de acesso, sem poder visualizar, editar ou excluir contas root. |


---

#### Módulo Caixa (Atendimento de Balcão)
  
| ID | Nome | Descrição |
| --- | --- | --- |      
| **RF23** | **Consulta de Pedidos Pendentes** | O funcionário do caixa deve poder visualizar a lista de pedidos com pagamento em dinheiro pendente e buscá-los pelo número da senha, exibindo os itens e o valor total a cobrar. |
| **RF24** | **Confirmação de Pagamento em Dinheiro** | O funcionário do caixa deve poder confirmar o recebimento do pagamento em dinheiro no sistema, alterando o status do pagamento para efetuado (com registro de data e hora) e liberando o pedido para preparo na cozinha. |
| **RF25** | **Cancelamento de Pedido Pendente** | O funcionário do caixa deve poder cancelar um pedido com pagamento em dinheiro pendente caso o cliente desista da compra ou não compareça ao balcão. | 
| **RF26** | **Chamada de Senha e Controle de Entrega** | O funcionário do caixa/balcão deve poder avançar o status de pedidos pagos (`Em Preparo` → `Pronto` → `Entregue`) e acionar a chamada no painel de retirada por meio da leitura do código de barras da comanda da cozinha (quando impressa), mantendo o acionamento manual (por clique ou digitação da senha) como contingência em caso de falha do leitor ou uso de Tela da Cozinha (KDS), além de refletir em tempo real os pedidos já marcados como `Pronto` pela cozinha, rechamar senhas e visualizar o CPF informado (quando houver) para emissão da nota fiscal no caixa. |
| **RF27** | **Reimpressão de Cupom/Comanda para pedidos pagos** | O funcionário do caixa deve poder efetuar a reimpressão de comandas tanto do cliente quanto da cozinha. | 

#### Módulo Painel de Senhas (Tela de Retirada) 
  
| ID | Nome | Descrição |
| --- | --- | --- |
| **RF28** | **Exibição de Senhas em Tempo Real** | O sistema deve disponibilizar uma tela dedicada em modo exibição (TV/monitor) listando as senhas dos pedidos `Em Preparo` e `Prontos para Retirada`, exibindo em destaque a última senha chamada acompanhada de alerta sonoro. |
| **RF29** | **Atualização Automática do Painel** | O painel de senhas deve atualizar automaticamente o status dos pedidos a partir do servidor da aplicação (em rede local ou remoto, via polling periódico ou comunicação em tempo real), sem necessidade de login humano no uso diário, operando mediante terminal previamente autorizado. |

#### Módulo Root (Configuração Técnica e Implantação)
    
| ID | Nome | Descrição |
| --- | --- | --- |      
| **RF30** | **Personalização de Identidade Visual e Tela Inicial** | O usuário `root` deve poder configurar o nome do estabelecimento exibido no sistema, fazer upload/alteração e restauração do logotipo (exibido no totem, painel de senhas e cabeçalhos), personalizar a frase inicial (slogan de boas-vindas) do totem e definir o tamanho de exibição do logotipo na tela inicial do totem (por opções predefinidas ou valor personalizado em pixels). |
| **RF31** | **Configuração de API de Pagamentos (TEF/PIX)** | O usuário `root` deve poder cadastrar e atualizar os dados de integração da maquininha de cartão (TEF) e PIX (endpoint da API, chaves/tokens de acesso, ambiente de produção/homologação e meios de pagamento habilitados), com teste de conexão.|
| **RF32** | **Configuração de Impressoras Térmicas** | O usuário `root` deve poder cadastrar e gerenciar os agentes locais de impressão (identificados por `agentId` e `API Key`), visualizar as filas de impressão local (CUPS no Linux / Print Spooler no Windows) reportadas automaticamente por cada terminal via *heartbeat*, acompanhar o status em tempo real (`Online`, `Offline` ou `Sem Bobina`), configurar a largura do papel e disparar impressões de teste. |
| **RF33** | **Parâmetros Operacionais e Chaves de Terminais** | O usuário `root` deve poder ajustar parâmetros globais do sistema (tempo de timeout da `RN01`, tempo de exibição no painel da `RN08`, habilitação do CPF na nota e modo de operação da comanda da cozinha: `Impressora Térmica`, `Tela da Cozinha (KDS)` ou `Híbrido`), cadastrar, ativar/parear, rotacionar e revogar credenciais de acesso (chaves/tokens de terminal) separadas por escopo (`totem`, `painel_senhas`, `kds`), além de configurar opcionalmente restrições de acesso por faixa de IP/rede.|                                                                                                                                           
| **RF34** | **Logs de Integração e Diagnóstico** | O usuário `root` deve poder consultar logs técnicos de falhas de comunicação com o TEF/PIX e com as impressoras térmicas para suporte e manutenção. |
| **RF35** | **Roteamento de Destinos de Impressão** | O usuário `root` deve poder mapear cada finalidade de impressão do sistema (**Cupom do Cliente**, **Comanda de Preparo/Cozinha** e **Reimpressão do Caixa**) para qualquer agente local e fila de impressão local (CUPS no Linux / Print Spooler no Windows) ativa, permitindo direcionar múltiplas finalidades para o mesmo computador e a mesma impressora física. O mapeamento da finalidade **Comanda de Preparo/Cozinha** é opcional quando o estabelecimento estiver configurado para operar exclusivamente com a Tela da Cozinha (KDS). |
| **RF36** | **Backup Manual do Banco de Dados** | O usuário `root` deve poder gerar sob demanda e realizar o download de um arquivo compactado de backup completo do banco de dados MongoDB diretamente pelo painel, com registro da operação no log de auditoria. |
| **RF37** | **Áudio Personalizado de Alerta e Limite de Upload** | O usuário `root` deve poder fazer upload, pré-visualizar/testar e restaurar para o padrão o arquivo de áudio de alerta sonoro reproduzido no Painel de Senhas (ao chamar ou rechamar uma senha) e, opcionalmente, na Tela da Cozinha (KDS) na chegada de novos pedidos, bem como configurar o limite máximo de tamanho permitido para upload de áudio (por meio de presets como `2 MB`, `5 MB`, `10 MB` ou valor personalizado em `KB`/`MB`). |

#### Módulo Tela da Cozinha (KDS — Kitchen Display System)

| ID | Nome | Descrição |
| --- | --- | --- |
| **RF38** | **Exibição de Comandas em Tempo Real (KDS)** | O sistema deve disponibilizar uma tela dedicada para a cozinha (tablet ou monitor) exibindo, em formato de cards/tickets digitais e em ordem cronológica (FIFO), os pedidos pagos com status `Em Preparo`, contendo número da senha, horário e tempo decorrido desde a entrada em preparo, quantidade e descrição minuciosa de cada item (tamanhos, sabores, coberturas e adicionais), com alerta visual e/ou sonoro na chegada de novos pedidos. |
| **RF39** | **Atualização Automática da Tela da Cozinha** | A tela da cozinha (KDS) deve atualizar automaticamente a fila de pedidos a partir do servidor da aplicação (em rede local ou remoto, via polling periódico ou comunicação em tempo real), mantendo a sincronização com o caixa e o painel de senhas sem necessidade de recarregamento manual ou login humano no uso diário, operando mediante terminal previamente autorizado.|
| **RF40** | **Conclusão de Preparo e Histórico Recente (KDS)** | A tela da cozinha (KDS) deve permitir que o operador marque um pedido `Em Preparo` como `Pronto` (por toque ou clique), disparando a chamada no painel de senhas, bem como consultar uma lista de pedidos recém-finalizados com opção de reverter um acionamento acidental para `Em Preparo` (enquanto ainda não marcado como `Entregue`). |

#### Busca de Itens (Totem e Painel Administrativo)

| ID | Nome | Descrição |
| --- | --- | --- |
| **RF41** | **Busca Textual de Produtos e Itens** | O sistema deve disponibilizar busca textual rápida de itens do catálogo (no totem e no painel administrativo) por nome do produto, descrição, categoria, sabores ou adicionais, executada por meio do **Elasticsearch**, com suporte a busca parcial, insensibilidade a acentos e tolerância a pequenos erros de digitação. |

#### Ativação e Segurança de Terminais
  
| ID | Nome | Descrição |
| --- | --- | --- |
| **RF42** | **Ativação / Pareamento de Terminais** | Ao acessar as interfaces de Totem, Painel de Senhas ou Tela da Cozinha (KDS) em um dispositivo ainda não autorizado, o sistema não deve exibir dados nem permitir operações, apresentando apenas uma tela de ativação/pareamento de terminal para vinculação única mediante chave gerada pelo `root` (ou autenticação única do `root` naquele dispositivo). |
      

### 4.2. Requisitos Não Funcionais (RNF)

| ID        | Nome                          | Descrição                                                                                                                                                    |
| --------- | ---------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |            
| **RNF01** | **Usabilidade (Touchscreen)**      | Interface projetada para toque com áreas de clique (*touch targets*), tipografia legível a 1 metro de distância e alto contraste.         |
| **RNF02** | **Tempo de Resposta**      | As requisições entre o frontend React e a API PHP devem responder em menos de 2 segundos para não dar sensação de travamento no touch.         |
| **RNF03** | **Segurança**      | Isolamento do frontend (modo Kiosk) para impedir que o cliente acesse atalhos do sistema operacional ou feche o navegador do totem.         |
| **RNF04** | **Segurança e Controle de Acesso na API** | O backend PHP deve validar o perfil (root, admin ou caixa) nas rotas autenticadas por usuário e exigir autenticação obrigatória por credencial de terminal com escopo restrito nas rotas de operação do totem (apenas catálogo, criação de pedido e pagamento), do painel de senhas (apenas leitura de senhas/status), da tela da cozinha/KDS (apenas leitura da fila Em Preparo e transição Em Preparo ↔ Pronto) e dos agentes de impressão (apenas consumo e confirmação de trabalhos do próprio agentId). A credencial do terminal não deve ser embutida no código-fonte ou build público do frontend, sendo vinculada individualmente a cada dispositivo (ex.: cookie HttpOnly ou armazenamento local após pareamento). Como camada adicional de defesa, o sistema deve suportar opcionalmente restrição por rede local (LAN), VPN ou allowlist de IP, além de rate limiting contra abuso e força bruta quando exposto à internet. |
| **RNF05** | **Comunicação Segura (HTTPS/TLS)** | Toda a comunicação entre o frontend (totem, caixa, painel administrativo, painel de senhas e tela da cozinha/KDS), agentes de impressão e a API PHP — seja em rede local (LAN) ou em ambiente público (internet) — deve ocorrer exclusivamente sobre HTTPS com certificado TLS válido (emitido por Autoridade Certificadora pública, como Let's Encrypt, em ambientes públicos, ou via desafio DNS-01 / Autoridade Certificadora local confiável em LAN), com política de CORS restrita às origens autorizadas. |
| **RNF06** | **Legibilidade e Áudio (Painel de Senhas)** | A interface do painel de chamada deve possuir alto contraste, tipografia ampliada legível a longa distância no salão e emissão de sinal sonoro distinto ao chamar uma nova senha. | 
| **RNF07** | **Backup e Recuperação (Banco de Dados)** | O servidor deve executar rotina automática de backup diário do banco de dados MongoDB (ex.: `mongodump` agendado), mantendo histórico de retenção (mínimo de 7 dias) com cópia armazenada fora do disco local do servidor (ex.: armazenamento em nuvem ou unidade externa) para recuperação em caso de falha de hardware. |
| **RNF08** | **Logs do Sistema e Auditoria** | O backend deve registrar logs estruturados de erros da aplicação e uma trilha de auditoria para operações críticas (confirmação/cancelamento de pagamentos em dinheiro, alterações de preços/produtos, login e alterações no módulo `root`), registrando usuário, data/hora e ação — nunca armazenando senhas, tokens ou CPF em texto aberto nos arquivos de log. |
| **RNF09** | **Usabilidade e Legibilidade (Tela da Cozinha / KDS)** | A interface da tela da cozinha deve ser responsiva para tablets (toque) e monitores (mouse/toque), com alto contraste, tipografia legível à distância de bancada de preparo, áreas de clique amplas para evitar acionamentos acidentais e destaque visual progressivo conforme o tempo de espera do pedido. |
| **RNF10** | **Cache em Memória e Latência de Catálogo (Redis)** | O backend deve utilizar **Redis** como camada de cache em memória (*cache-aside*) para os itens do catálogo (categorias, produtos, sabores, tamanhos, adicionais e disponibilidade), consultando-o prioritariamente antes do MongoDB para garantir baixa latência em horários de pico. As chaves em cache devem possuir tempo de expiração/sincronização (**TTL**) de **5 minutos (300 segundos)**, com invalidação imediata em alterações administrativas e fallback automático para o MongoDB em caso de indisponibilidade do Redis. |
| **RNF11** | **Motor de Busca e Indexação (Elasticsearch)** | O backend deve utilizar **Elasticsearch** como motor de busca para consultas textuais e filtros sobre o catálogo de itens, com ordenação por relevância, normalização de acentos e tolerância a erros de digitação (*fuzzy search*). A sincronização com o MongoDB deve ocorrer de forma assíncrona em até **5 segundos** após alterações no cardápio, complementada por rotina periódica de reconciliação/reindexação a cada **15 minutos**, com fallback automático para consulta direta no MongoDB em caso de indisponibilidade do Elasticsearch. |



### 4.3. Regras de Negócio

| ID        | Nome                          | Descrição                                                                                                                                                    |
| --------- | ---------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |            
| **RN01** | **Timeout de Inatividade**      | Caso não ocorra nenhuma interação na tela por 60 segundos durante qualquer etapa da navegação e personalização, o sistema deve exibir uma contagem regressiva de 15 segundos ('Ainda está aí?'). Caso expire, o carrinho e eventual CPF digitado devem ser limpos e o sistema deve retornar à tela inicial do totem. Durante uma transação TEF/PIX em andamento, o sistema aguarda o retorno/timeout do próprio meio de pagamento para iniciar a contagem regressiva de 15 segundos, e só então retorna à tela inicial.  |
| **RN02** | **Esgotamento Concorrente de Estoque**      | Se algum item for inativado durante o pedido em que o cliente já tenha selecionado, ao confirmar os itens no carrinho, deve exibir um alerta destacando o item esgotado, removê-lo (ou zerar sua quantidade) no carrinho e permitir que o cliente escolha um substituto ou prossiga com os itens restantes. |
| **RN03** | **Falta de Cupom Cliente**      | Em caso de falta de cupom na impressora do cliente, o sistema deve exibir uma mensagem que está sem bobina e pedir para o cliente dirigir-se ao caixa, onde o mesmo possa fazer a impressão.  |
| **RN04** | **Falta de Cupom Cozinha**      | Quando o estabelecimento estiver configurado para utilizar impressora térmica na cozinha (modo `Impressora Térmica` ou `Híbrido`), se o pedido já tiver sido pago e a impressora da cozinha falhar/ficar sem papel, o cupom impresso do cliente deve conter um alerta explícito solicitando a entrega do cupom diretamente ao atendente para preparo manual (no modo `Híbrido`, o pedido continua sendo exibido normalmente na Tela da Cozinha/KDS).        |
| **RN05** | **Confirmação Única de Pagamento** | Um pedido com pagamento em dinheiro só pode ser confirmado ou cancelado enquanto estiver com status "Pendente", impedindo confirmações duplicadas ou cancelamento após a efetivação. |
| **RN06** | **Validação e Privacidade do CPF (LGPD)** | O preenchimento do CPF é sempre opcional e deve passar por validação algorítmica dos dígitos verificadores. O CPF não deve ser impresso na comanda da cozinha nem exibido na Tela da Cozinha (KDS), e deve ser limpo imediatamente da interface ao finalizar, cancelar ou expirar o pedido por inatividade (RN01). |
| **RN07** | **Regra de Exibição no Painel de Senhas** | Pedidos com pagamento em dinheiro pendente não devem ser exibidos no painel de senhas até a confirmação do pagamento pelo caixa (RF24). Após marcados como `Entregue`, devem ser removidos automaticamente do painel. |
| **RN08** | **Transição Automática de Status do Pedido** | Pedidos pagos via Cartão ou PIX devem iniciar automaticamente com status `Em Preparo` após a aprovação do pagamento; pedidos em dinheiro passam automaticamente para `Em Preparo` assim que o caixa confirmar o recebimento (RF24). A conclusão do preparo de um pedido `Em Preparo` — seja pela leitura do código de barras da comanda impressa, pelo acionamento na Tela da Cozinha (KDS) ou manualmente no caixa como contingência — altera automaticamente seu status para `Pronto` e dispara a chamada no painel de senhas. Pedidos com status `Pronto` podem ser marcados como `Entregue` em uma segunda leitura do código de barras, manualmente no caixa ou automaticamente após 5 minutos de exibição no painel. |
| **RN09** | **Proteção da Conta Root, Credenciais e Terminais** | Deve existir ao menos um usuário com perfil `root` ativo no sistema, não sendo permitida sua exclusão ou alteração por usuários `admin` ou `caixa`. Um terminal sem credencial válida ou cuja credencial tenha sido revogada/rotacionada pelo `root` deve ter o acesso às rotas operacionais bloqueado imediatamente pela API, retornando à tela de ativação. Credenciais de um tipo de terminal não podem acessar recursos de outro (ex.: uma chave do Painel de Senhas não pode criar pedidos nem alterar status no KDS, e nenhuma credencial de terminal pode acessar dados administrativos ou CPF sem permissão do seu escopo). Credenciais sensíveis (`TEF/PIX` e chaves/tokens de terminais) devem ser armazenadas criptografadas ou com hash seguro no banco e nunca retornadas em texto aberto pela API após a geração/cadastro. | 
| **RN10** | **Roteamento e Confirmação de Trabalhos de Impressão** | Todo trabalho de impressão (`PrintJob`) deve ser endereçado automaticamente conforme o mapeamento ativo configurado pelo `root` (`RF35`), registrando o `agentId` e a fila de impressão local (CUPS no Linux / Print Spooler no Windows) de destino. Para a finalidade **Comanda de Preparo/Cozinha**, o `PrintJob` só deve ser gerado quando o modo de operação da cozinha (`RF33`) incluir impressão térmica (`Impressora Térmica` ou `Híbrido`). Um mesmo agente/impressora pode atender múltiplas finalidades sequencialmente (ex.: cozinha e caixa no mesmo balcão), devendo enviar confirmação (`PRINTED` ou `FAILED` com motivo) após o processamento na fila de impressão local (CUPS no Linux / Print Spooler no Windows). |
| **RN11** | **Modos de Operação da Comanda da Cozinha** | O estabelecimento deve manter ao menos um canal ativo de recebimento de pedidos para a cozinha configurado pelo `root` (`RF33`): `Impressora Térmica`, `Tela da Cozinha (KDS)` ou `Híbrido` (ambos simultaneamente). No modo exclusivo `Tela da Cozinha (KDS)`, o sistema não gera trabalhos de impressão para a cozinha nem exige impressora térmica vinculada a essa finalidade. |
| **RN12** | **Regra de Exibição e Ordenação na Tela da Cozinha (KDS)** | Pedidos com pagamento em dinheiro pendente não devem ser exibidos na Tela da Cozinha (KDS) até a confirmação do pagamento pelo caixa (`RF24`). Pedidos liberados (`Em Preparo`) devem ser ordenados cronologicamente do mais antigo para o mais recente (FIFO) e removidos automaticamente da fila ativa assim que marcados como `Pronto` ou `Entregue`, permanecendo disponíveis temporariamente no histórico recente da tela para conferência ou reversão de acionamento acidental. |
| **RN13** | **Sincronização e Idempotência entre Cozinha e Caixa** | A transição de status de um pedido (`Em Preparo` → `Pronto`) acionada pela Tela da Cozinha (KDS) ou pelo Caixa deve ser idempotente e sincronizada imediatamente entre todos os terminais conectados, evitando chamadas duplicadas no painel de senhas caso o mesmo pedido seja acionado simultaneamente. |
| **RN14** | **Estratégia de Cache e Sincronização (Redis ↔ MongoDB)** | Toda consulta de leitura dos itens do catálogo (categorias, produtos, sabores, tamanhos, adicionais e disponibilidade) deve consultar **primeiro o Redis**. Em caso de acerto (*cache hit*), os dados são retornados diretamente da memória; em caso de ausência (*cache miss*), o backend consulta o MongoDB e armazena o resultado no Redis com **tempo de expiração/sincronização (TTL) de 5 minutos (300 segundos)**. Qualquer operação administrativa de escrita no cardápio (`RF13` a `RF19`) deve disparar invalidação/atualização imediata das chaves afetadas no Redis (garantindo consistência imediata para itens esgotados da `RN02`), além da ressincronização automática a cada **5 minutos**. Em caso de falha ou indisponibilidade do Redis, o sistema realiza fallback transparente para o MongoDB. |
| **RN15** | **Busca Textual e Sincronização de Índice (Elasticsearch ↔ MongoDB)** | Toda pesquisa textual de itens/produtos (`RF41`) deve consultar prioritariamente o índice de catálogo no **Elasticsearch**, mantendo o MongoDB como fonte única da verdade (*source of truth*). Alterações persistidas no cardápio (`RF13` a `RF19`) devem ser sincronizadas com o Elasticsearch de forma assíncrona em até **5 segundos** (*near real-time*), complementadas por uma rotina agendada de reconciliação/sincronização periódica a cada **15 minutos** para garantir consistência eventual entre os bancos. Caso o Elasticsearch esteja indisponível, o sistema deve acionar fallback automático de busca no MongoDB sem interromper o atendimento. |
| **RN16** | **Validação, Limite Configurável e Fallback do Áudio de Alerta** | O upload de áudio personalizado (`RF37`) deve aceitar apenas formatos suportados nativamente por navegadores (`MP3`, `WAV` ou `OGG`), com validação do tipo MIME real no backend e respeito estrito ao limite máximo de tamanho configurado pelo `root` (dentro do teto técnico do servidor, ex.: até `40 MB`). Caso nenhum áudio personalizado esteja configurado ou ocorra falha no carregamento do arquivo, o painel deve reproduzir automaticamente um sinal sonoro padrão embutido (fallback). O alerta sonoro no Painel de Senhas deve ser disparado tanto na primeira chamada (`Em Preparo` → `Pronto`) quanto em rechamadas acionadas pelo caixa (`RF26`). |  
| **RN17** | **Limites de Personalização da Tela Inicial do Totem** | A frase inicial personalizada do totem (`RF30`) deve respeitar limite máximo de caracteres (ex.: até `160` caracteres) para manter a legibilidade em tela *touchscreen* (`RNF01`), utilizando uma frase padrão caso fique vazia. O tamanho de exibição do logotipo na tela inicial deve ser restrito a uma faixa segura de dimensões (ex.: entre `64 px` e `280 px`) para preservar o alinhamento visual e não ocultar o botão de início do pedido em monitores verticais ou horizontais. |   


  
## 5. Tecnologias

As tecnologias utilizadas no desenvolvimento do sistema foram escolhidas considerando os requisitos do projeto, a necessidade de uma aplicação leve e responsiva e a facilidade de manutenção.

### 5.1. Backend — PHP com Miniframework

O **PHP** será utilizado no desenvolvimento do backend, utilizando o **miniframework** da disciplina. 

A escolha do PHP se justifica por:

* **Simplicidade:** permite desenvolver APIs e regras de negócio de forma direta, utilizando uma linguagem amplamente conhecida.
* **Facilidade de hospedagem:** possui ampla compatibilidade com servidores web e ambientes Linux.
* **Integração com bancos de dados e serviços:** oferece suporte consolidado para integração com MongoDB, Redis e Elasticsearch.

### 5.2. Frontend — React

O **React** será utilizado no desenvolvimento da interface do totem de autoatendimento.

A escolha do React se justifica por:

* **Interface dinâmica:** permite atualizar partes da tela sem a necessidade de recarregar toda a página.
* **Componentização:** possibilita dividir a aplicação em componentes reutilizáveis, facilitando o desenvolvimento e a manutenção.
* **Boa experiência para touchscreen:** permite construir interfaces responsivas e adaptadas para telas verticais de totens.
* **Ecossistema consolidado:** possui ampla documentação, comunidade e disponibilidade de bibliotecas.
* **Facilidade de integração:** pode consumir facilmente APIs REST disponibilizadas pelo backend em PHP.

### 5.3. Banco de Dados Principal — MongoDB

O **MongoDB** será utilizado como banco de dados NoSQL principal e fonte única da verdade (*source of truth*) da aplicação.

A escolha do MongoDB se justifica por:

* **Modelo Orientado a Documentos (Flexibilidade de Esquema):** permite armazenar pedidos, produtos, sabores e adicionais em formato BSON/JSON de forma flexível e aninhada, ideal para a estrutura dinâmica de montagem de sorvetes e complementos.
* **Agilidade no Desenvolvimento:** dispensa migrações de esquema complexas sempre que novos tipos de adicionais ou variações de produtos precisarem ser incorporados ao cardápio.
* **Alto Desempenho em Escrita e Leitura:** oferece excelente rendimento na persistência concorrente de pedidos e na recuperação rápida do catálogo de produtos para o totem.
* **Integração Consolidada com PHP:** dispõe de extensão oficial e bibliotecas modernas para PHP, possibilitando consultas e manipulação direta de documentos de forma nativa.
* **Histórico Imutável de Pedidos:** permite registrar o instantâneo (*snapshot*) completo do pedido realizado (com nomes de sabores, preços vigentes e adicionais aplicados no momento) como um documento independente, evitando que futuras alterações no cardápio quebrem o histórico de vendas.
* **Baixo Custo Operacional:** possui versão *Community Edition* gratuita e de código aberto, adequada ao escopo acadêmico e comercial do projeto.

### 5.4. Cache em Memória — Redis

O **Redis** será utilizado como camada de cache em memória (*cache-aside*) para acelerar o carregamento dos itens do catálogo (categorias, produtos, sabores, tamanhos, adicionais e disponibilidade) no totem e nas interfaces de atendimento.

A estratégia de uso e sincronização com o MongoDB segue os seguintes critérios:

* **Consulta Prioritária no Redis:** toda requisição de leitura de itens consulta primeiro o Redis antes de acessar o MongoDB, reduzindo a latência das respostas e aliviando a carga sobre o banco principal em horários de pico.
* **Tempo de Sincronização (TTL de 5 minutos + Invalidação Imediata):** os dados em cache possuem expiração e ressincronização automática a cada **5 minutos (300 segundos)** a partir do MongoDB; além disso, qualquer alteração administrativa no cardápio (`RF13`–`RF19`) invalida/atualiza imediatamente as chaves afetadas para evitar exibição de preços ou estoques desatualizados (`RN02` e `RN14`).
* **Resiliência (Fallback):** em caso de *cache miss* ou indisponibilidade temporária do Redis, a API PHP consulta diretamente o MongoDB sem interromper o funcionamento do sistema.

### 5.5. Motor de Busca — Elasticsearch

O **Elasticsearch** será utilizado como motor de busca distribuído e indexador textual para pesquisar produtos e itens do catálogo de forma rápida e inteligente (`RF41`).

A estratégia de uso e sincronização com o MongoDB segue os seguintes critérios:

* **Busca Textual Avançada:** permite pesquisar itens por nome, descrição, categoria, sabores e adicionais com ordenação por relevância, busca parcial, insensibilidade a acentos e tolerância a pequenos erros de digitação (*fuzzy search*).
* **Tempo de Sincronização (Até 5 segundos em eventos + Reconciliação a cada 15 minutos):** alterações gravadas no MongoDB (`RF13`–`RF19`) são propagadas de forma assíncrona para o índice do Elasticsearch em até **5 segundos** (*near real-time*), complementadas por uma rotina periódica de sincronização/reconciliação completa a cada **15 minutos** para garantir consistência eventual (`RN15`).
* **Desacoplamento e Resiliência:** retira consultas textuais pesadas do banco principal (MongoDB), mantendo fallback automático para busca direta no MongoDB caso o Elasticsearch fique temporariamente indisponível.

### 5.6. Impressão — Agente Local Multiplataforma (CUPS / Windows Print Spooler)
  
A impressão de cupons e comandas será realizada por um agente local multiplataforma instalado nos terminais com impressora térmica. O agente comunica-se com a API PHP via HTTPS (modelo *pull* sobre fila de impressão), reporta suas filas de impressão locais e status de bobina por *heartbeat*, e envia comandos ESC/POS diretamente para o gerenciador nativo do sistema operacional (**CUPS** no Linux ou **Print Spooler** no Windows). Essa arquitetura elimina a dependência de IPs fixos e permite rodar terminais Windows e Linux na mesma loja.

## 6. Contribuidores

O desenvolvimento do projeto será realizado pelos seguintes Mantenedores:

* **Emilly Zatti**
* **Marcos Vinicius Olenka de Macedo**

## 7. Uso de Inteligência Artificial

Foi utilizado Gemini 4 neon para correção e validação final do documento.

---


