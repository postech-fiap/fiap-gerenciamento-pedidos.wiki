```
{
	"info": {
		"_postman_id": "ba7e5e35-2c27-4e49-a013-c941239a17dd",
		"name": "Gerenciamento de Pedidos",
		"schema": "https://schema.getpostman.com/json/collection/v2.1.0/collection.json",
		"_exporter_id": "21870105"
	},
	"item": [
		{
			"name": "Produto",
			"item": [
				{
					"name": "Cadastrar",
					"request": {
						"method": "POST",
						"header": [],
						"body": {
							"mode": "raw",
							"raw": "{\n    \"nome\": \"Brigadeiro\",\n    \"descricao\": \"Beirute da casa\",\n    \"categoria\": \"SOBREMESA\",\n    \"valor\": 6.99,\n    \"tempo_preparo\": 10,\n    \"imagem\": \"/beirute.png\"\n}",
							"options": {
								"raw": {
									"language": "json"
								}
							}
						},
						"url": {
							"raw": "localhost:8080/produtos",
							"host": [
								"localhost"
							],
							"port": "8080",
							"path": [
								"produtos"
							]
						}
					},
					"response": []
				},
				{
					"name": "Buscas por categoria",
					"request": {
						"method": "GET",
						"header": [],
						"url": {
							"raw": "localhost:8080/produtos/categoria/:categoria",
							"host": [
								"localhost"
							],
							"port": "8080",
							"path": [
								"produtos",
								"categoria",
								":categoria"
							],
							"variable": [
								{
									"key": "categoria",
									"value": "SOBREMESA"
								}
							]
						}
					},
					"response": []
				},
				{
					"name": "Deletar (deleção lógica)",
					"request": {
						"method": "DELETE",
						"header": [],
						"url": {
							"raw": "localhost:8080/produtos/:id",
							"host": [
								"localhost"
							],
							"port": "8080",
							"path": [
								"produtos",
								":id"
							],
							"variable": [
								{
									"key": "id",
									"value": "4"
								}
							]
						}
					},
					"response": []
				},
				{
					"name": "Obter por Id",
					"request": {
						"method": "GET",
						"header": [],
						"url": {
							"raw": "localhost:8080/produtos/:id",
							"host": [
								"localhost"
							],
							"port": "8080",
							"path": [
								"produtos",
								":id"
							],
							"variable": [
								{
									"key": "id",
									"value": "5"
								}
							]
						}
					},
					"response": []
				},
				{
					"name": "Editar",
					"request": {
						"method": "PUT",
						"header": [],
						"body": {
							"mode": "raw",
							"raw": "{\n    \"id\": 5,\n    \"nome\": \"Beirute\",\n    \"descricao\": \"Beirute especial\",\n    \"categoria\": \"LANCHE\",\n    \"valor\": 89.99,\n    \"tempo_preparo\": 12,\n    \"imagem\": {\n        \"id\": 7,\n        \"caminho\": \"/beirute.png\"\n    }\n}",
							"options": {
								"raw": {
									"language": "json"
								}
							}
						},
						"url": {
							"raw": "localhost:8080/produtos",
							"host": [
								"localhost"
							],
							"port": "8080",
							"path": [
								"produtos"
							]
						}
					},
					"response": []
				},
				{
					"name": "Alterar disponibilidade",
					"request": {
						"method": "PATCH",
						"header": [],
						"url": {
							"raw": "localhost:8080/produtos/:id/disponivel/:disponivel",
							"host": [
								"localhost"
							],
							"port": "8080",
							"path": [
								"produtos",
								":id",
								"disponivel",
								":disponivel"
							],
							"variable": [
								{
									"key": "id",
									"value": "5"
								},
								{
									"key": "disponivel",
									"value": "true"
								}
							]
						}
					},
					"response": []
				}
			]
		},
		{
			"name": "Cliente",
			"item": [
				{
					"name": "Cadastrar",
					"request": {
						"method": "POST",
						"header": [
							{
								"key": "Content-Type",
								"value": "application/json"
							}
						],
						"body": {
							"mode": "raw",
							"raw": "{\n    \"nome\": \"Mel\",\n    \"email\": \"test@test.com\",\n    \"cpf\": \"414.515.810-50\"\n}"
						},
						"url": {
							"raw": "http://localhost:8080/clientes/cpf",
							"protocol": "http",
							"host": [
								"localhost"
							],
							"port": "8080",
							"path": [
								"clientes",
								"cpf"
							]
						}
					},
					"response": []
				},
				{
					"name": "Obter por CPF",
					"request": {
						"method": "GET",
						"header": [],
						"url": {
							"raw": "http://localhost:8080/clientes/cpf/:cpf",
							"protocol": "http",
							"host": [
								"localhost"
							],
							"port": "8080",
							"path": [
								"clientes",
								"cpf",
								":cpf"
							],
							"variable": [
								{
									"key": "cpf",
									"value": "414.515.810-50"
								}
							]
						}
					},
					"response": []
				}
			]
		},
		{
			"name": "Pedido",
			"item": [
				{
					"name": "Cadastrar",
					"request": {
						"method": "POST",
						"header": [
							{
								"key": "accept",
								"value": "application/json"
							},
							{
								"key": "Content-Type",
								"value": "application/json"
							}
						],
						"body": {
							"mode": "raw",
							"raw": "{\n    \"cliente_id\": 2,\n    \"produtos\": [\n        {\n            \"produto_id\": 5,\n            \"quantidade\": 1,\n            \"comentario\": \"Sem salada\"\n        }\n    ]\n}"
						},
						"url": {
							"raw": "http://localhost:8080/pedidos",
							"protocol": "http",
							"host": [
								"localhost"
							],
							"port": "8080",
							"path": [
								"pedidos"
							]
						}
					},
					"response": []
				},
				{
					"name": "Obter",
					"request": {
						"method": "GET",
						"header": [],
						"url": {
							"raw": "http://localhost:8080/pedidos",
							"protocol": "http",
							"host": [
								"localhost"
							],
							"port": "8080",
							"path": [
								"pedidos"
							]
						}
					},
					"response": []
				},
				{
					"name": "Atualizar status",
					"request": {
						"method": "PATCH",
						"header": [
							{
								"key": "Content-Type",
								"value": "application/json"
							}
						],
						"body": {
							"mode": "raw",
							"raw": "{\n    \"pedido_id\": 1,\n    \"status\": \"PRONTO\"\n}"
						},
						"url": {
							"raw": "http://localhost:8080/pedidos/status",
							"protocol": "http",
							"host": [
								"localhost"
							],
							"port": "8080",
							"path": [
								"pedidos",
								"status"
							]
						}
					},
					"response": []
				}
			]
		},
		{
			"name": "Categoria",
			"item": [
				{
					"name": "Listar",
					"request": {
						"method": "GET",
						"header": [],
						"url": {
							"raw": "http://localhost:8080/categorias",
							"protocol": "http",
							"host": [
								"localhost"
							],
							"port": "8080",
							"path": [
								"categorias"
							]
						}
					},
					"response": []
				}
			]
		},
		{
			"name": "Pagamento",
			"item": [
				{
					"name": "Finalizar",
					"request": {
						"method": "POST",
						"header": [
							{
								"key": "Content-Type",
								"value": "application/json"
							}
						],
						"body": {
							"mode": "raw",
							"raw": "{\n    \"action\": \"payment.created\",\n    \"api_version\": \"v1\",\n    \"data\": {\n        \"id\": \"62923768353\"\n    },\n    \"date_created\": \"2023-09-02T01:03:23Z\",\n    \"id\": 107342936916,\n    \"live_mode\": true,\n    \"type\": \"payment\",\n    \"user_id\": \"1443012156\"\n}"
						},
						"url": {
							"raw": "http://localhost:8080/pagamentos/finalizar?data.id=62923768353&type=payment",
							"protocol": "http",
							"host": [
								"localhost"
							],
							"port": "8080",
							"path": [
								"pagamentos",
								"finalizar"
							],
							"query": [
								{
									"key": "data.id",
									"value": "62923768353"
								},
								{
									"key": "type",
									"value": "payment"
								}
							]
						}
					},
					"response": []
				},
				{
					"name": "Consultar status",
					"request": {
						"method": "GET",
						"header": [],
						"url": {
							"raw": "http://localhost:8080/pedidos/:id/pagamento/status",
							"protocol": "http",
							"host": [
								"localhost"
							],
							"port": "8080",
							"path": [
								"pedidos",
								":id",
								"pagamento",
								"status"
							],
							"variable": [
								{
									"key": "id",
									"value": "4"
								}
							]
						}
					},
					"response": []
				}
			]
		}
	]
}
```