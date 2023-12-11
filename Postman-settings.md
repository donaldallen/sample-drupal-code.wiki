Below is the export of the testing endpoints we use for Third Party Database for ABC CLIENT.

### Important - Only work on test database
* **Test Database**: http://blackboard_test.abc_client.org/api/uwapi/
* **Production Database**: http://blackboard.abc_client.org/api/uwapi/

The endpoint in the Postman should only reference the test database, which is `http://blackboard_test.abc_client.org/api/uwapi/`. You can totally make requests to the Production Database, but you should only do that to `GET` data, never to `POST`.

**Note**: You must be connected to the Yellow Pencil VPN in order for this to work.

Save the following in a .json file on your local and import it into [Postman](https://www.postman.com/).

```json
{
	"info": {
		"_postman_id": "247e34f2-e927-4829-a686-dd76c9eac42e",
		"name": "Third Party Database",
		"schema": "https://schema.getpostman.com/json/collection/v2.1.0/collection.json",
		"_exporter_id": "8282972"
	},
	"item": [
		{
			"name": "Member",
			"protocolProfileBehavior": {
				"disableBodyPruning": true
			},
			"request": {
				"method": "GET",
				"header": [
					{
						"key": "Content-Type",
						"name": "Content-Type",
						"value": "application/json",
						"type": "text"
					}
				],
				"body": {
					"mode": "raw",
					"raw": ""
				},
				"url": {
					"raw": "http://blackboard_test.abc_client.org/api/uwapi/member/409945",
					"protocol": "http",
					"host": [
						"blackboard_test",
						"abc_client",
						"org"
					],
					"path": [
						"api",
						"uwapi",
						"member",
						"409945"
					]
				}
			},
			"response": []
		},
		{
			"name": "Update Member Dues Status",
			"request": {
				"method": "POST",
				"header": [
					{
						"key": "Content-Type",
						"name": "Content-Type",
						"value": "application/json",
						"type": "text"
					}
				],
				"body": {
					"mode": "raw",
					"raw": "{\n    \"PersonID\": 409945,\n    \"DuesStatus\": \"Unsigned Dues\"\n}"
				},
				"url": {
					"raw": "http://blackboard_test.abc_client.org/api/uwapi/member/409945",
					"protocol": "http",
					"host": [
						"blackboard_test",
						"abc_client",
						"org"
					],
					"path": [
						"api",
						"uwapi",
						"member",
						"409945"
					]
				}
			},
			"response": []
		},
		{
			"name": "Member Job",
			"request": {
				"method": "GET",
				"header": [],
				"url": {
					"raw": "http://blackboard_test.abc_client.org/api/uwapi/memberjob?PersonID=100259",
					"protocol": "http",
					"host": [
						"blackboard_test",
						"abc_client",
						"org"
					],
					"path": [
						"api",
						"uwapi",
						"memberjob"
					],
					"query": [
						{
							"key": "PersonID",
							"value": "100259"
						}
					]
				}
			},
			"response": []
		},
		{
			"name": "Employer",
			"request": {
				"method": "GET",
				"header": [],
				"url": {
					"raw": "http://blackboard_test.abc_client.org/api/uwapi/memberjob?PersonID=300255",
					"protocol": "http",
					"host": [
						"blackboard_test",
						"abc_client",
						"org"
					],
					"path": [
						"api",
						"uwapi",
						"memberjob"
					],
					"query": [
						{
							"key": "PersonID",
							"value": "300255"
						}
					]
				}
			},
			"response": []
		},
		{
			"name": "Work Location",
			"request": {
				"method": "GET",
				"header": [],
				"url": {
					"raw": "http://blackboard_test.abc_client.org/api/uwapi/memberjob?PersonID=300255",
					"protocol": "http",
					"host": [
						"blackboard_test",
						"abc_client",
						"org"
					],
					"path": [
						"api",
						"uwapi",
						"memberjob"
					],
					"query": [
						{
							"key": "PersonID",
							"value": "300255"
						}
					]
				}
			},
			"response": []
		},
		{
			"name": "Member Position",
			"request": {
				"method": "GET",
				"header": [],
				"url": {
					"raw": "http://blackboard_test.abc_client.org/api/uwapi/memberposition?PersonID=492274",
					"protocol": "http",
					"host": [
						"blackboard_test",
						"abc_client",
						"org"
					],
					"path": [
						"api",
						"uwapi",
						"memberposition"
					],
					"query": [
						{
							"key": "PersonID",
							"value": "492274"
						}
					]
				}
			},
			"response": []
		},
		{
			"name": "Chapters",
			"request": {
				"method": "GET",
				"header": [],
				"url": {
					"raw": "http://blackboard_test.abc_client.org/api/uwapi/memberposition?PersonID=300255",
					"protocol": "http",
					"host": [
						"blackboard_test",
						"abc_client",
						"org"
					],
					"path": [
						"api",
						"uwapi",
						"memberposition"
					],
					"query": [
						{
							"key": "PersonID",
							"value": "300255"
						}
					]
				}
			},
			"response": []
		},
		{
			"name": "Chapters (Active)",
			"request": {
				"method": "GET",
				"header": [],
				"url": {
					"raw": "http://blackboard_test.abc_client.org/api/uwapi/memberposition?PersonID=300255",
					"protocol": "http",
					"host": [
						"blackboard_test",
						"abc_client",
						"org"
					],
					"path": [
						"api",
						"uwapi",
						"memberposition"
					],
					"query": [
						{
							"key": "PersonID",
							"value": "300255"
						}
					]
				}
			},
			"response": []
		}
	],
	"auth": {
		"type": "basic",
		"basic": [
			{
				"key": "password",
				"value": "h@bbY<TL=/wzL5!F",
				"type": "string"
			},
			{
				"key": "username",
				"value": "BlackboardAPIUser",
				"type": "string"
			}
		]
	},
	"event": [
		{
			"listen": "prerequest",
			"script": {
				"type": "text/javascript",
				"exec": [
					""
				]
			}
		},
		{
			"listen": "test",
			"script": {
				"type": "text/javascript",
				"exec": [
					""
				]
			}
		}
	]
}
```

After importing you should see the following in Postman:

![CleanShot 2023-07-21 at 11 01 53](https://github.com/donaldallen/sample-drupal-code/assets/453784/9a43eb38-faf8-41ff-9482-8da84347cb47)
