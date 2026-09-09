## Dúvidas Comuns

### Taxas Promocionais

Em novas versões é possível utilizar o PagBank com taxas especiais, já pré-definidas.

<details>
<summary>
<i>Como configurar APP's com taxas especiais</i>
</summary>


> :warning: **Atenção**: Você só já autorizou algum APP, precisa desautorizar primeiro o módulo, clicando no botão.

Acesse
> Lojas → Vendas → Formas de Pagamento → PagBank → Credenciais


![image](https://github.com/user-attachments/assets/8b3d0a4c-b9f2-4faa-931a-850af8b272d3)

Escolha o tipo de recebimento desejado e então, salve.

Após salvar, você deve fazer a nova autorização, para isso basta seguir a nossa documentação: https://github.com/pagseguro/payment-magento/wiki/02---Configura%C3%A7%C3%A3o#credenciais

</details>

### Suporte a Serviços externos de Análise de Risco
<details>
<summary>
<i>Posso integrar o módulo com a Clear Sale?</i>
</summary>

Sim, você pode usar serviços externos como a Clear Sale para analisar suas transações.
</details>

<details>
<summary>
<i>Como configurar o uso com esses serviços?</i>
</summary>

O primeiro passo é definir em nosso módulo o comportamento de apenas "Autorizar" o pedido e não a "Autorização e Captura" como é definido por padrão.

Para isso acesse:

> Lojas → Vendas → Formas de Pagamento → PagBank → Cartão de Crédito

![image](https://user-images.githubusercontent.com/1786389/227229064-766cb5e0-a5a7-48ab-a169-da9c190af274.png)

Desmarque a opção destacada:
![image](https://github.com/pagseguro/payment-magento/assets/1786389/3afd12fb-36ee-4f45-a1df-b57078fdb596)

E defina com "Autorizar", salve.

</details>

<details>
<summary>
<i>Como automatizar o fluxo de captura e negação?</i>
</summary>

Se você quer utilizar a resposta da Clear Sale para definir entre capturar ou negar o pagamento, você irá precisar de um módulo adcional.

Esse módulo é gratuito e faça essa ação:

https://github.com/elisei/pagbank-and-clearsales

**:warning: Atenção, lembre-se de definir no módulo da Clear Sale para não realizar as ações de Cancelamento ou Captura pois essas ações serão realizadas por esse novo módulo.**
</details>

### Suporte a Recorrência
<details>
<summary>
<i>O módulo oferece recorrência?</i>
</summary>

Não, no entanto como padrão de desenvolvimento você pode estender o nosso módulo para aplicar a Flag de Recorrência que possibilita o fluxo de cobranças recorrentes.
</details>

<details>
<summary>
<i>Como implementar a recorrência?</i>
</summary>

Um bom ponto de partida por ser o módulo [PagBank Flag Recurring Magento](https://github.com/elisei/pagbank-flag-recurring-magento). 

Esse é um módulo gratuito que insere o recurso de recorrência aos pagamentos feitos.
</details>

### Realização de Testes
<details>
<summary>
<i>Como realizar testes com cartão?</i>
</summary>

> :warning: **Atenção**: Você só pode realizar testes no ambiente sandbox.

Para a realização dos testes, você deve usar as seguintes bandeiras:

| Bandeira | Número do Cartão | Tipo de Teste | Resultado do Teste | CVV | Expiração |
|:---:|---|---|---|---|---|
|![Visa](../raw/Magento%402.4.6/view/base/web/images/cc/vi.svg)|4539620659922097|Autorizado|:heavy_check_mark: Pagamento Aceito|123|12/32|
|![Visa](../raw/Magento%402.4.6/view/base/web/images/cc/vi.svg)|4929291898380766|Negado|:no_entry_sign: Informação de Negação no Checkout|123|12/32|
|![Mastercard](../raw/Magento%402.4.6/view/base/web/images/cc/mc.svg)|5240082975622454|Autorizado|:heavy_check_mark: Pagamento Aceito|123|12/32|
|![Mastercard](../raw/Magento%402.4.6/view/base/web/images/cc/mc.svg)|5530062640663264|Transação Não Autorizada|:no_entry_sign: Informação de Negação no Checkout|123|12/32|
|![AMERICAN EXPRESS](../raw/Magento%402.4.6/view/base/web/images/cc/ae.svg)|345817690311361|Autorizado|:heavy_check_mark: Pagamento Aceito|1234|12/32|
|![AMERICAN EXPRESS](../raw/Magento%402.4.6/view/base/web/images/cc/ae.svg)|372938001199778|Transação Não Autorizada|:no_entry_sign: Informação de Negação no Checkout|1234|12/32|
|![Elo](../raw/Magento%402.4.6/view/base/web/images/cc/elo.svg)|4514161122113757|Autorizado|:heavy_check_mark: Pagamento Aceito|123|12/32|
|![Elo](../raw/Magento%402.4.6/view/base/web/images/cc/elo.svg)|4389350446134811|Transação Não Autorizada|:no_entry_sign: Informação de Negação no Checkout|123|12/32|
|![Hiper](../raw/Magento%402.4.6/view/base/web/images/cc/hc.svg)|6062828598919021|Autorizado|:heavy_check_mark: Pagamento Aceito|123|12/32|
|![Hiper](../raw/Magento%402.4.6/view/base/web/images/cc/hc.svg)|6062822916014409|Transação Não Autorizada|:no_entry_sign: Informação de Negação no Checkout|123|12/32|

</details>

### Dúvidas sobre o PIX

<details>
<summary>
<i>Qr Code do Pix não reconhecido?</i>
</summary>

Isso ocorre porque sua conta ainda não tem um chave Pix cadastrada.
Você precisa [criar uma chave PIX](https://faq.pagseguro.uol.com.br/duvida/como-fazer-um-cadastro-de-chave-pix-no-pagbank/1089#rmcl) em sua conta PagBank e aguardar até 24 horas para habilitar o serviço.

</details>

### Regras de Parcelamento

<details>
<summary>
<i>Como oferecer parcelamento sem juros?</i>
</summary>

> Acesse a configuração de Formas de Pagamentos -> Configuração do PagBank -> Cartão de Crédito -> Parcelamento e Juros

![Imagem ilustrativa da tela de configuração](https://user-images.githubusercontent.com/1786389/227324372-091bbd88-4abe-47b4-845b-8df63fc04f52.png)

- Desmarque a caixa "Utilizar o valor do sistema"
- Escolha o número de parcelas que deseja oferecer sem juros
- Clique em "Gravar Configuração"

> :warning: **Atenção**: Após gravar a configuração, o Magento pode solicitar a limpeza do cache.

[Veja os detalhes da configuração aqui](../wiki/02---Configuração#parcelamento-e-juros)

</details>

<details>
<summary>
<i>Como definir um limite para o parcelamento?</i>
</summary>

> Acesse a configuração de Formas de Pagamentos -> Configuração do PagBank -> Cartão de Crédito -> Parcelamento e Juros

![Imagem ilustrativa da tela de configuração](https://user-images.githubusercontent.com/1786389/227324372-091bbd88-4abe-47b4-845b-8df63fc04f52.png)

- Desmarque a caixa "Utilizar o valor do sistema"
- Escolha o número máximo de parcelas
- Clique em "Gravar Configuração"

> :warning: **Atenção**: Após gravar a configuração, o Magento pode solicitar a limpeza do cache.

[Veja os detalhes da configuração aqui](../wiki/02---Configuração#parcelamento-e-juros)

</details>

### Cancelamento automático de pedidos

<details>
<summary>
<i>Como ocorre o cancelamento de pedidos por boleto?</i>
</summary>

Implementamos um cron que roda de segunda à sexta às 7 da manhã:

[Link para o arquivo crontab.xml](https://github.com/pagseguro/payment-magento/blob/Magento%402.4.6/etc/crontab.xml#L23)

Esse cron busca pedidos definidos com estado "new" ou "payment_review":

[Link para o arquivo GetStatusUpdate.php](https://github.com/pagseguro/payment-magento/blob/Magento%402.4.6/Cron/GetStatusUpdate.php#L82-L83)

E realiza uma consulta na Pags para verificar o status:

[Link para o arquivo Update.php](https://github.com/pagseguro/payment-magento/blob/Magento%402.4.6/Model/Console/Command/Orders/Update.php#L95)

Caso o pedido ainda não esteja definido como "Pago", ele é cancelado:

[Link para o arquivo Update.php](https://github.com/pagseguro/payment-magento/blob/Magento%402.4.6/Model/Console/Command/Orders/Update.php#L116-L122)

Portanto, é importante observar se:
- O pedido feito via boleto está com o estado esperado "new".
- O período para o cancelamento passou do vencimento do boleto por mais de 2 dias.

</details>


<details>
<summary>
<i>Como ocorre o cancelamento de pedidos por pix?</i>
</summary>

Implementamos um cron que roda todo dia a cada 5 minutos:

[Link para o arquivo crontab.xml](https://github.com/pagseguro/payment-magento/blob/Magento%402.4.6/etc/crontab.xml#L20)

Esse cron busca pedidos definidos com estado "new" ou "payment_review":

[Link para o arquivo GetStatusUpdate.php](https://github.com/pagseguro/payment-magento/blob/Magento%402.4.6/Cron/GetStatusUpdate.php#L82-L83)

E realiza uma consulta na Pags para verificar o status:

[Link para o arquivo Update.php](https://github.com/pagseguro/payment-magento/blob/Magento%402.4.6/Model/Console/Command/Orders/Update.php#L95)

Caso o pedido ainda não esteja definido como "Pago", ele é cancelado:

[Link para o arquivo Update.php](https://github.com/pagseguro/payment-magento/blob/Magento%402.4.6/Model/Console/Command/Orders/Update.php#L116-L122)

Portanto, é importante observar se:
- O pedido feito via boleto está com o estado esperado "new".
- O período para o cancelamento passou do vencimento do PIX por mais de 5 minutos.

</details>

<details>
<summary>
<i>Como ocorre o cancelamento de pedidos por cartão?</i>
</summary>

Esse processo é automático, no entanto caso a entrega de status (webhook) falhe há um fluxo via cron para atualizar o pedido.

Nesse processo realizamos a consulta de todos os pedidos de cartão que estejam pendentes as 8 da manhã:

[Link para o arquivo crontab.xml](https://github.com/pagseguro/payment-magento/blob/Magento%402.4.6/etc/crontab.xml#L17)

Esse cron busca pedidos definidos com estado "new" ou "payment_review":

[Link para o arquivo GetStatusUpdate.php](https://github.com/pagseguro/payment-magento/blob/Magento%402.4.6/Cron/GetStatusUpdate.php#L82-L83)

E realiza uma consulta na Pags para verificar o status para sincronizar o pedido em sua loja:

[Link para o arquivo Update.php](https://github.com/pagseguro/payment-magento/blob/Magento%402.4.6/Model/Console/Command/Orders/Update.php#L95)

</details>




### Gerenciamento da informações do cliente
<details>
<summary>
<i>Onde é capturado o CPF/CNPJ?</i>
</summary>

Consulte seu desenvolvedor para compreender onde esse atributo é salvo, após isso faça o relacionamento em
> Acesse a configuração de Formas de Pagamentos -> Configuração do PagBank -> Desenvolvedores -> Configuração de Relacionamento de Atributo

![Imagem ilustrativa da tela de configuração](https://github.com/pagseguro/payment-magento/assets/1786389/2cea0c94-5fdb-4ca8-a216-d682777b0469)

- Desmarque a caixa "O CPF/CNPJ será um atributo obtido do"
- Escolha o perfil da sua loja
- Clique em "Gravar Configuração"

> :warning: **Atenção**: Se durante o processo de compra o valor por você informado não for identificado ou validado haverá a solicitação ao consumidor para informar o CPF/CNPJ no formulário de pagamento.
> :warning: **Atenção**: Após gravar a configuração, o Magento pode solicitar a limpeza do cache.

</details>

<details>
<summary>
<i>Como desativar o campo CPF/CNPJ no formulário de pagamento?</i>
</summary>

Essa definição é feita em cada método de pagamento, no entanto ela **só será respeitada quando conseguimos capturar o CPF/CNPJ no campo indicado por você na configuração**.

Para definir onde esse valor será capturado siga o processo abaixo.

> Acesse a configuração de Formas de Pagamentos -> Configuração do PagBank -> Desenvolvedores -> Configuração de Relacionamento de Atributo

![Imagem ilustrativa da tela de configuração](https://github.com/pagseguro/payment-magento/assets/1786389/2cea0c94-5fdb-4ca8-a216-d682777b0469)

- Desmarque a caixa "O CPF/CNPJ será um atributo obtido do"
- Escolha o perfil da sua loja
- Clique em "Gravar Configuração"

> :warning: **Atenção**: Após gravar a configuração, o Magento pode solicitar a limpeza do cache.

</details>

### Como identificar motivos de erros de pagamento

<details>
<summary>
<i>Onde ativar o log?</i>
</summary>

> Acesse a configuração de Formas de Pagamentos -> Configuração do PagBank -> Desenvolvedores

![Imagem ilustrativa da tela de configuração](https://github.com/pagseguro/payment-magento/assets/1786389/243cb2e2-1f52-4b3c-94e1-5ceb3205a48b)

- Desmarque a caixa "Utilizar o valor do sistema" do campo Deburar
- Selecione "Sim"
- Clique em "Gravar Configuração"

> :warning: **Atenção**: Após gravar a configuração, o Magento pode solicitar a limpeza do cache.

</details>

<details>
<summary>
<i>Onde fica o log?</i>
</summary>

O log são gerados no nivel servidor, ele é gerado na pasta var/log no arquivo payment.log

</details>

<details>
<summary>
<i>Como ler o log?</i>
</summary>

Essa é a estrutura de um log:

```bash
[2023-04-27T18:10:07.755814+00:00] main.DEBUG: array (
  'url' => 'https://sandbox.api.pagseguro.com/orders',
  'header' => '****',
  'payload' => '{"metadata":[{"store_id":1}],"reference_id":"000000260","description":"Pagamento do pedido #000000260","amount":{"value":5263,"currency":"BRL"},"customer":{"name":"Bruno Elisei","email":"*** protected ***","tax_id":"*** protected ***","phones":[{"country":55,"area":34,"number":"*** protected ***","type":"MOBILE"}],"address":{"postal_code":"38017190","street":"Rua Doutor Jesu\\u00edno Felic\\u00edssimo","number":"*** protected ***","locality":"Rua Doutor Jesu\\u00edno Felic\\u00edssimo","complement":"Boa Vista","city":"Uberaba","region":"Minas Gerais","region_code":"MG","country":"BRA"}},"items":[{"reference_id":"24-WB04","name":"Push It Messenger Bag","quantity":1,"unit_amount":4500}],"shipping":{"address":{"postal_code":"38017190","street":"Rua Doutor Jesu\\u00edno Felic\\u00edssimo","number":"*** protected ***","locality":"Rua Doutor Jesu\\u00edno Felic\\u00edssimo","complement":"Boa Vista","city":"Uberaba","region":"Minas Gerais","region_code":"MG","country":"BRA"}},"notification_urls":["https:\\/\\/v246-pagseguro.magento.local\\/pagbank\\/notification\\/all\\/"],"charges":[{"amount":{"value":5263,"currency":"BRL"},"payment_method":{"type":"CREDIT_CARD","soft_descriptor":"DemoLocal","capture":true,"installments":"2","card":{"id":"CARD_E3B71BE4-2D08-40E1-8C46-B87F6B3FCDEA","store":false}},"recurring":{"type":"INITIAL"}}]}',
  'response' => '{"id":"ORDE_4954A463-CEF4-4EED-A899-25DCEDF04B6F","reference_id":"000000260","created_at":"2023-04-27T15:10:05.318-03:00","customer":{"name":"Bruno Elisei","email":"*** protected ***","tax_id":"*** protected ***","phones":[{"type":"MOBILE","country":"55","area":"34","number":"*** protected ***"}]},"items":[{"reference_id":"24-WB04","name":"Push It Messenger Bag","quantity":1,"unit_amount":4500}],"shipping":{"address":{"street":"Rua Doutor Jesu\\u00edno Felic\\u00edssimo","number":"*** protected ***","complement":"Boa Vista","locality":"Rua Doutor Jesu\\u00edno Felic\\u00edssimo","city":"Uberaba","region_code":"MG","country":"BRA","postal_code":"38017190"}},"charges":[{"id":"CHAR_D18FE3B8-10CA-4C59-AD35-6582BD8193B9","status":"PAID","created_at":"2023-04-27T15:10:05.826-03:00","paid_at":"2023-04-27T15:10:06.000-03:00","description":"","amount":{"value":5263,"currency":"BRL","summary":{"total":5263,"paid":5263,"refunded":0}},"payment_response":{"code":"20000","message":"SUCESSO","reference":"032416400102"},"payment_method":{"type":"CREDIT_CARD","installments":2,"capture":true,"card":{"id":"CARD_E3B71BE4-2D08-40E1-8C46-B87F6B3FCDEA","brand":"visa","first_digits":"453962","last_digits":"2097","exp_month":"6","exp_year":"2026","holder":{"name":"Apro"},"store":false},"soft_descriptor":"DemoLocal"},"recurring":{"type":"INITIAL"},"links":[{"rel":"SELF","href":"https:\\/\\/sandbox.api.pagseguro.com\\/charges\\/CHAR_D18FE3B8-10CA-4C59-AD35-6582BD8193B9","media":"application\\/json","type":"GET"},{"rel":"CHARGE.CANCEL","href":"https:\\/\\/sandbox.api.pagseguro.com\\/charges\\/CHAR_D18FE3B8-10CA-4C59-AD35-6582BD8193B9\\/cancel","media":"application\\/json","type":"POST"}]}],"notification_urls":["https:\\/\\/v246-pagseguro.magento.local\\/pagbank\\/notification\\/all\\/"],"links":[{"rel":"SELF","href":"https:\\/\\/sandbox.api.pagseguro.com\\/orders\\/ORDE_4954A463-CEF4-4EED-A899-25DCEDF04B6F","media":"application\\/json","type":"GET"},{"rel":"PAY","href":"https:\\/\\/sandbox.api.pagseguro.com\\/orders\\/ORDE_4954A463-CEF4-4EED-A899-25DCEDF04B6F\\/pay","media":"application\\/json","type":"POST"}]}',
  'error_msg' => NULL,
) [] []
```

Nessa estrutura você irá ver os valores para:
#### url
Indica o endpoint da API que estamos consumindo.

#### header
São as informações passadas para a conexão com API. Esse valor é protegido e não será visível.

#### payload
Aqui é a informação estamos encaminhando ao PagBank. Alguns valores podem estar protegidos.

#### response
É a informação retornada pelo PagBank para o nosso processo.

#### error_msg
Destaca o erro obtido no processo, é a exception da Magento. No response é que deverá ler o erro reportado pela PagBank


</details>

### Comportamento da página de sucesso
<details>
<summary>
<i>Transações com Cartão de Crédito</i>
</summary>

No PagBank, o cliente só atinge a página de sucesso se a transação com o cartão de crédito for aprovada pelo banco. Sendo assim, são esperados três estados possíveis:

- "new": Quando o serviço de notificação (Callback/Webhook) ainda não notificou a aplicação.
- "payment_review": Estado opcional definido quando a loja utiliza o comportamento de apenas "Autorizar" o pagamento.
- "processing": Estado final de atuação do PagBank sobre esse pedido.

Portanto, se a sua loja opera no perfil de [Ação de Pagamento](https://github.com/pagseguro/payment-magento/wiki/02---Configura%C3%A7%C3%A3o#configura%C3%A7%C3%A3o-b%C3%A1sica:~:text=de%20cart%C3%B5es%20aceitos.-,A%C3%A7%C3%A3o%20de%20Pagamento,-Store%20View) no modo "Autorizar", na página de sucesso o pedido pode aparecer como:

- "new" ou "payment_review": Em ambos os casos, essa é uma transação de sucesso onde o banco já autorizou o pagamento. Apenas a sua decisão interna pode negar esse pedido no futuro.

Já se o perfil for "Autorizar e Capturar", na página de sucesso os estados podem ser:

- "new" ou "processing": Em ambos os casos, essa também é uma transação de sucesso.

```mermaid
graph TD
    A{Checkout}
    
    A --> B{Pagamento com Cartão de Crédito}
    B --> C(Autorizado)
    B --> E(Negado/Canceled)
    E --> |Tela de Checkout|F[Informa o motivo da negação]
    
    C --> G{Ação de Pagamento}
    G --> H[Autorizar]
    G --> I[Autorizar e Capturar]
    
    H --> J{Serviço de Notificação}
    J --> K[Notificação Recebida?]
    K --> |Não|L(State New)
    K --> |Sim|M[Processamento Interno]
    M --> N(State Payment Review)
    
    I --> O{Serviço de Notificação}
    O --> P[Notificação Recebida?]
    P --> |Não|Q(State New)
    P --> |Sim|R(State Processing)
```

</details>

<details>
<summary>
<i>Transações com Métodos Externos (Pix, Boleto, Pagar com PagBank)</i>
</summary>

Apenas transações geradas com sucesso são encaminhadas para a página de sucesso, e o estado pode ser:

- "new": Quando o serviço de notificação (Callback/Webhook) ainda não notificou a aplicação.
- "payment_review": Quando a notificação foi recebida e já processada, indicando que aguarda a conclusão do pagamento pelo consumidor.

```mermaid
graph TD
    A{Checkout}
    
    A --> S{Pagamento com Métodos Externos}
    S --> T(Gerado com Sucesso)
    S --> U(Falha)
    U --> |Tela de Checkout|V[Informa o motivo da falha]
    
    T --> W{Serviço de Notificação}
    W --> X[Notificação Recebida?]
    X --> |Não|Y(State New)
    X --> |Sim|Z(State Payment Review)
```

</details>

## Pré-requisitos
Este módulo possui versões específicas para Adobe ou Magento, que atualmente são suportadas:

- Versões 2.4.6
- Versões 2.4.0 até 2.4.5

Recomendamos também a leitura do [ciclo de suporte](https://github.com/pagseguro/payment-magento/blob/fix-cnpj/SECURITY.md).

Por favor, consulte a seção de instalação para escolher a versão adequada.
