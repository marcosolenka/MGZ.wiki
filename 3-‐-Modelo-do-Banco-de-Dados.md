# 1. Tema e Arquitetura de Dados do Projeto

O sistema **MGZ** tem como objetivo reduzir filas no atendimento e pagamento, eliminar erros na montagem de pedidos personalizados e otimizar a operação entre totem de autoatendimento, caixa, cozinha (impressora térmica e/ou Tela KDS), painel de senhas e gestão administrativa. Os atores principais do sistema são: **Cliente**, **Operador de Caixa (`caixa`)**, **Operador de Cozinha (KDS/Produção)**, **Administrador (`admin`)** e **Usuário Root (`root`)**.

Em conformidade com [1 - Descrição](https://github.com/marcosolenka/MGZ/wiki/1-%E2%80%90-Descri%C3%A7%C3%A3o) e [2 - Diagramas de Atividades](https://github.com/marcosolenka/MGZ/wiki/2-%E2%80%90-Diagramas-de-Atividades), o sistema adota uma **arquitetura poliglota de persistência** composta por três mecanismos complementares:

| Tecnologia | Papel na Arquitetura | Estratégia de Uso e Sincronização |
| --- | --- | --- |
| **MongoDB** | Banco de Dados Principal (*Source of Truth*) | Armazena de forma durável todas as 13 coleções operacionais, transacionais, de configuração e de auditoria, com backup diário automático (`RNF07`) e sob demanda (`RF36`). |
| **Redis** | Camada de Cache em Memória (*Cache-Aside*) | Consultado **prioritariamente** antes do MongoDB na leitura do catálogo de itens (`RN14`). Possui **TTL / ressincronização automática de 5 minutos (300 s)**, invalidação imediata em alterações administrativas (`RF13`–`RF19`) e fallback automático para o MongoDB. |
| **Elasticsearch** | Motor de Busca e Indexação Textual | Consultado prioritariamente na busca textual de itens (`RF40`, `RN15`) com relevância, normalização de acentos e *fuzzy search*. Sincronizado com o MongoDB de forma assíncrona em **até 5 segundos** após escritas + **reconciliação periódica a cada 15 minutos**, com fallback para o MongoDB. |

---

# 2. Entidades e Coleções do Banco Principal (MongoDB)

O banco principal em **MongoDB** é composto por **13 coleções**, combinando subdocumentos embutidos (*snapshots* históricos) e referências por `ObjectId` ou chaves únicas:

## 2.1. Coleção `Users`
Representa os usuários humanos autenticados no sistema (perfis `root`, `admin` e `caixa` — `RF12`, `RF22`, `RN09`). Terminais autônomos (totem, painel de senhas, KDS e agentes de impressão) utilizam coleções dedicadas com `API Key`.

* `_id`: `ObjectId` — Identificador único do usuário.
* `name`: `String` — Nome descritivo do usuário.
* `user`: `String` (`UNIQUE`) — Nome de login exclusivo (`username`).
* `hashPassword`: `String` — Senha armazenada em hash criptográfico seguro.
* `role`: `String` — Perfil de acesso (`"root"`, `"admin"` ou `"caixa"`), validado pelo backend PHP em todas as rotas autenticadas (`RNF04`).
* `active`: `Boolean` — Indica se a conta está ativa (deve existir ao menos um `root` ativo — `RN09`).
* `createdAt`: `Date` — Data/hora de criação (ISO-8601 / BSON Date).
* `updatedAt`: `Date` — Data/hora da última atualização.

## 2.2. Coleção `Categories`
Representa as categorias de produtos exibidas no menu lateral do totem (`RF01`, `RF19`).

* `_id`: `ObjectId` — Identificador único da categoria.
* `name`: `String` — Nome descritivo da categoria (ex.: `"Sorvetes"`, `"Milkshakes"`, `"Bebidas"`, `"Açaí"`).
* `active`: `Boolean` — Status de exibição no catálogo.
* `position`: `Number` — Ordem de exibição na tela inicial do totem (se omitida, posicionada após as categorias ordenadas).
* `createdAt`: `Date` — Data/hora de criação.
* `updatedAt`: `Date` — Data/hora da última atualização.

## 2.3. Coleção `Products`
Representa os produtos do cardápio e suas opções de personalização (`RF02`, `RF03`, `RF13`–`RF18`).

* `_id`: `ObjectId` — Identificador único do produto.
* `categoryId`: `ObjectId` (`FK → Categories._id`) — Referência à categoria do produto.
* `name`: `String` — Nome do produto.
* `description`: `String` — Descrição curta apresentada ao cliente.
* `price`: `Number` — Preço base do produto.
* `images`: `Array<String>` — Caminhos/URLs das imagens ilustrativas.
* `sizes`: `Array<String>` — Tamanhos disponíveis (ex.: `["100ml", "250ml", "500ml"]`).
* `flavors`: `Array<Object>` — Sabores vinculados ao produto:
  * `flavorId`: `ObjectId` (`FK → Flavors._id`) — Referência ao sabor.
  * `name`: `String` — Nome do sabor (desnormalizado para leitura rápida).
* `extras`: `Array<Object>` — Coberturas e adicionais vinculados ao produto:
  * `extraId`: `ObjectId` (`FK → Extras._id`) — Referência ao adicional.
  * `name`: `String` — Nome do adicional.
  * `additionalPrice`: `Number` — Valor adicional cobrado.
* `available`: `Boolean` — Disponibilidade de estoque (`RF15`, `RN02`).
* `active`: `Boolean` — Permite inativar sem excluir quando já houver pedidos associados (`RF16`, `RF17`).
* `createdAt`: `Date` — Data/hora de criação.
* `updatedAt`: `Date` — Data/hora da última atualização.

## 2.4. Coleção `Flavors`
Representa os sabores de massa/base disponíveis para vinculação aos produtos (`RF15`, `RF18`).

* `_id`: `ObjectId` — Identificador único do sabor.
* `name`: `String` — Nome do sabor (ex.: `"Morango"`, `"Chocolate"`).
* `available`: `Boolean` — Disponibilidade de estoque em tempo real (`RF15`, `RN02`).
* `active`: `Boolean` — Status de ativação no sistema.
* `createdAt`: `Date` — Data/hora de criação.
* `updatedAt`: `Date` — Data/hora da última atualização.

## 2.5. Coleção `Extras`
Representa coberturas e adicionais disponíveis para vinculação aos produtos (`RF18`).

* `_id`: `ObjectId` — Identificador único do adicional.
* `name`: `String` — Nome do adicional (ex.: `"Nutella"`, `"Leite em Pó"`).
* `additionalPrice`: `Number` — Valor adicional padrão.
* `available`: `Boolean` — Disponibilidade de estoque (`RF15`, `RN02`).
* `active`: `Boolean` — Status de ativação no sistema.
* `createdAt`: `Date` — Data/hora de criação.
* `updatedAt`: `Date` — Data/hora da última atualização.

## 2.6. Coleção `Orders`
Representa os pedidos realizados no totem, mantendo um *snapshot* imutável dos itens e controlando todo o ciclo de vida operacional entre Totem, Caixa, Tela da Cozinha (KDS) e Painel de Senhas (`RF06`–`RF11`, `RF23`–`RF29`, `RF37`–`RF39`, `RN06`–`RN08`, `RN12`, `RN13`).

* `_id`: `ObjectId` — Identificador único do pedido.
* `requestNumber`: `Number` — Senha sequencial de atendimento (`1` a `999999`, com reinício diário — `RF09`).
* `dailySequenceDate`: `String` — Data de referência da sequência (`"YYYY-MM-DD"`) para unicidade diária (`UNIQUE` composto com `requestNumber`).
* `barcode`: `String` (`UNIQUE`) — Código identificador impresso em código de barras na comanda da cozinha para leitura rápida na conclusão/entrega (`RF11`, `RF26`, `RN08`).
* `status`: `String` — Estado atual do pedido (`"Pendente"`, `"Em Preparo"`, `"Pronto"`, `"Entregue"` ou `"Cancelado"` — `RN05`, `RN07`, `RN08`, `RN12`).
* `customerCpf`: `String | null` — CPF opcional informado pelo cliente (`RF07`, `RF26`, `RN06`). **Restrição LGPD:** nunca é retornado nos endpoints da Tela da Cozinha (KDS), nunca é impresso na comanda da cozinha e nunca é gravado em arquivos de log (`RNF08`).
* `items`: `Array<Object>` — *Snapshot* imutável dos itens do pedido:
  * `productId`: `ObjectId` (`FK → Products._id`) — Referência ao produto original.
  * `name`: `String` — Nome do produto no momento da venda.
  * `size`: `String | null` — Tamanho selecionado pelo cliente (`RF03`, `RF37`).
  * `unitaryPrice`: `Number` — Preço unitário vigente no momento da venda.
  * `quantity`: `Number` — Quantidade solicitada.
  * `flavors`: `Array<Object>` — Sabores escolhidos:
    * `name`: `String` — Nome do sabor (*snapshot*).
  * `extras`: `Array<Object>` — Coberturas e adicionais escolhidos:
    * `name`: `String` — Nome do adicional (*snapshot*).
    * `additionalPrice`: `Number` — Preço adicional vigente (*snapshot*).
  * `subtotal`: `Number` — Valor total do item.
* `total`: `Number` — Valor total do pedido.
* `statusVersion`: `Number` — Contador de controle de concorrência otimista para garantir transições idempotentes entre KDS e Caixa (`RN13`).
* `createdAt`: `Date` — Data/hora de criação do pedido.
* `preparingAt`: `Date | null` — Data/hora de entrada em `Em Preparo` (usada para ordenação FIFO e cálculo do tempo decorrido na Tela KDS — `RF37`, `RN12`).
* `readyAt`: `Date | null` — Data/hora em que foi marcado como `Pronto` (base para contagem automática de 5 minutos no Painel de Senhas e Histórico Recente do KDS — `RF39`, `RN08`).
* `lastCalledAt`: `Date | null` — Data/hora da última chamada/rechamada no Painel de Senhas (`RF26`, `RF28`).
* `doneAt`: `Date | null` — Data/hora da baixa como `Entregue` (`RF26`, `RN08`).
* `canceledAt`: `Date | null` — Data/hora do cancelamento no caixa (`RF25`, `RN05`).
* `updatedAt`: `Date` — Data/hora da última atualização.

## 2.7. Coleção `Payments`
Representa a transação financeira vinculada ao pedido (`RF08`, `RF23`–`RF25`, `RN05`).

* `_id`: `ObjectId` — Identificador único do pagamento.
* `orderId`: `ObjectId` (`FK → Orders._id`) — Referência ao pedido associado.
* `method`: `String` — Forma de pagamento (`"Cartão de Crédito"`, `"Cartão de Débito"`, `"PIX"` ou `"Dinheiro"`).
* `status`: `String` — Estado do pagamento (`"Pendente"`, `"Efetuado"`, `"Cancelado"` ou `"Recusado"`).
* `amount`: `Number` — Valor da transação.
* `transactionId`: `String | null` — Identificador retornado pelo gateway TEF/PIX (`null` para pagamento em dinheiro).
* `confirmedByUserId`: `ObjectId | null` (`FK → Users._id`) — Operador `caixa` que confirmou ou cancelou pagamento em dinheiro (`RF24`, `RF25`, `RNF08`).
* `paidAt`: `Date | null` — Data/hora da efetivação do pagamento.
* `createdAt`: `Date` — Data/hora de criação do registro.
* `updatedAt`: `Date` — Data/hora da última atualização.

## 2.8. Coleção `DailyCounters`
Controla a geração atômica da senha sequencial diária (`1` até `999999`) com reinício automático a cada virada de dia (`RF09`).

* `_id`: `String` — Data no formato `"YYYY-MM-DD"`.
* `lastSequence`: `Number` — Último número de senha gerado naquele dia (incrementado atomicamente via `$inc`).
* `updatedAt`: `Date` — Data/hora do último incremento.

## 2.9. Coleção `SystemSettings`
Documento único de configuração global do estabelecimento gerenciado exclusivamente pelo perfil `root` (`RF30`, `RF31`, `RF33`, `RF35`, `RN01`, `RN08`–`RN11`).

* `_id`: `ObjectId` — Identificador do documento de configuração.
* `establishmentName`: `String` — Nome comercial exibido no totem e painel (`RF30`).
* `logoUrl`: `String` — Caminho/URL do logotipo (`RF30`).
* `inactivityTimeoutSeconds`: `Number` — Tempo de inatividade do totem (padrão `60` — `RN01`, `RF33`).
* `inactivityCountdownSeconds`: `Number` — Tempo da contagem regressiva *"Ainda está aí?"* (padrão `15` — `RN01`).
* `panelReadyDisplayMinutes`: `Number` — Tempo limite de exibição em `Pronto` no Painel de Senhas antes de marcar `Entregue` (padrão `5` — `RN08`, `RF33`).
* `cpfEnabled`: `Boolean` — Habilita ou desabilita a solicitação opcional de CPF no totem (`RF07`, `RF33`).
* `kitchenOutputMode`: `String` — Modo de operação da comanda da cozinha: `"Impressora Térmica"`, `"Tela da Cozinha (KDS)"` ou `"Híbrido"` (`RF33`, `RN11`).
* `paymentGateway`: `Object` — Integração TEF/PIX (`RF31`, `RN09`):
  * `environment`: `String` (`"homologacao"` ou `"producao"`).
  * `apiEndpoint`: `String` — URL base da API de pagamento.
  * `encryptedCredentials`: `String` — Chaves/tokens criptografados (nunca retornados em texto aberto — `RNF04`, `RN09`).
  * `enabledMethods`: `Array<String>` — Meios de pagamento habilitados.
* `printRouting`: `Object` — Mapeamento ativo de destinos de impressão (`RF35`, `RN10`, `RN11`):
  * `customerCoupon`: `{ agentId: String, queueName: String }`
  * `kitchenTicket`: `{ agentId: String, queueName: String } | null` (opcional quando `kitchenOutputMode` for exclusivamente `"Tela da Cozinha (KDS)"`).
  * `cashierReprint`: `{ agentId: String, queueName: String }`
* `updatedByUserId`: `ObjectId` (`FK → Users._id`) — Usuário `root` responsável pela última alteração.
* `updatedAt`: `Date` — Data/hora da última atualização.

## 2.10. Coleção `Terminals`
Armazena o cadastro e as credenciais (`API Key`) dos terminais autônomos da rede local: totem, painel de senhas e tela da cozinha (`RF29`, `RF33`, `RF38`, `RNF04`, `RN09`).

* `_id`: `ObjectId` — Identificador único do terminal.
* `name`: `String` — Nome identificador (ex.: `"Totem 01"`, `"Painel Salão"`, `"Tablet Cozinha KDS"`).
* `type`: `String` — Tipo de terminal (`"totem"`, `"password_panel"` ou `"kitchen_kds"`).
* `apiKeyHash`: `String` — Hash/cifra da `API Key` de acesso na LAN (nunca exposta após geração/rotação — `RN09`).
* `allowedIp`: `String | null` — IP fixo permitido na rede local (restrição complementar — `RNF04`).
* `active`: `Boolean` — Indica se o terminal está autorizado a operar.
* `lastSeenAt`: `Date | null` — Última comunicação registrada pelo terminal.
* `createdAt`: `Date` — Data/hora de criação.
* `updatedAt`: `Date` — Data/hora da última atualização.

## 2.11. Coleção `PrintAgents`
Representa os agentes locais multiplataforma (CUPS no Linux / Print Spooler no Windows) responsáveis pelas impressoras térmicas (`RF32`, `RF35`, `RNF04`, `RN10`).

* `_id`: `ObjectId` — Identificador único do documento.
* `agentId`: `String` (`UNIQUE`) — Identificador lógico do agente usado no roteamento e validação de acesso (`RNF04`, `RN10`).
* `name`: `String` — Descrição do computador/balcão onde o agente roda.
* `osType`: `String` — Gerenciador local (`"linux_cups"` ou `"windows_spooler"`).
* `apiKeyHash`: `String` — Credencial protegida do agente (`RN09`).
* `allowedIp`: `String | null` — IP fixo opcional na LAN (`RNF04`).
* `paperWidthMm`: `Number` — Largura da bobina térmica configurada (ex.: `58` ou `80` — `RF32`).
* `status`: `String` — Estado reportado via *heartbeat* (`"Online"`, `"Offline"` ou `"Sem Bobina"` — `RF32`).
* `queues`: `Array<Object>` — Filas de impressão locais reportadas automaticamente pelo agente:
  * `queueName`: `String` — Nome da fila no CUPS/Print Spooler.
  * `printerStatus`: `String` (`"Online"`, `"Offline"` ou `"Sem Bobina"`).
* `lastHeartbeatAt`: `Date | null` — Data/hora do último *heartbeat* recebido.
* `active`: `Boolean` — Status de ativação do agente.
* `createdAt`: `Date` — Data/hora de criação.
* `updatedAt`: `Date` — Data/hora da última atualização.

## 2.12. Coleção `PrintJobs`
Representa a fila de trabalhos de impressão consumida via modelo *pull* HTTPS pelos agentes locais (`RF10`, `RF11`, `RF27`, `RF32`, `RF35`, `RN03`, `RN04`, `RN10`, `RN11`).

* `_id`: `ObjectId` — Identificador único do trabalho de impressão.
* `orderId`: `ObjectId | null` (`FK → Orders._id`) — Pedido associado (`null` em testes manuais de impressão `RF32`).
* `purpose`: `String` — Finalidade (`"customer_coupon"`, `"kitchen_ticket"`, `"cashier_reprint"` ou `"test_print"`).
* `agentId`: `String` (`FK → PrintAgents.agentId`) — Agente de destino conforme mapeamento ativo (`RN10`).
* `queueName`: `String` — Fila local (CUPS/Print Spooler) de destino (`RN10`).
* `payload`: `Object` — Dados formatados para emissão ESC/POS (para `"kitchen_ticket"`, nunca contém CPF — `RN06`).
* `status`: `String` — Estado do processamento (`"PENDING"`, `"PROCESSING"`, `"PRINTED"` ou `"FAILED"` — `RN10`).
* `failureReason`: `String | null` — Motivo reportado em caso de falha (ex.: `"Sem Bobina"`, `"Fila Offline"` — `RN03`, `RN04`, `RN10`).
* `attempts`: `Number` — Quantidade de tentativas de impressão.
* `createdAt`: `Date` — Data/hora de enfileiramento.
* `processedAt`: `Date | null` — Data/hora da confirmação pelo agente.

## 2.13. Coleção `AuditAndIntegrationLogs`
Armazena a trilha de auditoria de operações críticas e logs técnicos de diagnóstico (`RF34`, `RF36`, `RNF08`).

* `_id`: `ObjectId` — Identificador único do evento.
* `category`: `String` — Categoria do log (`"audit"`, `"integration_tef_pix"`, `"integration_print"`, `"sync_redis"`, `"sync_elasticsearch"` ou `"application_error"`).
* `level`: `String` — Severidade (`"INFO"`, `"WARN"` ou `"ERROR"`).
* `action`: `String` — Código/nome da ação (ex.: `"CASH_PAYMENT_CONFIRMED"`, `"PRODUCT_UPDATED"`, `"ROOT_SETTINGS_CHANGED"`, `"MANUAL_BACKUP_DOWNLOADED"`, `"TEF_ERROR"`, `"PRINT_FAILED"`).
* `actorUserId`: `ObjectId | null` (`FK → Users._id`) — Usuário que executou a operação (quando aplicável).
* `actorRole`: `String | null` — Perfil do usuário no momento da ação.
* `targetEntity`: `String | null` — Coleção afetada (ex.: `"Orders"`, `"Products"`, `"SystemSettings"`).
* `targetId`: `String | null` — Identificador do documento afetado.
* `details`: `Object` — Detalhes estruturados sanitizados (**proibido** armazenar senhas, tokens, `API Keys` ou CPF em texto aberto — `RNF08`).
* `createdAt`: `Date` — Data/hora do registro.

---

# 3. Modelo de Cache (Redis) e Índice de Busca (Elasticsearch)

Além do banco principal (MongoDB), os dados de leitura do catálogo são projetados no **Redis** e no **Elasticsearch** conforme `RNF10`, `RNF11`, `RN14` e `RN15`.

## 3.1. Estrutura de Chaves no Redis (Cache em Memória)
O Redis opera no padrão ***cache-aside*** com consulta prioritária antes do MongoDB, **TTL de 5 minutos (300 segundos)** e invalidação imediata em qualquer escrita administrativa (`RF13`–`RF19`).

| Padrão de Chave | Estrutura Armazenada (JSON) | Origem no MongoDB | Política de Sincronização |
| --- | --- | --- | --- |
| `catalog:categories:active` | Array ordenado de categorias ativas (`_id`, `name`, `position`) | `Categories` | TTL **5 min (300 s)** + invalidação imediata em alterações de `Categories` |
| `catalog:products:category:{categoryId}` | Lista de produtos ativos da categoria com preço, imagem, `available` e `sizes` | `Products` | TTL **5 min (300 s)** + invalidação imediata em alterações de `Products` |
| `catalog:product:{productId}` | Detalhe completo do produto (`name`, `description`, `price`, `sizes`, `flavors`, `extras`, `available`) | `Products`, `Flavors`, `Extras` | TTL **5 min (300 s)** + invalidação imediata em alterações de `Products`/`Flavors`/`Extras` |
| `catalog:flavors:active` | Lista de sabores ativos e status `available` | `Flavors` | TTL **5 min (300 s)** + invalidação imediata em alterações de `Flavors` |
| `catalog:extras:active` | Lista de adicionais ativos com `additionalPrice` e `available` | `Extras` | TTL **5 min (300 s)** + invalidação imediata em alterações de `Extras` |

## 3.2. Estrutura do Índice no Elasticsearch (Motor de Busca)
O índice **`mgz_catalog_items`** armazena documentos desnormalizados voltados para pesquisa textual rápida (`RF40`), sincronizados de forma assíncrona em **até 5 segundos** após alterações no MongoDB e reconciliados completamente a cada **15 minutos** (`RN15`).

| Campo no Índice `mgz_catalog_items` | Tipo Elasticsearch | Origem no MongoDB | Finalidade na Busca |
| --- | --- | --- | --- |
| `productId` | `keyword` | `Products._id` | Identificador único do documento no índice |
| `categoryId` | `keyword` | `Products.categoryId` | Filtragem exata por categoria |
| `categoryName` | `text` + `keyword` | `Categories.name` | Busca textual pelo nome da categoria |
| `name` | `text` (analyzer PT-BR / asciifolding) + `keyword` | `Products.name` | Busca principal com relevância e *fuzzy search* |
| `description` | `text` (analyzer PT-BR / asciifolding) | `Products.description` | Busca complementar na descrição do item |
| `price` | `float` | `Products.price` | Exibição e filtragem/ordenação por faixa de preço |
| `images` | `keyword` (`index: false`) | `Products.images` | Retorno imediato da miniatura no resultado |
| `sizes` | `keyword` | `Products.sizes` | Filtro e exibição de tamanhos disponíveis |
| `flavors` | `nested` (`flavorId`, `name`, `available`) | `Products.flavors` + `Flavors` | Busca de produtos por sabor disponível |
| `extras` | `nested` (`extraId`, `name`, `additionalPrice`, `available`) | `Products.extras` + `Extras` | Busca de produtos por cobertura/adicional |
| `active` | `boolean` | `Products.active` | Exclui produtos inativos da busca do totem |
| `available` | `boolean` | `Products.available` | Destaca ou filtra itens esgotados |
| `syncedAt` | `date` | Timestamp da sincronização | Auditoria e controle da reconciliação de 15 minutos |

---

# 4. Justificativa Técnica: Embedding vs. Referencing e Arquitetura Poliglota

| Relacionamento / Camada | Decisão Adotada | Justificativa Técnica e Trade-offs |
| --- | --- | --- |
| **`Categories → Products`** | **Referencing (`categoryId`)** | Uma categoria agrupa diversos produtos com ciclos de vida independentes. Manter `Categories` separada permite reordenar ou renomear categorias sem reescrever todos os documentos de `Products`. |
| **`Products → Flavors / Extras`** | **Referencing (`flavorId` / `extraId`) + dados complementares embutidos** | Sabores e adicionais são compartilhados entre vários produtos e possuem controle próprio de disponibilidade (`RF15`). Manter `name` e `additionalPrice` embutidos agiliza a leitura, enquanto o ID preserva o vínculo para validação de estoque (`RN02`). |
| **`Orders → Items / Flavors / Extras`** | **Embedding (*Snapshot* Histórico Imutável)** | Os itens pertencem exclusivamente ao pedido e precisam ser lidos em bloco pelo Caixa, pela Tela KDS e pela Impressão. Embutir nome, tamanho, sabores, adicionais e preços vigentes preserva o histórico fiscal e financeiro mesmo que o cardápio seja alterado ou inativado futuramente (`RF17`). |
| **`Orders → Payments`** | **Referencing (`orderId`)** | Pagamentos possuem ciclo próprio (tentativas recusadas, pendentes em dinheiro, confirmações pelo caixa, IDs de transação TEF/PIX) e auditoria por operador (`confirmedByUserId`), justificando coleção independente. |
| **`Orders → PrintJobs`** | **Referencing (`orderId`)** | Um pedido pode gerar zero, um ou vários trabalhos de impressão (cupom cliente, comanda da cozinha opcional conforme `RN11`, reimpressões do caixa `RF27`). Separar `PrintJobs` permite fila *pull* assíncrona, retentativas e registro individual de falhas (`RN10`). |
| **`PrintAgents → PrintJobs / SystemSettings`** | **Referencing lógico (`agentId`)** | O roteamento dinâmico (`RF35`) e o consumo isolado por agente (`RNF04`) dependem do identificador lógico `agentId`, permitindo trocar impressoras ou filas CUPS/Spooler sem reestruturar pedidos. |
| **`Users → Payments / SystemSettings / AuditLogs`** | **Referencing (`userId`)** | Mantém rastreabilidade completa de quem confirmou pagamentos em dinheiro (`RF24`), alterou configurações técnicas (`RF30`–`RF36`) ou executou ações auditáveis (`RNF08`), sem duplicar dados cadastrais do usuário. |
| **`MongoDB → Redis` (Cache)** | **Projeção em memória (*Cache-Aside*, TTL 5 min + invalidação imediata)** | O catálogo tem altíssima taxa de leitura e baixa taxa de escrita. Consultar primeiro o Redis reduz latência no totem em horários de pico (`RNF02`, `RNF10`), enquanto a invalidação imediata preserva a consistência de estoque (`RN02`, `RN14`). |
| **`MongoDB → Elasticsearch` (Busca)** | **Índice desnormalizado assíncrono (≤ 5 s + reconciliação 15 min)** | Pesquisas textuais com acentuação, relevância e tolerância a erros de digitação (`RF40`) sobrecarregariam o MongoDB transacional. Um índice dedicado desacopla buscas pesadas e mantém consistência eventual com fallback seguro (`RNF11`, `RN15`). |

---

# 5. Relacionamentos, Cardinalidade e Fluxo de Dados

## 5.1. Diagrama Entidade-Relacionamento (Coleções MongoDB)

```mermaid
erDiagram
    USERS {
        ObjectId _id PK
        String name
        String user UK
        String hashPassword
        String role
        Boolean active
        Date createdAt
        Date updatedAt
    }

    CATEGORIES {
        ObjectId _id PK
        String name
        Boolean active
        Number position
        Date createdAt
        Date updatedAt
    }

    PRODUCTS {
        ObjectId _id PK
        ObjectId categoryId FK
        String name
        String description
        Number price
        Array images
        Array sizes
        Array flavors
        Array extras
        Boolean available
        Boolean active
        Date createdAt
        Date updatedAt
    }

    FLAVORS {
        ObjectId _id PK
        String name
        Boolean available
        Boolean active
        Date createdAt
        Date updatedAt
    }

    EXTRAS {
        ObjectId _id PK
        String name
        Number additionalPrice
        Boolean available
        Boolean active
        Date createdAt
        Date updatedAt
    }

    ORDERS {
        ObjectId _id PK
        Number requestNumber
        String dailySequenceDate
        String barcode UK
        String status
        String customerCpf
        Array items
        Number total
        Number statusVersion
        Date createdAt
        Date preparingAt
        Date readyAt
        Date lastCalledAt
        Date doneAt
        Date canceledAt
    }

    PAYMENTS {
        ObjectId _id PK
        ObjectId orderId FK
        String method
        String status
        Number amount
        String transactionId
        ObjectId confirmedByUserId FK
        Date paidAt
        Date createdAt
    }

    DAILY_COUNTERS {
        String _id PK
        Number lastSequence
        Date updatedAt
    }

    SYSTEM_SETTINGS {
        ObjectId _id PK
        String establishmentName
        String logoUrl
        Number inactivityTimeoutSeconds
        Number panelReadyDisplayMinutes
        Boolean cpfEnabled
        String kitchenOutputMode
        Object paymentGateway
        Object printRouting
        ObjectId updatedByUserId FK
        Date updatedAt
    }

    TERMINALS {
        ObjectId _id PK
        String name
        String type
        String apiKeyHash
        String allowedIp
        Boolean active
        Date lastSeenAt
    }

    PRINT_AGENTS {
        ObjectId _id PK
        String agentId UK
        String name
        String osType
        String apiKeyHash
        Number paperWidthMm
        String status
        Array queues
        Date lastHeartbeatAt
        Boolean active
    }

    PRINT_JOBS {
        ObjectId _id PK
        ObjectId orderId FK
        String purpose
        String agentId FK
        String queueName
        Object payload
        String status
        String failureReason
        Number attempts
        Date createdAt
        Date processedAt
    }

    AUDIT_LOGS {
        ObjectId _id PK
        String category
        String level
        String action
        ObjectId actorUserId FK
        String actorRole
        String targetEntity
        String targetId
        Object details
        Date createdAt
    }

    CATEGORIES ||--o{ PRODUCTS : "agrupa"
    PRODUCTS }o--o{ FLAVORS : "vincula"
    PRODUCTS }o--o{ EXTRAS : "vincula"
    PRODUCTS ||--o{ ORDERS : "referenciado em items"
    ORDERS ||--|{ PAYMENTS : "possui"
    ORDERS ||--o{ PRINT_JOBS : "gera"
    DAILY_COUNTERS ||--o{ ORDERS : "numera diariamente"
    PRINT_AGENTS ||--o{ PRINT_JOBS : "processa"
    SYSTEM_SETTINGS }o--o{ PRINT_AGENTS : "roteia destinos"
    USERS ||--o{ PAYMENTS : "confirma dinheiro"
    USERS ||--o{ SYSTEM_SETTINGS : "atualiza como root"
    USERS ||--o{ AUDIT_LOGS : "origina eventos"
```

## 5.2. Projeção de Dados: MongoDB, Redis e Elasticsearch

```mermaid
flowchart LR
    subgraph MongoDB["MongoDB - Fonte Única da Verdade"]
        Cat["Categories"]
        Prod["Products"]
        Flav["Flavors"]
        Ext["Extras"]
        Ops["Orders / Payments / PrintJobs / Settings / Logs"]
    end

    subgraph Redis["Redis - Cache Prioritário de Itens"]
        Keys["catalog:categories / products / flavors / extras - TTL 5 min"]
    end

    subgraph Elastic["Elasticsearch - Motor de Busca Textual"]
        Idx["Índice mgz_catalog_items"]
    end

    Cat -->|"Cache-Aside + Invalidação imediata + Sync 5 min"| Keys
    Prod -->|"Cache-Aside + Invalidação imediata + Sync 5 min"| Keys
    Flav -->|"Cache-Aside + Invalidação imediata + Sync 5 min"| Keys
    Ext -->|"Cache-Aside + Invalidação imediata + Sync 5 min"| Keys

    Cat -->|"Sync assíncrono até 5 s + Reconciliação 15 min"| Idx
    Prod -->|"Sync assíncrono até 5 s + Reconciliação 15 min"| Idx
    Flav -->|"Sync assíncrono até 5 s + Reconciliação 15 min"| Idx
    Ext -->|"Sync assíncrono até 5 s + Reconciliação 15 min"| Idx
```

---

## Uso de Inteligência Artificial (Entrega 3)

Na versão inicial foi utilizado o modelo Gemini para revisão da estrutura inicial do banco de dados e geração do diagrama DBML. Na atualização atual, o modelo Gemini foi utilizado para expandir o modelo de dados em conformidade total com [1 - Descrição](https://github.com/marcosolenka/MGZ/wiki/1-%E2%80%90-Descri%C3%A7%C3%A3o) e [2 - Diagramas de Atividades](https://github.com/marcosolenka/MGZ/wiki/2-%E2%80%90-Diagramas-de-Atividades), adicionando as coleções operacionais e técnicas do MongoDB, o modelo de chaves do Redis, o índice do Elasticsearch e os diagramas em Mermaid.
