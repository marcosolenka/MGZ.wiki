# Vídeo de Apresentação

[Assistir ao vídeo de apresentação](https://www.youtube.com/watch?v=RDJWe8i22O0)

---

# Diagramas de Atividades por Módulo

Esta página descreve os fluxos de processo (diagramas de atividades) de todos os módulos definidos em [1 - Descrição](https://github.com/marcosolenka/MGZ/wiki/1-%E2%80%90-Descri%C3%A7%C3%A3o), contemplando o ciclo completo do pedido, a arquitetura de dados (**MongoDB**, **Redis** e **Elasticsearch**), os modos de operação da cozinha (**Impressora Térmica**, **Tela KDS** ou **Híbrido**), a chamada de senhas e as operações administrativas e técnicas.

| Seção | Módulo | Principais Requisitos e Regras Cobertos |
| --- | --- | --- |
| **1** | **Módulo Cliente (Totem e Busca)** | RF01–RF11, RF40, RN01–RN04, RN06, RN08, RN10, RN11, RN14, RN15 |
| **2** | **Módulo Caixa (Atendimento de Balcão)** | RF12, RF23–RF27, RN05, RN07, RN08, RN10, RN11, RN13 |
| **3** | **Módulo Tela da Cozinha (KDS)** | RF37–RF39, RNF04, RNF09, RN06, RN08, RN11, RN12, RN13 |
| **4** | **Módulo Painel de Senhas (Retirada)** | RF28, RF29, RNF04, RNF06, RN07, RN08 |
| **5** | **Módulo Administrativo (Cardápio, Usuários e Indicadores)** | RF12–RF22, RF40, RNF08, RN09, RN14, RN15 |
| **6** | **Módulo Root (Configuração e Implantação)** | RF12, RF30–RF36, RNF04, RNF07, RNF08, RN09, RN10, RN11 |
| **7** | **Visão Transversal (Ciclo do Pedido e Sincronização de Dados)** | RN05, RN07, RN08, RN11, RN14, RN15 |

---

## 1. Módulo Cliente — Totem de Autoatendimento e Busca de Itens

Este fluxo descreve toda a jornada do cliente no totem: carregamento do catálogo com consulta prioritária ao **Redis**, busca textual via **Elasticsearch**, personalização, gestão do carrinho, controle de inatividade, validação de estoque concorrente, CPF opcional (LGPD), pagamento (TEF/PIX ou Dinheiro) e encaminhamento para impressão e/ou Tela da Cozinha (KDS).

```mermaid
flowchart TD
    Start(["Início - Tela Inicial do Totem"]) --> Modo{"Como localizar o item?"}

    Modo -->|"Navegar por Categorias"| CacheCheck{"Catálogo disponível no Redis?"}
    CacheCheck -->|"Sim - Cache Hit"| RetornaCat["Exibir categorias e produtos do Redis"]
    CacheCheck -->|"Não - Cache Miss ou Falha"| LerMongoCat["Consultar catálogo no MongoDB"]
    LerMongoCat --> SalvaRedis["Armazenar no Redis com TTL de 5 min"]
    SalvaRedis --> RetornaCat

    Modo -->|"Busca Textual"| EsCheck{"Elasticsearch disponível?"}
    EsCheck -->|"Sim"| BuscaES["Pesquisar no índice do Elasticsearch"]
    EsCheck -->|"Não - Fallback"| BuscaMongo["Pesquisar diretamente no MongoDB"]
    BuscaES --> RetornaCat
    BuscaMongo --> RetornaCat

    RetornaCat --> Idle{"Inatividade por 60 segundos?"}
    Idle -->|"Sim"| Regressiva{"Confirmou em 15 segundos?"}
    Regressiva -->|"Não - Expirou"| LimpaSessao["Limpar carrinho e CPF e voltar à Tela Inicial"]
    LimpaSessao --> Start
    Regressiva -->|"Sim"| SelecionaItem
    Idle -->|"Não"| SelecionaItem["Selecionar produto, tamanho, sabores e adicionais"]

    SelecionaItem --> Carrinho["Adicionar ou editar itens no carrinho"]
    Carrinho --> AcaoCar{"Ação do cliente"}
    AcaoCar -->|"Continuar comprando"| Modo
    AcaoCar -->|"Cancelar pedido"| LimpaSessao
    AcaoCar -->|"Revisar e confirmar"| ValidaEstoque{"Todos os itens disponíveis no estoque?"}

    ValidaEstoque -->|"Não - Esgotado"| AlertaEsgotado["Exibir alerta, remover item esgotado e retornar ao carrinho"]
    AlertaEsgotado --> Carrinho
    ValidaEstoque -->|"Sim"| CpfOpt{"Informar CPF na nota?"}

    CpfOpt -->|"Sim"| ValidaCpf{"CPF válido?"}
    ValidaCpf -->|"Não"| CpfOpt
    ValidaCpf -->|"Sim"| FormaPag
    CpfOpt -->|"Não"| FormaPag{"Selecionar forma de pagamento"}

    FormaPag -->|"Cartão TEF ou PIX"| ProcTEF["Processar transação TEF ou PIX"]
    ProcTEF --> Aprovado{"Pagamento aprovado?"}
    Aprovado -->|"Não ou Timeout"| RetornoPag["Exibir aviso e oferecer nova tentativa"]
    RetornoPag --> FormaPag
    Aprovado -->|"Sim"| GravaPago["Persistir pedido no MongoDB com status 'Em Preparo' e gerar senha"]

    FormaPag -->|"Dinheiro"| GravaPend["Persistir pedido no MongoDB com status 'Pendente' e gerar senha"]
    GravaPend --> CupomDinheiro["Imprimir cupom cliente com orientação de pagamento no caixa"]
    CupomDinheiro --> LimpaFim["Limpar CPF e carrinho e retornar à Tela Inicial"]

    GravaPago --> ModoCozinha{"Modo da cozinha configurado pelo Root"}
    ModoCozinha -->|"Impressora Térmica"| EnviaPrintCoz["Gerar PrintJob da comanda de cozinha sem CPF"]
    ModoCozinha -->|"Tela da Cozinha KDS"| ExibeKDS["Disponibilizar pedido automaticamente na Tela KDS sem CPF"]
    ModoCozinha -->|"Híbrido"| AmbosCoz["Disponibilizar na Tela KDS e gerar PrintJob da cozinha"]

    EnviaPrintCoz --> FalhaCoz{"Falha ou falta de papel na cozinha?"}
    AmbosCoz --> FalhaCoz
    ExibeKDS --> PrintCliente
    FalhaCoz -->|"Sim"| PrintClienteAlerta["Imprimir cupom cliente com alerta para entrega ao atendente"]
    FalhaCoz -->|"Não"| PrintCliente["Imprimir cupom cliente com senha e comprovante"]

    PrintCliente --> FalhaCli{"Sem bobina na impressora do cliente?"}
    PrintClienteAlerta --> FalhaCli
    FalhaCli -->|"Sim"| AvisoCaixa["Exibir aviso na tela para retirar cupom no caixa"]
    FalhaCli -->|"Não"| ExibeSenha["Exibir senha na tela do totem"]
    AvisoCaixa --> LimpaFim
    ExibeSenha --> LimpaFim
    LimpaFim --> FimAtend(["Fim do Atendimento"])
```

### Detalhamento do Processo
O atendimento inicia na tela vertical do totem (modo Kiosk). As leituras de catálogo consultam prioritariamente o **Redis** (RN14, TTL de 5 minutos) e as buscas textuais utilizam o **Elasticsearch** (RF40, RN15), ambos com fallback automático para o **MongoDB**. Durante qualquer etapa de navegação, a regra de inatividade de 60s + 15s (RN01) limpa carrinho e CPF automaticamente. Na confirmação, o sistema revalida o estoque (RN02), valida eventual CPF (RF07, RN06) e processa o pagamento (RF08). Pedidos pagos eletronicamente entram imediatamente como `Em Preparo` (RN08) e seguem o modo de saída configurado para a cozinha (`Impressora Térmica`, `Tela da Cozinha (KDS)` ou `Híbrido` — RN11). Pedidos em dinheiro ficam `Pendente` até confirmação no caixa.

### Atores e Responsabilidades
* **Cliente:** Navega ou pesquisa produtos, personaliza sabores/extras, revisa o carrinho, opcionalmente informa o CPF, realiza o pagamento e retira a senha.
* **Totem (Frontend React):** Apresenta interface touchscreen em modo Kiosk, controla temporizador de inatividade, exibe alertas de estoque/bobina e limpa dados sensíveis ao encerrar.
* **Backend PHP:** Orquestra leituras em Redis/Elasticsearch/MongoDB, valida estoque e CPF, integra TEF/PIX, gera senha sequencial diária e enfileira `PrintJobs` conforme roteamento ativo.
* **Agente Local de Impressão (CUPS / Print Spooler):** Consome trabalhos de impressão via HTTPS, imprime cupons/comandas ESC/POS e reporta confirmação (`PRINTED`/`FAILED`) e falta de bobina.

---

## 2. Módulo Caixa — Atendimento de Balcão, Pagamento em Dinheiro e Entrega

Este fluxo retrata as operações do operador com perfil `caixa`: recebimento/cancelamento de pedidos pendentes em dinheiro, acompanhamento e avanço de status de preparo/entrega (via código de barras ou manual), consulta de CPF para nota fiscal e reimpressão de comprovantes.

```mermaid
flowchart TD
    Start(["Início - Acesso ao Módulo Caixa"]) --> Login["Autenticar usuário com perfil 'caixa'"]
    Login --> AuthOK{"Credenciais e perfil válidos?"}
    AuthOK -->|"Não"| ErroAuth["Negar acesso e registrar tentativa no log"]
    ErroAuth --> Login
    AuthOK -->|"Sim"| MenuCaixa{"Selecionar operação no Caixa"}

    MenuCaixa -->|"Pagamentos em Dinheiro"| ListaPend["Consultar pedidos com pagamento 'Pendente' por senha"]
    ListaPend --> DecisaoDin{"Cliente efetuou pagamento?"}
    DecisaoDin -->|"Não - Desistência"| VerificaPend1{"Pedido ainda está 'Pendente'?"}
    VerificaPend1 -->|"Sim"| CancelaPed["Cancelar pedido e registrar auditoria"]
    VerificaPend1 -->|"Não"| BloqueiaDup["Impedir alteração duplicada"]

    DecisaoDin -->|"Sim - Recebido"| VerificaPend2{"Pedido ainda está 'Pendente'?"}
    VerificaPend2 -->|"Não"| BloqueiaDup
    VerificaPend2 -->|"Sim"| ConfirmaPag["Confirmar pagamento com data/hora e alterar status para 'Em Preparo'"]
    ConfirmaPag --> LiberaCoz{"Modo da cozinha ativo"}
    LiberaCoz -->|"Impressora Térmica"| PrintCoz["Gerar PrintJob da comanda da cozinha"]
    LiberaCoz -->|"Tela da Cozinha KDS"| MostraKDS["Liberar pedido na Tela KDS e no Painel de Senhas"]
    LiberaCoz -->|"Híbrido"| AmbosLib["Liberar na Tela KDS, no Painel e gerar PrintJob da cozinha"]

    MenuCaixa -->|"Chamada e Entrega"| AcaoStatus{"Tipo de acionamento"}
    AcaoStatus -->|"Leitura de Código de Barras"| LerStatus{"Status atual do pedido"}
    AcaoStatus -->|"Acionamento Manual"| LerStatus
    LerStatus -->|"Em Preparo"| MarcaPronto["Alterar para 'Pronto' de forma idempotente e chamar no Painel"]
    LerStatus -->|"Pronto"| OpcaoPronto{"Ação desejada"}
    OpcaoPronto -->|"Marcar como Entregue"| MarcaEntregue["Alterar para 'Entregue' e remover do Painel de Senhas"]
    OpcaoPronto -->|"Rechamar Senha"| Rechamada["Disparar novo alerta visual e sonoro no Painel"]

    MenuCaixa -->|"Consulta CPF ou Reimpressão"| BuscaPago["Localizar pedido pago por senha"]
    BuscaPago --> AcaoExtra{"Ação"}
    AcaoExtra -->|"Visualizar CPF"| ExibeCPF["Exibir CPF informado para emissão de nota fiscal"]
    AcaoExtra -->|"Reimprimir Cupom ou Comanda"| GeraReprint["Gerar PrintJob para destino de reimpressão configurado"]

    CancelaPed --> Fim(["Fim da Operação"])
    BloqueiaDup --> Fim
    PrintCoz --> Fim
    MostraKDS --> Fim
    AmbosLib --> Fim
    MarcaPronto --> Fim
    MarcaEntregue --> Fim
    Rechamada --> Fim
    ExibeCPF --> Fim
    GeraReprint --> Fim
```

### Detalhamento do Processo
O operador autenticado com perfil `caixa` (RF12, RNF04) gerencia pedidos em dinheiro pendentes garantindo confirmação ou cancelamento único (RF23–RF25, RN05). Ao confirmar o recebimento, o pedido avança automaticamente para `Em Preparo` (RN08), sendo liberado no Painel de Senhas e enviado à cozinha conforme o modo configurado (RN11). O módulo também permite avançar pedidos (`Em Preparo` → `Pronto` → `Entregue`) via leitor de código de barras ou manualmente (RF26), respeitando sincronização idempotente com a Tela da Cozinha (RN13), além de consultar CPF e reimprimir comandas/cupons de pedidos pagos (RF27).

### Atores e Responsabilidades
* **Operador de Caixa:** Recebe pagamentos em dinheiro, confirma ou cancela pendências, consulta CPF para nota fiscal, realiza reimpressões e dá baixa nas entregas.
* **Módulo Caixa (Frontend React):** Lista pendências e pedidos ativos, recebe leitura de código de barras e reflete em tempo real atualizações vindas da cozinha.
* **Backend PHP:** Valida perfil `caixa`, garante atomicidade na confirmação de pagamento (RN05) e idempotência na mudança de status (RN13), registra auditoria (RNF08) e dispara `PrintJobs`.

---

## 3. Módulo Tela da Cozinha (KDS — Kitchen Display System)

Este fluxo descreve o funcionamento opcional do tablet ou monitor na cozinha quando o estabelecimento opera no modo `Tela da Cozinha (KDS)` ou `Híbrido`, substituindo ou complementando a impressão em papel da comanda de produção.

```mermaid
flowchart TD
    Start(["Início - Inicialização do Terminal KDS"]) --> AuthKDS["Autenticar terminal na rede local via API Key"]
    AuthKDS --> ModoAtivo{"Modo da cozinha inclui KDS?"}
    ModoAtivo -->|"Não - Apenas Impressora"| AvisoInativo["Exibir aviso de KDS desativado nas configurações Root"]
    ModoAtivo -->|"Sim - KDS ou Híbrido"| SyncLoop["Consultar pedidos pagos com status 'Em Preparo' automaticamente"]

    SyncLoop --> Filtro["Filtrar apenas pedidos pagos, ocultar CPF e ordenar em FIFO"]
    Filtro --> NovoPed{"Chegou novo pedido na fila?"}
    NovoPed -->|"Sim"| AlertaKDS["Exibir card com senha, tempo e itens e emitir alerta visual/sonoro"]
    NovoPed -->|"Não"| AtualizaTempo["Atualizar fila e destaque progressivo por tempo de espera"]

    AlertaKDS --> AcaoOp{"Ação do operador da cozinha"}
    AtualizaTempo --> AcaoOp

    AcaoOp -->|"Aguardar atualização"| SyncLoop
    AcaoOp -->|"Toque ou clique em 'Pronto'"| VerificaStatus{"Pedido ainda está 'Em Preparo'?"}
    VerificaStatus -->|"Sim"| MarcaPronto["Alterar status para 'Pronto' e notificar Painel de Senhas e Caixa"]
    VerificaStatus -->|"Não - Já atualizado pelo Caixa"| IgnoraDup["Sincronizar estado sem duplicar chamada no Painel"]
    MarcaPronto --> MoveHist["Remover da fila ativa e mover para Histórico Recente"]
    IgnoraDup --> MoveHist

    AcaoOp -->|"Abrir Histórico Recente"| ListaHist["Exibir pedidos recém-finalizados"]
    ListaHist --> Reverter{"Reverter acionamento acidental?"}
    Reverter -->|"Não"| SyncLoop
    Reverter -->|"Sim"| ChecaEntregue{"Pedido já foi 'Entregue'?"}
    ChecaEntregue -->|"Sim"| BloqueiaRev["Impedir reversão de pedido já entregue"]
    ChecaEntregue -->|"Não"| VoltaPreparo["Retornar status para 'Em Preparo' e recolocar na fila ativa"]

    MoveHist --> SyncLoop
    BloqueiaRev --> SyncLoop
    VoltaPreparo --> SyncLoop
```

### Detalhamento do Processo
A Tela da Cozinha (KDS) opera em tablet ou monitor dedicado, autenticada na rede local via `API Key` sem exigir login humano contínuo (RF38, RNF04). Apenas pedidos com pagamento aprovado (`Em Preparo`) aparecem na fila — pedidos em dinheiro pendentes ficam ocultos até a confirmação do caixa (RN12) —, ordenados cronologicamente (FIFO) e sem exibição do CPF do cliente (RN06). Ao concluir a montagem, o operador toca/clica em `Pronto`, disparando a chamada no Painel de Senhas de forma idempotente com o Caixa (RF39, RN08, RN13). Caso haja toque acidental, o pedido pode ser revertido pelo histórico recente enquanto não estiver `Entregue`.

### Atores e Responsabilidades
* **Operador da Cozinha:** Acompanha os tickets digitais em ordem FIFO, monta os produtos conforme sabores/tamanhos/adicionais detalhados e marca os pedidos como `Pronto`.
* **Tela da Cozinha (Frontend React KDS):** Mantém atualização automática, emite alertas visuais/sonoros, destaca pedidos por tempo de espera (RNF09) e disponibiliza o histórico recente.
* **Backend PHP:** Fornece a fila filtrada sem CPF, valida `API Key` na LAN e assegura sincronização idempotente entre KDS, Caixa e Painel de Senhas.

---

## 4. Módulo Painel de Senhas — Tela de Retirada

Este fluxo ilustra a operação autônoma da TV ou monitor instalado no salão para acompanhamento e retirada de pedidos pelos clientes.

```mermaid
flowchart TD
    Start(["Início - Inicialização do Painel de Senhas"]) --> AuthPainel["Autenticar terminal na rede local via API Key"]
    AuthPainel --> Poll["Consultar automaticamente pedidos ativos no Backend"]

    Poll --> Filtra["Excluir pedidos 'Pendente' em dinheiro e 'Entregue'"]
    Filtra --> Separa["Separar senhas em 'Em Preparo' e 'Prontos para Retirada'"]
    Separa --> NovaChamada{"Há nova senha em 'Pronto' ou rechamada?"}

    NovaChamada -->|"Sim"| Destaque["Exibir senha em destaque ampliado e emitir alerta sonoro"]
    NovaChamada -->|"Não"| AtualizaTela["Atualizar listagem na tela"]

    Destaque --> ChecaTempo{"Pedido 'Pronto' exibido há mais de 5 minutos?"}
    AtualizaTela --> ChecaTempo

    ChecaTempo -->|"Sim"| AutoEntrega["Marcar automaticamente como 'Entregue' e remover do painel"]
    ChecaTempo -->|"Não"| ChecaBaixa{"Baixa manual ou por código de barras no Caixa?"}
    ChecaBaixa -->|"Sim"| RemovePainel["Remover senha imediatamente do painel"]
    ChecaBaixa -->|"Não"| Poll

    AutoEntrega --> Poll
    RemovePainel --> Poll
```

### Detalhamento do Processo
O Painel de Senhas é exibido em TV/monitor no salão em modo autônomo na rede local (RF28, RF29, RNF04), com alto contraste, tipografia ampliada e alerta sonoro ao chamar uma senha (RNF06). Pedidos com pagamento em dinheiro pendente nunca são exibidos (RN07). Assim que um pedido passa para `Pronto` (via KDS ou Caixa), a senha ganha destaque visual e sonoro. A senha é removida automaticamente quando marcada como `Entregue` no Caixa ou após 5 minutos de exibição em estado `Pronto` (RN07, RN08).

### Atores e Responsabilidades
* **Cliente (Salão):** Acompanha sua senha no monitor e dirige-se ao balcão de retirada quando chamada.
* **Painel de Senhas (Frontend React):** Atualiza periodicamente ou em tempo real sem intervenção humana, gerencia destaque visual e reproduz sinal sonoro.
* **Backend PHP:** Fornece apenas senhas elegíveis, registra timestamps de chamada e aplica a expiração automática de 5 minutos (RN08).

---

## 5. Módulo Administrativo — Gestão de Cardápio, Usuários e Indicadores

O módulo administrativo (acessível por perfis `admin` e `root`) divide-se em dois fluxos principais: a **gestão do cardápio com sincronização automática de cache e busca** e a **gestão de usuários, dashboards e relatórios**.

### 5.1. Gestão de Cardápio e Sincronização de Dados (MongoDB → Redis e Elasticsearch)

```mermaid
flowchart TD
    Start(["Início - Painel Administrativo"]) --> Login["Autenticar usuário com perfil 'admin' ou 'root'"]
    Login --> AuthOK{"Autenticado e autorizado?"}
    AuthOK -->|"Não"| Nega["Negar acesso e registrar log"]
    Nega --> Login
    AuthOK -->|"Sim"| AcaoCard{"Selecionar ação no Cardápio"}

    AcaoCard -->|"Pesquisar itens"| BuscaAdm["Consultar índice do Elasticsearch com fallback MongoDB"]
    BuscaAdm --> AcaoCard

    AcaoCard -->|"Cadastrar ou Editar"| Form["Preencher dados de categoria, produto, sabor ou adicional"]
    Form --> Valida{"Dados válidos?"}
    Valida -->|"Não"| Form
    Valida -->|"Sim"| Persiste["Persistir alteração no MongoDB como fonte da verdade"]

    AcaoCard -->|"Alterar Disponibilidade"| ToggleDisp["Marcar item ou sabor como 'Disponível' ou 'Indisponível' no MongoDB"]
    ToggleDisp --> SyncPos

    AcaoCard -->|"Remover Produto"| TemPedido{"Produto já foi usado em algum pedido?"}
    TemPedido -->|"Sim"| Inativa["Inativar produto preservando histórico no MongoDB"]
    TemPedido -->|"Não"| Exclui["Excluir produto permanentemente do MongoDB"]
    Inativa --> SyncPos
    Exclui --> SyncPos

    Persiste --> SyncPos["Registrar trilha de auditoria da operação"]
    SyncPos --> InvRedis["Invalidar ou atualizar imediatamente chaves afetadas no Redis"]
    SyncPos --> SyncES["Disparar sincronização assíncrona no Elasticsearch em até 5 segundos"]

    InvRedis --> Rotinas["Rotinas periódicas: Redis TTL 5 min e Reconciliação Elasticsearch 15 min"]
    SyncES --> Rotinas
    Rotinas --> Fim(["Cardápio Atualizado no Totem e na Busca"])
```

### 5.2. Gestão de Usuários, Dashboards e Relatórios

```mermaid
flowchart TD
    Start(["Início - Gestão e Indicadores"]) --> Modulo{"Selecionar funcionalidade"}

    Modulo -->|"Gerenciamento de Usuários"| AcaoUsr["Cadastrar, editar ou inativar usuário"]
    AcaoUsr --> ChecaRoot{"Alvo é conta 'root' e operador é 'admin'?"}
    ChecaRoot -->|"Sim"| BloqueiaRoot["Bloquear visualização, edição ou exclusão de conta root"]
    ChecaRoot -->|"Não"| SalvaUsr["Salvar alterações com senha criptografada no MongoDB e auditar"]

    Modulo -->|"Dashboards"| FiltroDash["Definir período e filtros de análise"]
    FiltroDash --> ConsultaDash["Agregar vendas, faturamento, itens mais vendidos e meios de pagamento no MongoDB"]
    ConsultaDash --> ExibeDash["Renderizar gráficos e indicadores no painel"]

    Modulo -->|"Relatórios"| FiltroRel["Selecionar intervalo de datas e tipo de relatório"]
    FiltroRel --> ConsultaRel["Processar histórico de pedidos e faturamento no MongoDB"]
    ConsultaRel --> Formato{"Formato de exportação"}
    Formato -->|"PDF"| GeraPDF["Gerar e baixar relatório em PDF"]
    Formato -->|"CSV"| GeraCSV["Gerar e baixar relatório em CSV"]

    BloqueiaRoot --> Fim(["Fim da Operação"])
    SalvaUsr --> Fim
    ExibeDash --> Fim
    GeraPDF --> Fim
    GeraCSV --> Fim
```

### Detalhamento do Processo
Após autenticação com validação de perfil (RF12, RNF04), o administrador gerencia categorias, produtos, sabores, tamanhos, complementos e disponibilidade (RF13–RF19), utilizando busca via **Elasticsearch** (RF40). Produtos vinculados a pedidos anteriores só podem ser inativados para preservar o histórico imutável (RF16, RF17). Toda gravação no **MongoDB** registra trilha de auditoria (RNF08), invalida/atualiza imediatamente o **Redis** (RN14, além do TTL de 5 minutos) e dispara atualização assíncrona no **Elasticsearch** em até 5 segundos (RN15, além da reconciliação periódica a cada 15 minutos). Na gestão de usuários (RF22), contas `admin` ficam impedidas de visualizar ou alterar contas `root` (RN09). Dashboards (RF20) e relatórios PDF/CSV (RF21) consolidam indicadores diretamente a partir do histórico persistido no MongoDB.

### Atores e Responsabilidades
* **Administrador (`admin` / `root`):** Mantém o cardápio atualizado, controla disponibilidade de estoque, gerencia usuários `admin`/`caixa` e acompanha indicadores/relatórios.
* **Backend PHP:** Valida permissões por perfil, aplica regras de exclusão vs. inativação, grava auditoria, invalida cache no Redis e dispara sincronização no Elasticsearch.
* **MongoDB / Redis / Elasticsearch:** Atuam respectivamente como banco principal (*source of truth*), camada de cache rápido e motor de busca indexado.

---

## 6. Módulo Root — Configuração Técnica, Roteamento e Implantação

Este fluxo apresenta as atividades exclusivas do perfil `root` responsáveis pela implantação técnica do estabelecimento, integrações financeiras, gestão de impressoras/agentes, modo de operação da cozinha, chaves de terminais, diagnóstico e backups.

```mermaid
flowchart TD
    Start(["Início - Acesso ao Módulo Root"]) --> Login["Autenticar usuário com perfil 'root'"]
    Login --> AuthOK{"Perfil é 'root'?"}
    AuthOK -->|"Não"| Nega["Retornar acesso negado e registrar log de segurança"]
    Nega --> Fim
    AuthOK -->|"Sim"| Opcao{"Selecionar área de configuração"}

    Opcao -->|"Identidade Visual"| IdVisual["Atualizar nome do estabelecimento e logotipo do totem e painel"]
    Opcao -->|"API TEF e PIX"| ConfPag["Cadastrar endpoint, tokens e ambiente com criptografia e testar conexão"]

    Opcao -->|"Impressoras e Roteamento"| Agentes["Cadastrar agentes locais e monitorar filas CUPS/Spooler via heartbeat"]
    Agentes --> RotaPrint["Mapear destinos: Cliente, Cozinha opcional se KDS e Reimpressão Caixa"]
    RotaPrint --> TestePrint["Disparar impressão de teste"]

    Opcao -->|"Parâmetros e Chaves"| Params["Configurar timeout RN01, tempo painel RN08, CPF e modo da cozinha"]
    Params --> ValidaModo{"Ao menos um canal de cozinha ativo?"}
    ValidaModo -->|"Não"| ErroModo["Exigir Impressora Térmica, Tela KDS ou Híbrido"]
    ValidaModo -->|"Sim"| Keys["Gerar ou rotacionar API Keys de Totem, Painel e KDS criptografadas"]

    Opcao -->|"Logs e Diagnóstico"| Logs["Consultar logs técnicos de TEF/PIX, impressoras e erros sem dados sensíveis"]

    Opcao -->|"Backup Manual"| GeraBkp["Executar backup compactado do MongoDB sob demanda"]
    GeraBkp --> BaixaBkp["Disponibilizar download e registrar evento na auditoria"]

    IdVisual --> Audita["Persistir configurações e registrar trilha de auditoria"]
    ConfPag --> Audita
    TestePrint --> Audita
    Keys --> Audita
    Logs --> Fim(["Fim da Operação"])
    BaixaBkp --> Fim
    Audita --> Fim
    ErroModo --> Params
```

### Detalhamento do Processo
O módulo `root` centraliza toda a parametrização técnica do ambiente (RF30–RF36). Garante a existência de ao menos uma conta `root` ativa e o armazenamento criptografado de credenciais e `API Keys`, nunca retornadas em texto aberto (RN09). Permite definir se a cozinha operará com `Impressora Térmica`, `Tela da Cozinha (KDS)` ou `Híbrido` (RF33, RN11), tornando opcional o roteamento de impressora de cozinha no modo exclusivo KDS (RF35, RN10). Também monitora agentes locais de impressão via *heartbeat* (RF32), disponibiliza logs sanitizados de diagnóstico (RF34, RNF08) e gera backups manuais do MongoDB sob demanda (RF36), complementando o backup automático diário (RNF07).

### Atores e Responsabilidades
* **Usuário Root (`root`):** Executa implantação inicial, parametriza integrações de pagamento e impressão, define modo da cozinha, rotaciona chaves de acesso e gera backups.
* **Backend PHP:** Restringe acesso estritamente ao perfil `root`, criptografa segredos, valida regras operacionais (RN09–RN11), registra auditoria e executa dump do MongoDB.
* **Agentes Locais de Impressão:** Reportam filas locais (CUPS/Print Spooler) e status de bobina via *heartbeat* usando seu `agentId` e `API Key`.

---

## 7. Visão Transversal — Ciclo de Vida do Pedido e Sincronização de Dados

Para consolidar a integração entre todos os módulos, os diagramas abaixo sintetizam a **máquina de estados do pedido** e a **arquitetura de sincronização entre MongoDB, Redis e Elasticsearch**.

### 7.1. Ciclo de Vida do Pedido entre Módulos

```mermaid
stateDiagram-v2
    state "Pendente (Dinheiro)" as Pendente
    state "Em Preparo" as EmPreparo
    state "Pronto para Retirada" as Pronto
    state "Entregue" as Entregue
    state "Cancelado" as Cancelado

    [*] --> Pendente : Totem - Pagamento em Dinheiro
    [*] --> EmPreparo : Totem - Cartão TEF ou PIX aprovado

    Pendente --> Cancelado : Caixa cancela por desistência (RN05)
    Pendente --> EmPreparo : Caixa confirma pagamento (RF24 / RN08)

    EmPreparo --> Pronto : KDS, código de barras ou Caixa (RN08 / RN13)
    Pronto --> EmPreparo : Reversão acidental no Histórico KDS (RF39)
    Pronto --> Entregue : 2ª leitura código de barras, Caixa ou 5 min no Painel (RN08)

    Entregue --> [*]
    Cancelado --> [*]
```

### 7.2. Fluxo de Leitura, Escrita e Sincronização (MongoDB, Redis e Elasticsearch)

```mermaid
flowchart LR
    subgraph Operacoes["Operações da Aplicação"]
        Leitura["Totem e Painel - Leitura e Busca"]
        Escrita["Módulo Admin - Escrita RF13 a RF19"]
    end

    subgraph Dados["Camada de Dados, Cache e Busca"]
        Redis[("Redis - Cache em Memória")]
        ES[("Elasticsearch - Índice de Busca")]
        Mongo[("MongoDB - Fonte da Verdade")]
    end

    Leitura -->|"1. Consulta prioritária de itens"| Redis
    Redis -->|"2. Cache Miss ou Falha"| Mongo
    Mongo -->|"3. Popula cache - TTL 5 min"| Redis

    Leitura -->|"Busca textual RF40"| ES
    ES -->|"Fallback se indisponível"| Mongo

    Escrita -->|"Persistência principal"| Mongo
    Mongo -->|"Invalidação imediata + Sync 5 min"| Redis
    Mongo -->|"Sync assíncrono até 5 s + Reconciliação 15 min"| ES
```

---

## Uso de Inteligência Artificial (Entrega 2)

Na entrega original não havia sido utilizada inteligência artificial. Na revisão atual, foi utilizado o modelo Gemini para reestruturar e alinhar os diagramas de atividades em Markdown/Mermaid com todos os módulos, requisitos e regras de negócio definidos em [1 - Descrição](https://github.com/marcosolenka/MGZ/wiki/1-%E2%80%90-Descri%C3%A7%C3%A3o).
