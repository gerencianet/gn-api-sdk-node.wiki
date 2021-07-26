# Comandos disponíveis:
Clique no comando desejado para acessar sua documentação.

Comando | Descrição|
|------------------------|--------------------------------------------------------------------------------------|
[createCharge](https://dev.gerencianet.com.br/docs/gerar-boleto-bancario#section-2-1-criar-transa-o) | Criar nova cobrança|
[detailCharge](https://dev.gerencianet.com.br/docs/pagar-boleto-outros-endpoints#section-6-retornar-informa-es-sobre-transa-o) | Retornar informações de cobrança existente|
[updateChargeMetadata](https://dev.gerencianet.com.br/docs/pagar-boleto-outros-endpoints#section-3-alterar-url-de-notifica-o-notification_url-e-ou-custom_id-de-transa-o) | Incluir informações como "notification_url" e "custom_id" em uma cobrança existente |
[updateBillet](https://dev.gerencianet.com.br/docs/pagar-boleto-outros-endpoints#section-1-alterar-data-de-vencimento-de-boleto-banc-rio) | Alterar data de vencimento de uma cobrança existente|
[cancelCharge](https://dev.gerencianet.com.br/docs/pagar-boleto-outros-endpoints#section-2-cancelar-determinada-transa-o) | Cancelar uma cobrança existente |
payCharge [Boleto](https://dev.gerencianet.com.br/docs/gerar-boleto-bancario#section-2-2-associar-forma-de-pagamento-via-boleto) ou [Cartão](https://dev.gerencianet.com.br/docs/pagamento-com-cartao#section-2-2-associe-forma-de-pagamento-via-cart-o)| Associa método de pagamento (boleto ou cartão) à uma cobrança já criada |
[resendBillet](https://dev.gerencianet.com.br/docs/pagar-boleto-outros-endpoints#section-4-reenviar-boleto-banc-rio-por-e-mail) | Reenvio do boleto bancário para o e-mail desejado|
[createChargeHistory](https://dev.gerencianet.com.br/docs/pagar-boleto-outros-endpoints#section-5-acrescentar-informa-es-ao-hist-rico-da-transa-o)| Acrescentar descrição ao histórico de uma cobrança|
[linkCharge](https://dev.gerencianet.com.br/docs/link-pagamento-criando#section-2-criando-um-link-de-pagamento) | Retorna um link para uma tela de pagamento da Gerencianet|
[updateChargeLink](https://dev.gerencianet.com.br/docs/link-outros-endpoints#section-1-alterar-determinados-par-metros-atributos-de-um-link-de-pagamento-existente) | Alterar determinados parâmetros/atributos de um link de pagamento existente|
[createChargeBalanceSheet]() | Define que a cobrança será do tipo boleto balancete |
[settleCharge](https://dev.gerencianet.com.br/docs/marcar-como-pago#section-2-1-marcar-como-pago-determinada-transa-o) | Permite marcar como pago (baixa manual) uma determinada cobrança|
oneStep [Boleto](https://dev.gerencianet.com.br/docs/gerar-boleto-bancario#section-1-cria-o-de-boleto-em-one-step-um-passo-) ou [Cartão](https://dev.gerencianet.com.br/docs/pagamento-com-cartao#section-1-cria-o-de-transa-o-por-cart-o-de-cr-dito-em-one-step-um-passo-)| Criar nova cobrança com pagador atribuido (boleto ou cartão)|