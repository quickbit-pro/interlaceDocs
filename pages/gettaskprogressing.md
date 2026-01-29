# Get task process

Retrieve the current progress of a task by its task ID.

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
    "/open-api/v3/task": {
      "get": {
        "tags": [
          "Common Interface"
        ],
        "summary": "Get task process",
        "description": "Retrieve the current progress of a task by its task ID.",
        "operationId": "getTaskProgressing",
        "parameters": [
          {
            "name": "accountId",
            "in": "query",
            "description": "Account ID",
            "required": true,
            "schema": {
              "type": "string",
              "description": "Account ID",
              "example": "ca0a5c6d-ee96-4c44-82f1-dc306d325d8e"
            },
            "example": "ca0a5c6d-ee96-4c44-82f1-dc306d325d8e"
          },
          {
            "name": "taskId",
            "in": "query",
            "description": "Task ID",
            "required": true,
            "schema": {
              "type": "string",
              "description": "Task ID",
              "example": 1755501328659
            },
            "example": 1755501328659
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
                      "type": "object",
                      "properties": {
                        "taskId": {
                          "type": "string",
                          "description": "Task ID",
                          "example": "1955903027719811074"
                        },
                        "doneNum": {
                          "type": "integer",
                          "description": "Number of completed",
                          "format": "int32",
                          "example": 10
                        },
                        "failedNum": {
                          "type": "integer",
                          "description": "Number of failed",
                          "format": "int32",
                          "example": 10
                        },
                        "totalNum": {
                          "type": "integer",
                          "description": "Total number",
                          "format": "int32",
                          "example": 20
                        },
                        "status": {
                          "type": "string",
                          "description": "Task status\n DONE: Completed\nPROCESSING: In Progress\nFAILED: Failed",
                          "example": "DONE"
                        },
                        "failedReason": {
                          "type": "string",
                          "description": "Task failed reason",
                          "example": "error"
                        }
                      },
                      "description": "data",
                      "x-readme-ref-name": "OpenApiV3ProgressVO"
                    }
                  },
                  "x-readme-ref-name": "OpenApiV3ProgressDataVO"
                },
                "example": {
                  "code": "000000",
                  "message": "success",
                  "data": {
                    "taskId": "1955903027719811074",
                    "doneNum": 10,
                    "failedNum": 10,
                    "totalNum": 20,
                    "status": "DONE",
                    "failedReason": "error"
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