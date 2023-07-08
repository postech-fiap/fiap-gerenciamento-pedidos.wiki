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
							"raw": "{\n    \"nome\": \"Hamburger 3\",\n    \"descricao\": \"Hamburger triplo 3\",\n    \"categoria\": \"LANCHE\",\n    \"valor\": 50.99,\n    \"tempo_preparo\": 150,\n    \"imagem\": \"hamburger3.png\"\n}",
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
							"raw": "localhost:8080/produtos/categoria/LANCHE",
							"host": [
								"localhost"
							],
							"port": "8080",
							"path": [
								"produtos",
								"categoria",
								"LANCHE"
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
							"raw": "localhost:8080/produtos/8",
							"host": [
								"localhost"
							],
							"port": "8080",
							"path": [
								"produtos",
								"8"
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
							"raw": "localhost:8080/produtos/63",
							"host": [
								"localhost"
							],
							"port": "8080",
							"path": [
								"produtos",
								"63"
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
							"raw": "{\n    \"id\": 8,\n    \"nome\": \"eeeeeeee\",\n    \"descricao\": \"eeeeeeee\",\n    \"categoria\": \"LANCHE\",\n    \"valor\": 3,\n    \"tempo_preparo\": 2,\n    \"imagem\": {\n        \"caminho\": \"sssss.jpg\"\n    }\n}",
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
							"raw": "localhost:8080/produtos/11/disponivel/true",
							"host": [
								"localhost"
							],
							"port": "8080",
							"path": [
								"produtos",
								"11",
								"disponivel",
								"true"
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
							"raw": "http://localhost:8080/clientes/cpf/111.111.111-14",
							"protocol": "http",
							"host": [
								"localhost"
							],
							"port": "8080",
							"path": [
								"clientes",
								"cpf",
								"111.111.111-14"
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
							"raw": "{\n    \"cliente_id\": 2,\n    \"produtos\": [\n        {\n            \"produto_id\": 6,\n            \"quantidade\": 1\n        },\n \n        {\n            \"produto_id\": 8,\n            \"quantidade\": 3,\n            \"comentario\": \"Sem salada\"\n        }\n    ]\n}"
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
							"raw": "http://localhost:8080/pedidos?status=RECEBIDO",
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
									"value": "2023-06-25T00:00:00-03:00",
									"disabled": true
								},
								{
									"key": "dataFinal",
									"value": "2023-06-25T16:25:00-03:00",
									"disabled": true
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
				}
			]
		}
	]
}
```