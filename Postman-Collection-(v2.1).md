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
							"raw": "{\n    \"nome\": \"Beirute\",\n    \"descricao\": \"Beirute da casa\",\n    \"categoria\": \"LANCHE\",\n    \"valor\": 36.99,\n    \"tempo_preparo\": 10,\n    \"imagem\": \"/beirute.png\"\n}",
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
									"value": "LANCHE"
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
									"value": "5"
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
									"value": "1"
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
							"raw": "{\n    \"id\": 6,\n    \"nome\": \"Beirute\",\n    \"descricao\": \"Beirute especial\",\n    \"categoria\": \"LANCHE\",\n    \"valor\": 39.99,\n    \"tempo_preparo\": 12,\n    \"imagem\": {\n        \"id\": 7,\n        \"caminho\": \"/beirute.png\"\n    }\n}",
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
									"value": "6"
								},
								{
									"key": "disponivel",
									"value": "false"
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
							"raw": "{\n    \"nome\": \"Mel\",\n    \"email\": \"test@test.com\",\n    \"cpf\": \"111.111.111-14\"\n}"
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
									"value": "111.111.111-14"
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
							"raw": "{\n    \"cliente_id\": 1,\n    \"produtos\": [\n        {\n            \"produto_id\": 1,\n            \"quantidade\": 1\n        },\n        {\n            \"produto_id\": 6,\n            \"quantidade\": 3,\n            \"comentario\": \"Sem salada\"\n        }\n    ]\n}"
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
					"name": "Obter por status",
					"request": {
						"method": "GET",
						"header": [],
						"url": {
							"raw": "http://localhost:8080/pedidos?dataInicial=2023-07-06T00:00:00-03:00&dataFinal=2023-07-07T23:45:00-03:00&status=RECEBIDO",
							"protocol": "http",
							"host": [
								"localhost"
							],
							"port": "8080",
							"path": [
								"pedidos"
							],
							"query": [
								{
									"key": "dataInicial",
									"value": "2023-07-06T00:00:00-03:00"
								},
								{
									"key": "dataFinal",
									"value": "2023-07-07T23:45:00-03:00"
								},
								{
									"key": "status",
									"value": "RECEBIDO"
								}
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
							"raw": "{\n    \"pedido_id\": 1,\n    \"status\": \"FINALIZADO\"\n}"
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
		}
	]
}
```