# Generate an access token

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
    "/open-api/v3/oauth/access-token": {
      "post": {
        "tags": [
          "Authentication"
        ],
        "summary": "Generate an access token",
        "operationId": "getAccessToken",
        "requestBody": {
          "content": {
            "application/json": {
              "schema": {
                "required": [
                  "clientId",
                  "code"
                ],
                "type": "object",
                "properties": {
                  "clientId": {
                    "type": "string",
                    "description": "Client ID."
                  },
                  "code": {
                    "type": "string",
                    "description": "Authorization code."
                  }
                },
                "x-readme-ref-name": "AccessTokenReqDTO"
              }
            }
          },
          "required": true
        },
        "responses": {
          "200": {
            "description": "OK",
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
                    },
                    "data": {
                      "required": [
                        "accessToken",
                        "expiresIn",
                        "refreshToken",
                        "timestamp"
                      ],
                      "type": "object",
                      "properties": {
                        "accessToken": {
                          "type": "string",
                          "description": "Interface call credential"
                        },
                        "refreshToken": {
                          "type": "string",
                          "description": "refresh token(valid for 30 days, reauthorization is required after refresh token expires)"
                        },
                        "expiresIn": {
                          "type": "integer",
                          "description": "Certificate validity time, unit: second",
                          "format": "int32"
                        },
                        "timestamp": {
                          "type": "integer",
                          "description": "response time stamp",
                          "format": "int64"
                        }
                      },
                      "x-readme-ref-name": "AccessTokenRespData"
                    }
                  },
                  "x-readme-ref-name": "AccessTokenRespDTO"
                },
                "example": {
                  "code": "000000",
                  "message": "success",
                  "data": {
                    "accessToken": "6da5bf8a64b34ea30cfb75a6a5e8a9a28a59b8a3",
                    "refreshToken": "560d8accee67fb932688e568feca86c6b3866c4a858dce01b4cd66a73d7cc35a",
                    "expiresIn": 86400,
                    "timestamp": 1758169264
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
        }
      }
    }
  }
}
```