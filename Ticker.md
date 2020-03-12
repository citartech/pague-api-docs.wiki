* [**`GET` /api/v1/ticker** - Retorna cotação atual](#get-api-v1-ticker-retorna-cota-o-atual)


<a name="get-api-v1-ticker-retorna-cota-o-atual"></a>
## <strong><code>GET</code> /api/v1/ticker</strong> - Retorna cotação atual

<a name="get-api-v1-ticker-retorna-cota-o-atual-par-metros"></a>
### Parâmetros
```json
[
  {
    "name": "x-access-token",
    "in": "header",
    "type": "string",
    "required": false,
    "description": "Token para identificação do usuário"
  },
  {
    "name": "amount",
    "in": "query",
    "type": "number",
    "required": false,
    "default": 1,
    "description": "Valor que deseja pegar a cotação"
  },
  {
    "name": "type",
    "in": "query",
    "type": "string",
    "required": true,
    "default": "BTC",
    "description": "Moeda para qual deseja buscar a cotação (BRL, BTC)"
  }
]
```

<a name="get-api-v1-ticker-retorna-cota-o-atual-respostas"></a>
### Respostas

<a name="get-api-v1-ticker-retorna-cota-o-atual-respostas-http-200-obter-cota-o-atual-para-a-plataforma"></a>
#### <strong>HTTP 200</strong> - Obter cotação atual para a plataforma

```json
{
  "data": {
    "BTCBRL": {
      "amount": 1,
      "currency": "BRL",
      "buy": "26964.76",
      "sell": "28939.22",
      "time": "2020-03-12T21:18:20.242Z"
    }
  }
}
```

<a name="get-api-v1-ticker-retorna-cota-o-atual-respostas-http-401-token-inv-lido"></a>
#### <strong>HTTP 401</strong> - Token inválido

```json
{ 
  "message": "Invalid token."
}
```

<a name="get-api-v1-ticker-retorna-cota-o-atual-respostas-http-429-excedido-o-n-mero-de-tentativas-de-acesso"></a>
#### <strong>HTTP 429</strong> - Excedido o número de tentativas de acesso

```json
{
  "message":"Too many requests, please try again later."
}
```



