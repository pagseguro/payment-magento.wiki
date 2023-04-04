# Serviço de Notificação

Este é um grupo de ações destinadas a garantir a sincronia dos status de pedidos entre a PagBank e sua loja. Atualmente, existem quatro abordagens diferentes.

## Notificação via HTTP

Este é o processo em que a PagBank, mediante a uma URL definida no processo de venda, irá informar via HTTP a alteração do status.

## Notificação via Cron

Este é o processo em que a sua loja, mediante a detecção de pedidos em estágios não finais (new, payment_review), irá consultar e aplicar o novo status.

## Notificação por consulta administrativa

Dentro do pedido, você pode clicar em "Obter Atualização de Status".

![image](https://user-images.githubusercontent.com/1786389/227313361-58f8bbf2-d7d5-4d02-9eb4-182e8e40169d.png)

## Notificação via console

Na raiz do seu projeto, execute o comando:

```bash
bin/magento pagbank:orders:update 000000001
```

Você deve usar o número real do pedido (increment_id).

![image](https://user-images.githubusercontent.com/1786389/227314108-9295f5d5-de5a-4522-9d9d-4793a9409a83.png)