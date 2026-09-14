Video de Apresentação: https://www.youtube.com/watch?v=RDJWe8i22O0
## 1. Pedido

Este fluxo descreve o ciclo de autoatendimento no totem, desde a escolha inicial dos itens até o processamento do pagamento e a emissão dos comprovantes.

<img width="6590" height="400" alt="pedido" src="https://github.com/user-attachments/assets/152184d4-1cf3-43fe-a45d-0d24535fec87" />
<a target="_blank" href="https://github.com/user-attachments/assets/152184d4-1cf3-43fe-a45d-0d24535fec87">Fluxo Pedido</a>

### Detalhamento do Processo
Este diagrama representa o fluxo do processo de pedido, considerando as interações entre o cliente, o totem e o sistema.

### Atores e Responsabilidades
## Cliente:
Interage diretamente com a interface do totem para navegar no catálogo, customizar os produtos (categoria, sabor, tamanho e complementos), revisar o pedido e realizar o pagamento.

## Totem:
Atua como ponto de contato visual e físico; exibe telas interativas, comunica as ações do usuário ao backend, integra com o terminal de pagamento e imprime os comprovantes.

## Sistema:
Gerencia a lógica de negócio, busca catálogo e preços, processa regras de customização e comunica com terminal de pagamento.

## 2. Cadastro de produto
Este diagrama detalha o processo de cadastro de produto no sistema.

<img width="4046" height="400" alt="cadastro-produto" src="https://github.com/user-attachments/assets/6c4d0a82-e570-4017-8630-691f8dccfdda" />
<a target="_blank" href="https://github.com/user-attachments/assets/6c4d0a82-e570-4017-8630-691f8dccfdda">Fluxo Cadastro de Produto</a>

### Atores e Responsabilidades
## Adiministrador:
Faz a autenticação no sistema e efetua o cadastro e edição do produto.

## Sistema:
Faz o processamento e tratamento dos dados. Após finalização do cadastro/edição, realiza o registro do cadastro.

## 3. Indicadores

Este diagrama detalha o processo de visualização de indicadores no sistema.

<img width="4824" height="400" alt="indicadores" src="https://github.com/user-attachments/assets/22c9a62a-c4fe-4527-9c3b-3a52ef13b4a9" />
<a target="_blank" href="https://github.com/user-attachments/assets/22c9a62a-c4fe-4527-9c3b-3a52ef13b4a9">Fluxo de Indicadores</a>

### Atores e Responsabilidades
## Adimistrador:
Faz a autenticação no sistema e visualiza os indicadores cadastrados no sistema.

## Sistema:
Realiza o tratamento dos filtros aplicados e exibe o indicador em forma de relatório/dashboard.