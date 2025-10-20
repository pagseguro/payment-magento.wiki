# Gestão de Pedidos
Orientação para status de pedidos e fluxos de operação.

## Status de Pedido

Nosso módulo atribuirá um status pré-determinado ao tipo de pagamento e à resposta do PagBank sobre o pagamento realizado. Para melhor compreensão, separamos diversos cenários que podem ocorrer para cada método de pagamento.

Nas descrições abaixo, usaremos os termos presentes na sessão:
> Menu -> Lojas -> Situação de Pedidos

![image](https://user-images.githubusercontent.com/1786389/227257886-22ab0b67-56dd-478a-808f-6b40f44cc2d1.png)

### Pagamento com Cartão de Crédito

Será aceito apenas um pagamento **que não tenha** uma resposta imediata de Cancelado/Negado. Em caso de negação durante o checkout, o consumidor receberá o motivo da negação diretamente no checkout.

Após essa condição, o pedido será salvo com o state "new", cabendo ao serviço de notificação do PagBank informar qual o próximo estágio, que tem relação direta com a sua configuração de "Ação de Pagamento".

#### Fluxograma durante o Checkout

```mermaid
graph TD
    A{Checkout}
    A --> C(Autorizado/Em análise/Pago)
    C --> |Pedido Aceito|D(State New)
    A --> X(Negado/Canceled)
    X --> |Tela de Checkout|J[Informa o motivo da negação]
```

### Pagamento com 2 Cartões de Crédito

O fluxo de pagamento com 2 cartões segue os mesmos **states** do pagamento com cartão de crédito único, porém com etapas adicionais durante o checkout.

#### Fluxograma durante o Checkout
```mermaid
graph TD
    A{Checkout}
    A --> B[Criação do pedido no PagBank]
    B --> C[Primeira tentativa de pagamento]
    C --> |Autorizar apenas|D{Primeiro pagamento aprovado?}
    D --> |Sim|E[Segunda tentativa de pagamento]
    D --> |Não|X[Negado/Canceled]
    E --> |Flag conforme configuração|F{Segundo pagamento aprovado?}
    F --> |Sim|G{Configuração: Autorizar e Capturar?}
    G --> |Sim|H[Captura primeiro pagamento]
    G --> |Não|I[Mantém primeira autorização]
    H --> J[Pedido Aceito - State New]
    I --> J
    F --> |Não|K[Anula primeira autorização]
    K --> X
    X --> |Tela de Checkout|L[Informa o motivo da negação]
```

#### Detalhes do Processo

1. **Criação do pedido no PagBank**
2. **Primeira tentativa de pagamento**: sempre com flag de "apenas autorizar"
3. **Segunda tentativa de pagamento**: flag conforme configuração do administrador (Autorizar ou Autorizar e Capturar)
4. **Aprovação do segundo pagamento**:
   - Se configuração for "Autorizar e Capturar": captura o primeiro pagamento
   - Se configuração for "Autorizar": mantém ambas autorizações
5. **Falha do segundo pagamento**: anula a primeira autorização

Após conclusão bem-sucedida, o fluxo segue o comportamento padrão de cartão de crédito conforme descrito na seção "Fluxograma dos serviços de Notificações".


#### Fluxograma dos serviços de Notificações

```mermaid
graph TD
    A{Notificação}    
    A --> B
    B{Autorizado}
    B --> |Configuração de Ação de Pagamento|C(Autorizar e Capturar)
    C --> D(State Processing)
    B --> |Configuração de Ação de Pagamento|E(Autorizar)
    E --> F(State Payment Review)
    A --> X(Negado)
    X --> Z(State Canceled)
```


##### Detalhamento do Comportamento da configuração de Ação de Pagamento

Definida durante a configuração do módulo.

###### Autorizar e Capturar

O status final de atuação da PagBank para o seu pedido será "processing", com emissão de uma fatura definida como paga em caso de aprovação pelo PagBank.

###### Autorizar

O status final de atuação do PagBank para o seu pedido será "payment_review" se o pagamento tiver sido autorizado pelo PagBank.

#### Aceitar ou Negar um pagamento

**:warning: Atenção, esse processo manual não é necessário caso configure o módulo para "Autorizar e Capturar".**

Uma vez definida a configuração para a Ação de Pagamento como "Autorizar" e após a notificação do PagBank sobre o pedido, você deverá fazer o aceite ou a negação do pagamento.

Dentro do pedido, você deverá escolher entre aceitar pagamento ou negar pagamento.
![image](https://user-images.githubusercontent.com/1786389/227289163-dad49d70-555b-4191-9424-beadb966803e.png)

### Pagamento com Pix

O pagamento com Pix terá state inicial de "new" e, após o serviço de notificação, poderá ir para o status "processing" ou "canceled".

#### Fluxograma durante o Checkout

```mermaid
graph TD
    A{Checkout}    
    A --> C(Criado)
    C --> |Pedido Aceito|D(State New)
    A --> X(Recusado)
    X --> |Tela de Checkout|J[Informa o motivo da negação]
```

#### Fluxograma dos serviços de Notificações

```mermaid
graph TD
    A{Notificação}   
    A --> C(Paid)
    C --> |Pagamento Aceito|D(State Processing)
    A --> X(Expirado)
    X --> |Pagamento Cancelado|J(State Canceled)
```

#### Gestão Offline

Você ainda pode aceitar ou negar o pagamento de forma offline, ou seja, sem NENHUMA relação com o status real desse pedido no PagBank.

Para isso, acesse o pedido e escolha entre negar pagamento offline ou aceitar pagamento offline.
![image](https://user-images.githubusercontent.com/1786389/227295085-76857f5a-1154-4cc9-b52c-5e06162a7d4a.png)

### Pagamento com Boleto

O pagamento com Boleto terá state inicial de "new" e, após o serviço de notificação, poderá ir para o state "processing" ou "canceled".


#### Fluxograma durante o Checkout

```mermaid
graph TD
    A{Checkout}
    A --> C(Criado)
    C --> |Pedido Aceito|D(State New)
    A --> X(Recusado)
    X --> |Tela de Checkout|J[Informa o motivo da negação]
```

#### Fluxograma dos serviços de Notificações

```mermaid
graph TD
    A{Notificação}
    A --> C(Paid)
    C --> |Pagamento Aceito|D(State Processing)
    A --> X(Expirado)
    X --> |Pagamento Cancelado|J(State Canceled)
```

#### Gestão Offline

Você ainda pode aceitar ou negar o pagamento de forma offline, ou seja, sem NENHUMA relação com o status real desse pedido no PagBank.

Para isso, acesse o pedido e escolha entre negar pagamento offline ou aceitar pagamento offline.

![image](https://user-images.githubusercontent.com/1786389/227295085-76857f5a-1154-4cc9-b52c-5e06162a7d4a.png)

## Reembolso

O reembolso pode ser parcial ou total. Para realizá-lo, acesse o pedido e, dentro do pedido, acesse a fatura, conforme detalhado:

![image](https://user-images.githubusercontent.com/1786389/227302161-2c553b8a-d39d-4be6-a0f5-70c72d560dfd.png)

Na sequência, clique em memorando de crédito, conforme detalhado:

![image](https://user-images.githubusercontent.com/1786389/227302359-f30fb496-2437-459e-9cf4-ed69d4d47608.png)

Defina as características do seu reembolso e clique em reembolso:

![image](https://user-images.githubusercontent.com/1786389/227302947-8ce31beb-e3c4-47f0-a541-19a534fa14e0.png)
