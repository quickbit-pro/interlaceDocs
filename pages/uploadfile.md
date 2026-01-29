# Upload files

File upload interface, used to upload files to the platform, supporting batch file stream upload.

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
    "/open-api/v3/files/upload": {
      "post": {
        "tags": [
          "Common Interface"
        ],
        "summary": "Upload files",
        "description": "File upload interface, used to upload files to the platform, supporting batch file stream upload.",
        "operationId": "uploadFile",
        "requestBody": {
          "content": {
            "multipart/form-data": {
              "schema": {
                "required": [
                  "accountId",
                  "files"
                ],
                "type": "object",
                "properties": {
                  "files": {
                    "type": "string",
                    "format": "binary"
                  },
                  "accountId": {
                    "type": "string",
                    "description": "Account ID",
                    "example": "ba0a5c6d-ee96-4c44-82f1-dc306d325d8e"
                  }
                },
                "x-readme-ref-name": "FileUploadReqDTO"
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
                      "type": "array",
                      "description": "data",
                      "items": {
                        "type": "object",
                        "properties": {
                          "id": {
                            "type": "string",
                            "description": "File ID"
                          },
                          "accountId": {
                            "type": "string",
                            "description": "Account ID",
                            "example": "ba0a5c6d-ee96-4c44-82f1-dc306d325d8e"
                          },
                          "createTime": {
                            "type": "string",
                            "description": "Creation time",
                            "example": "1755501328659"
                          }
                        },
                        "description": "data",
                        "x-readme-ref-name": "OpenApiFileV3UploadVO"
                      }
                    }
                  },
                  "x-readme-ref-name": "OpenApiFileV3UploadDataVO"
                },
                "example": {
                  "code": "000000",
                  "message": "success",
                  "data": [
                    {
                      "id": "1234567890",
                      "accountId": "ba0a5c6d-ee96-4c44-82f1-dc306d325d8e",
                      "createTime": "1754994030000"
                    },
                    {
                      "id": "10987654321",
                      "accountId": "ba0a5c6d-ee96-4c44-82f1-dc306d325d8e",
                      "createTime": "1754994040000"
                    }
                  ]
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
                  "code": "400001",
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