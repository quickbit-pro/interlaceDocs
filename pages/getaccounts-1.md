# List all accounts

Retrieve a list of all accounts available for the authenticated user or organization. The response includes account ident

# OpenAPI definition

```json
{
  "openapi": "3.0.1",
  "info": {
    "title": "Core Resource",
    "description": "Interface Developer Document",
    "version": "v3"
  },
  "externalDocs": {
    "description": "Interface Developer",
    "url": "https://developer.interlace.money/"
  },
  "servers": [
    {
      "url": "https://api-sandbox.interlace.money",
      "description": "Sandbox"
    }
  ],
  "paths": {
    "/open-api/v3/accounts": {
      "get": {
        "tags": [
          "Accounts"
        ],
        "summary": "List all accounts",
        "description": "Retrieve a list of all accounts available for the authenticated user or organization. The response includes account ident",
        "operationId": "getAccounts",
        "parameters": [
          {
            "name": "accountId",
            "in": "query",
            "description": "The UUID of the Account.",
            "required": true,
            "schema": {
              "type": "string",
              "description": "The UUID of the Account.",
              "format": "uuid"
            }
          },
          {
            "name": "displayId",
            "in": "query",
            "description": "The unique numeric ID assigned.",
            "required": false,
            "schema": {
              "type": "string",
              "description": "The unique numeric ID assigned."
            }
          },
          {
            "name": "limit",
            "in": "query",
            "description": "Limits the number of items to be returned.",
            "required": false,
            "schema": {
              "maximum": 100,
              "minimum": 1,
              "type": "string",
              "description": "Limits the number of items to be returned.",
              "format": "number",
              "example": 10,
              "default": "10"
            },
            "example": 10
          },
          {
            "name": "page",
            "in": "query",
            "description": "The page to be returned, counting from 1 as the first page.",
            "required": false,
            "schema": {
              "minimum": 1,
              "type": "string",
              "description": "The page to be returned, counting from 1 as the first page.",
              "format": "number",
              "example": 1,
              "default": "1"
            },
            "example": 1
          }
        ],
        "responses": {
          "200": {
            "description": "OK",
            "content": {
              "application/json": {
                "schema": {
                  "required": [
                    "data"
                  ],
                  "type": "object",
                  "properties": {
                    "code": {
                      "type": "string",
                      "description": "Error code",
                      "example": "400001"
                    },
                    "message": {
                      "type": "string",
                      "description": "Error message",
                      "example": "Invalid parameter"
                    },
                    "data": {
                      "required": [
                        "list",
                        "total"
                      ],
                      "type": "object",
                      "properties": {
                        "total": {
                          "type": "integer",
                          "description": "total number",
                          "format": "int64"
                        },
                        "list": {
                          "type": "array",
                          "description": "data list",
                          "items": {
                            "required": [
                              "createTime",
                              "displayId",
                              "id",
                              "parentAccountId",
                              "status",
                              "type",
                              "verifiedName",
                              "verifiedNameEn"
                            ],
                            "type": "object",
                            "properties": {
                              "id": {
                                "type": "string",
                                "description": "Unique ID generated for the account entity."
                              },
                              "type": {
                                "type": "integer",
                                "description": "account type 0:api client 1:api client customer",
                                "format": "int32"
                              },
                              "status": {
                                "type": "string",
                                "description": "The status of account object. Possible values:`NA`, `ACTIVE`, `CONTROL`, `PENDING`, `FROZEN`,`CLEARED`"
                              },
                              "verifiedName": {
                                "type": "string",
                                "description": "account name"
                              },
                              "verifiedNameEn": {
                                "type": "string",
                                "description": "account name english"
                              },
                              "displayId": {
                                "type": "string",
                                "description": "The unique numeric ID assigned."
                              },
                              "createTime": {
                                "type": "string",
                                "description": "The create time of the account."
                              },
                              "parentAccountId": {
                                "type": "string",
                                "description": "The ID of the parent account."
                              }
                            },
                            "description": "data list",
                            "x-readme-ref-name": "Account"
                          }
                        }
                      },
                      "description": "data",
                      "x-readme-ref-name": "AccountPageResponse"
                    }
                  },
                  "x-readme-ref-name": "AccountPageRespDTO"
                },
                "example": {
                  "code": "000000",
                  "message": "success",
                  "data": {
                    "list": [
                      {
                        "id": "cae9efe2-b577-4632-8c57-8822ddb8542a",
                        "createTime": "1755498145103",
                        "type": 0,
                        "status": "ACTIVE",
                        "verifiedName": "wangwu0213",
                        "verifiedNameEn": "wangwu0213",
                        "displayId": "251759",
                        "parentAccountId": "e32e5987-00a3-4392-9c4a-61fdc84c1a86"
                      }
                    ],
                    "total": 1
                  }
                }
              }
            }
          },
          "400": {
            "description": "Bad Request",
            "content": {
              "application/json": {
                "schema": {
                  "type": "object",
                  "properties": {
                    "code": {
                      "type": "string",
                      "description": "Error code",
                      "example": "400001"
                    },
                    "message": {
                      "type": "string",
                      "description": "Error message",
                      "example": "Invalid parameter"
                    }
                  },
                  "x-readme-ref-name": "ErrorResult"
                },
                "example": {
                  "code": "40001",
                  "message": "Invalid parameter"
                }
              }
            }
          }
        },
        "security": [
          {
            "ApiKeyAuth": []
          }
        ]
      }
    }
  },
  "components": {
    "securitySchemes": {
      "ApiKeyAuth": {
        "type": "apiKey",
        "description": "API Key",
        "name": "x-access-token",
        "in": "header"
      }
    }
  }
}
```