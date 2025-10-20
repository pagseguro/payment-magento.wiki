# Configuração

## Acesso à Configuração de Pagamento

No painel administrativo, acesse as configurações de pagamento.

### Etapas

Acessar Menu de Configuração

#### Lojas
> Menu

![image](https://user-images.githubusercontent.com/1786389/227222202-856ed93b-0789-4636-ab37-ee2d2e89a025.png)

#### Acessar Menu de Formas de Pagamento

> Lojas → Vendas → Formas de Pagamento

![image](https://user-images.githubusercontent.com/1786389/227228493-57ef9442-bad0-45f8-be07-497d8c913492.png)

#### Acessar Menu do PagBank

> Lojas → Vendas → Formas de Pagamento → Configurar

![image](https://github.com/pagseguro/payment-magento/assets/1786389/cd1cf6d2-181a-42d5-906b-d3c597cf9699)

## Credenciais

Defina a relação entre sua loja e nosso aplicativo.

> Lojas → Vendas → Formas de Pagamento → PagBank → Credenciais

![Visão das Credenciais](https://github.com/user-attachments/assets/c7a9e7d1-73a1-4c32-a668-cba353f84e5d)

### Etapas
1. Insira um nome para sua loja
2. Escolha o ambiente
3. Salve a configuração
4. Escolha o tipo de recebimento desejado¹
5. Salve a configuração¹
6. Clique no botão para autorizar, conforme detalhado

¹ - Essa etapa é opcional faça esse passo apenas se desejar usar as taxas promocionais.

![image](https://user-images.githubusercontent.com/1786389/227524896-43a5b72e-556b-4178-a42c-23caf1f40f61.png)

5. No ambiente do PagBank, você deve clicar em autorizar, conforme detalhado

![image](https://user-images.githubusercontent.com/1786389/227524640-4ae5001b-879a-4b75-bfca-cd4f6f7bf5aa.png)


### Visão dos campos
| Campo | Visão | Descrição |
| --- | --- | --- |
| Nome da Loja | Store View | Informe o nome que seu consumidor verá em sua fatura. Esse campo tem limite de até 17 caracteres. |
| Ambiente | Website | Defina se quer usar o ambiente de produção ou ambiente de sandbox (testes). |
| Autorização do Módulo | Website | Define autorização ou desautorização do módulo para vendas em sua conta PagBank. |

## Cartão de Crédito

Você pode fazer a cobrança no cartão de crédito em moeda nacional e ainda por cima com taxas que cabem no seu bolso.

> Lojas → Vendas → Formas de Pagamento → PagBank → Cartão de Crédito

![image](https://user-images.githubusercontent.com/1786389/227229064-766cb5e0-a5a7-48ab-a169-da9c190af274.png)

### Configuração
Opções de configuração de uso globais.

#### Visão dos Campos

| Campo | Visão | Descrição |
|-------|-------|-----------|
| Habilitado | Store View | Define se deseja habilitar ou não o método. |
| Título | Store View | Nome da forma de pagamento. |
| Habilitar Cofre | Store View | Recurso que permite ao consumidor salvar o cartão para uso futuro. |
| Tipo do Cartão de Crédito | Store View | Define os tipos de cartões aceitos. |
| Ação de Pagamento | Store View | Define o fluxo do pagamento. Em autorizar o pagamento aguardará sua decisão manual se quer ou não capturar o valor. Em autorizar e capturar o fluxo de captura será automático. |

### Configuração Básica

Opções comuns de métodos de pagamento.

#### Visão dos Campos

| Campo | Visão | Descrição |
|-------|-------|-----------|
| Total mínimo do pedido | Store View | Valor mínimo de pagamento. Abaixo desse valor o método não será exibido. |
| Total máximo do pedido | Store View | Valor máximo de pagamento. Acima desse valor o método não será exibido. |
| Pagamento de Países Aceitos | Store View | Opção de restrição entre "Todos os países permitidos" ou "Países específicos" |
| Pagamento a partir de Países Específicos | Store View | Seleção de Países que aceita o pagamento com essa forma de pagamento. |
| Ordenação | Store View | Posição da forma de pagamento no checkout. |

### Captura dos Dados do Pagador

Defina a captura de dados no formulário de pagamento.

#### Visão dos Campos

| Campo | Visão | Descrição |
|-------|-------|-----------|
| Capturar CPF ou CNPJ no formulário de pagamento? | Store View | Se habilitado, o formulário de pagamento irá recolher essa informação. |
| Capturar telefone no formulário de pagamento? | Store View | Se habilitado, o formulário de pagamento irá recolher essa informação. |

### Parcelamento e Juros

Defina as regras para cálculo de parcelamento.

> Lojas → Vendas → Formas de Pagamento → PagBank → Cartão de Crédito -> Parcelamento e Juros

![image](https://github.com/pagseguro/payment-magento/assets/1786389/2209689d-dfba-4825-92e7-0ae3deb1a72b)

Para configurar o parcelamento, siga as etapas abaixo:

1. Desmarque o checkbox "Utilizar o valor do sistema".
2. Escolha o Número máximo de parcelas e Número de parcelas sem juros.
3. Salve.

#### Visão dos Campos

| Campo | Visão | Descrição |
|-------|-------|-----------|
| Número máximo de parcelas | Store View | Número máximo de parcelas aceitas. |
| Número de parcelas sem juros | Store View | Número de parcelas que pretende aceitar sem aplicar juros. |
| O preço mínimo da parcela | Store View | É o valor mínimo em R$ que a parcela pode ter. |


### Configuração 3D Secure e Cartão de Débito
> Lojas → Vendas → Formas de Pagamento → PagBank → Cartão de Crédito → 3D Secure

![image](https://github.com/user-attachments/assets/21057169-8f99-4392-bb32-599ae0c11d04)

### Configuração

Define características do método.

#### Visão dos Campos

| Campo | Visão | Descrição |
|-------|-------|-----------|
| Habilitado | Store View | Define se ativa ou não o recurso de 3DS. |
| Habilitar cartão de débito | Store View | Define se aceita ou não pagamentos com cartão de débito. |
| Rejeitar pagamentos não autenticados | Store View | Define se caso o usuário não realizar a autenticação, você irá ou não aceitar esse pagamento. |
| Instrução antes do desafio | Store View | Orientação dada ao consumidor antes de encaminhamento ao serviço de autenticação de seu banco. |

### Regras de ativação

Define quando o processo de autenticação será solicitado ao consumidor.

#### Visão dos Campos

| Campo | Visão | Descrição |
|-------|-------|-----------|
| Ativar após número de tentativas falhas | Store View | Define após quantas tentativas será solicitada a autenticação. |
| Ativar após valor do pedido exceder | Store View | Define o valor de compra que irá solicitar a autenticação. |
| Se o pedido contiver o SKU | Store View | Define a ativação da autenticação caso o SKU(s) estiver presente no carrinho. |
| Se o cliente tem pedido cancelado nos últimos | Store View | Define a ativação da autenticação caso o cliente tenha outros pedidos cancelados no prazo definido. |

## Pague com 2 cartões

A configuração, embora independente, é igual ao do método de cartão de crédito.

## Pix

Pix está com P de PagBank: assim como o PagBank, é 100% digital e mais rápido que os tradicionais TEDs ou DOCs.

> Lojas → Vendas → Formas de Pagamento → PagBank → Pix

![image](https://user-images.githubusercontent.com/1786389/227573381-e4c6d750-f5c7-4ede-a4da-848e070c3f0c.png)


### Configuração

Opções de configuração de uso globais.

#### Visão dos campos

| Campo | Visão | Descrição |
|-------|-------|-----------|
| Habilitado | Store View | Define se deseja habilitar ou não o método. |
| Título | Store View | Nome da forma de pagamento. |
| Prazo para pagamento | Store View | Escolha o prazo dado ao consumidor para pagamento. |
| Instrução durante checkout | Store View | Orientação de como o cliente deve fazer o pagamento. Atenção: o valor %1 será substituído pelo prazo de pagamento. |
| Ação de Pagamento | Store View | Define o fluxo do pagamento. |

### Configuração Básica

Opções comuns de métodos de pagamento.

#### Visão dos campos

| Campo | Visão | Descrição |
|-------|-------|-----------|
| Total mínimo do pedido | Store View | Valor mínimo de pagamento. Abaixo desse valor, o método não será exibido. |
| Total máximo do pedido | Store View | Valor máximo de pagamento. Acima desse valor, o método não será exibido. |
| Pagamento de Países Aceitos | Store View | Opção de restrição entre "Todos os países permitidos" ou "Países específicos". |
| Pagamento a partir de Países Específicos | Store View | Seleção de países que aceitam o pagamento com esse método de pagamento. |
| Ordenação | Store View | Posição da forma de pagamento no checkout. |

### Captura dos Dados do Pagador

Defina a captura de dados no formulário de pagamento.

#### Visão dos campos

| Campo | Visão | Descrição |
|-------|-------|-----------|
| Capturar CPF ou CNPJ no formulário de pagamento? | Store View | Se habilitado, o formulário de pagamento irá recolher essa informação. |
| Capturar telefone no formulário de pagamento? | Store View | Se habilitado, o formulário de pagamento irá recolher essa informação. |

## Pagar com PagBank

O botão de pagamento que deixa você um passo à frente da concorrência!

> Lojas → Vendas → Formas de Pagamento → PagBank → Pagar com PagBank

![image do PagBank](https://github.com/pagseguro/payment-magento/assets/1786389/40f295c8-65a0-473e-9c15-1945cee6d661)


### Configuração

Opções de configuração de uso globais.

#### Visão dos campos

| Campo | Visão | Descrição |
|-------|-------|-----------|
| Habilitado | Store View | Define se deseja habilitar ou não o método. |
| Título | Store View | Nome da forma de pagamento. |
| Instrução durante checkout | Store View | Orientação de como o cliente deve fazer o pagamento. Atenção: o valor %1 será substituído pelo prazo de pagamento. |
| Ação de Pagamento | Store View | Define o fluxo do pagamento. |

### Configuração Básica

Opções comuns de métodos de pagamento.

#### Visão dos campos

| Campo | Visão | Descrição |
|-------|-------|-----------|
| Total mínimo do pedido | Store View | Valor mínimo de pagamento. Abaixo desse valor, o método não será exibido. |
| Total máximo do pedido | Store View | Valor máximo de pagamento. Acima desse valor, o método não será exibido. |
| Pagamento de Países Aceitos | Store View | Opção de restrição entre "Todos os países permitidos" ou "Países específicos". |
| Pagamento a partir de Países Específicos | Store View | Seleção de países que aceitam o pagamento com esse método de pagamento. |
| Ordenação | Store View | Posição da forma de pagamento no checkout. |

### Captura dos Dados do Pagador

Defina a captura de dados no formulário de pagamento.

#### Visão dos campos

| Campo | Visão | Descrição |
|-------|-------|-----------|
| Capturar CPF ou CNPJ no formulário de pagamento? | Store View | Se habilitado, o formulário de pagamento irá recolher essa informação. |
| Capturar telefone no formulário de pagamento? | Store View | Se habilitado, o formulário de pagamento irá recolher essa informação. |

## Boleto Bancário

Uma cobrança cadastrada e autenticada pelo PagBank.

> Lojas -> Vendas -> Formas de Pagamento -> PagBank -> Boleto Bancário

![image](https://user-images.githubusercontent.com/1786389/227243977-ca248a11-f9f6-41d8-8608-e216c5b802af.png)

### Configuração

Opções de configuração de uso globais.

#### Visão dos campos

| Campo | Visão | Descrição |
|-------|-------|-----------|
| Habilitado | Store View | Define se deseja habilitar ou não o método. |
| Título | Store View | Nome da forma de pagamento. |
| Dias de vencimento | Store View | Escolha o prazo dado ao consumidor para pagamento. |
| Instrução durante checkout | Store View | Orientação de como o cliente deve fazer o pagamento. |
| Instruções | Store View | Informação impressa no Boleto. |
| Ação de Pagamento | Store View | Define o fluxo do pagamento. |

## Desenvolvedores
> Lojas -> Vendas -> Formas de Pagamento -> PagBank -> Desenvolvedores

![image](https://user-images.githubusercontent.com/1786389/235672541-9a9ad768-9bf4-4e4f-9a71-916409bde0f5.png)

### Configuração Básica

Você encontrará informações sobre o perfil da aplicação onde pode definir o método de debug em que ativa a criação de logs dos pagamentos, além de informação da sua conta, e caso esteja em sandbox ainda há a opção de redirecionar a notificação de alteração de status a um novo endpoint.

#### Visão dos campos
| Campo | Visão | Descrição |
| --- | --- | --- |
| Depurar | Global | Se habilitado, há a criação de logs dos processos do módulo. |
| Código da Conta | Store View | É o código da sua conta PagBank, esse código é capturado somente após autorizar o aplicativo. |
| URL de notificação personalizada | Store View | Permite reescrever a url que o PagBank irá notificar a atualização de status. |


### Definição de Relacionamento de Atributo

São opções em que define onde localizamos algumas informações requeridas para a conclusão da compra em sua aplicação.

#### Visão dos campos
| Campo | Visão | Descrição |
| --- | --- | --- |
| Depurar | Global | Se habilitado, há a criação de logs dos processos do módulo. |
| O CPF/CNPJ será um atributo obtido do | Store View | Informe de onde será capturado o CPF/CNPJ. |
| O atributo Rua é | Store View | Informe a linha de endereço correspondente a esse valor. |
| O número do endereço é | Store View | Informe a linha de endereço correspondente a esse valor. |
| O bairro do endereço é | Store View | Informe a linha de endereço correspondente a esse valor. |
| O complemento do endereço é | Store View | Informe a linha de endereço correspondente a esse valor. |

