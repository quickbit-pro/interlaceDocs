# Refresh access token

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
    "/open-api/v3/oauth/refresh-token": {
      "post": {
        "tags": [
          "Authentication"
        ],
        "summary": "Refresh access token",
        "operationId": "refreshAccessToken",
        "requestBody": {
          "content": {
            "application/json": {
              "schema": {
                "required": [
                  "clientId",
                  "refreshToken"
                ],
                "type": "object",
                "properties": {
                  "clientId": {
                    "type": "string",
                    "description": "Client ID."
                  },
                  "refreshToken": {
                    "type": "string",
                    "description": "Refresh token obtained from a previous access token request."
                  }
                },
                "x-readme-ref-name": "RefreshTokenReqDTO"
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
                        "timestamp"
                      ],
                      "type": "object",
                      "properties": {
                        "accessToken": {
                          "type": "string",
                          "description": "Interface call credential"
                        },
                        "expiresIn": {
                          "type": "integer",
                          "description": "Certificate validity time, unit: second",
                          "format": "int64"
                        },
                        "timestamp": {
                          "type": "integer",
                          "description": "response time stamp",
                          "format": "int64"
                        }
                      },
                      "x-readme-ref-name": "RefreshTokenRespData"
                    }
                  },
                  "x-readme-ref-name": "RefreshTokenRespDTO"
                },
                "example": {
                  "code": "000000",
                  "message": "success",
                  "data": {
                    "accessToken": "200e66fc7e1f203f77a1bababee661cbc2f48095",
                    "expiresIn": 86400,
                    "timestamp": 1758265787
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