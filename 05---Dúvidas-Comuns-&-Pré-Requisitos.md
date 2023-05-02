## Dúvidas Comuns

### Realização de Testes
<details>
<summary>
<i>Como realizar testes com cartão</i>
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
<i>Qr Code do Pix não reconhecido</i>
</summary>

Isso ocorre porque sua conta ainda não tem um chave Pix cadastrada.
Você precisa [criar uma chave PIX](https://faq.pagseguro.uol.com.br/duvida/como-fazer-um-cadastro-de-chave-pix-no-pagbank/1089#rmcl) em sua conta PagBank e aguardar até 24 horas para habilitar o serviço.

</details>

### Regras de Parcelamento

<details>
<summary>
<i>Como oferecer parcelamento sem juros</i>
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
<i>Como definir um limite para o parcelamento.</i>
</summary>

> Acesse a configuração de Formas de Pagamentos -> Configuração do PagBank -> Cartão de Crédito -> Parcelamento e Juros

![Imagem ilustrativa da tela de configuração](https://user-images.githubusercontent.com/1786389/227324372-091bbd88-4abe-47b4-845b-8df63fc04f52.png)

- Desmarque a caixa "Utilizar o valor do sistema"
- Escolha o número máximo de parcelas
- Clique em "Gravar Configuração"

> :warning: **Atenção**: Após gravar a configuração, o Magento pode solicitar a limpeza do cache.

[Veja os detalhes da configuração aqui](../wiki/02---Configuração#parcelamento-e-juros)

</details>

### Gerenciamento da informações do cliente
<details>
<summary>
<i>Onde é capturado o CPF/CNPJ</i>
</summary>

Consulte seu desenvolvedor para compreender onde esse atributo é salvo, após isso faça o relacionamento em
> Acesse a configuração de Formas de Pagamentos -> Configuração do PagBank -> Desenvolvedores -> Configuração de Relacionamento de Atributo

![Imagem ilustrativa da tela de configuração](https://user-images.githubusercontent.com/1786389/227324372-091bbd88-4abe-47b4-845b-8df63fc04f52.png)

- Desmarque a caixa "O CPF/CNPJ será um atributo obtido do"
- Escolha o perfil da sua loja
- Clique em "Gravar Configuração"

> :warning: **Atenção**: Se durante o processo de compra o valor por você informado não for identificado ou validado haverá a solicitação ao consumidor para informar o CPF/CNPJ no formulário de pagamento.
> :warning: **Atenção**: Após gravar a configuração, o Magento pode solicitar a limpeza do cache.

</details>

<details>
<summary>
<i>Como desativar o campo CPF/CNPJ no formulário de pagamento</i>
</summary>

Essa definição é feita em cada método de pagamento, no entanto ela **só será respeitada quando conseguimos capturar o CPF/CNPJ no campo indicado por você na configuração**.

Para definir onde esse valor será capturado siga o processo abaixo.

> Acesse a configuração de Formas de Pagamentos -> Configuração do PagBank -> Desenvolvedores -> Configuração de Relacionamento de Atributo

![Imagem ilustrativa da tela de configuração](https://user-images.githubusercontent.com/1786389/227324372-091bbd88-4abe-47b4-845b-8df63fc04f52.png)

- Desmarque a caixa "O CPF/CNPJ será um atributo obtido do"
- Escolha o perfil da sua loja
- Clique em "Gravar Configuração"

> :warning: **Atenção**: Após gravar a configuração, o Magento pode solicitar a limpeza do cache.

</details>

## Pré-requisitos
Este módulo possui versões específicas para Adobe ou Magento, que atualmente são suportadas:

- Versões 2.4.6
- Versões 2.4.0 até 2.4.5
- Versões 2.3.x

Recomendamos também a leitura do [ciclo de suporte](/pagbank/payment-magento/SECURITY.md).

Por favor, consulte a seção de instalação para escolher a versão adequada.
