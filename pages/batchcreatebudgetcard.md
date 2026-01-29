# Batch Create Budget Card

## Card Issuance Tutorials

| Mode                        | Documentation Link                                                                                                                                                        |
| --------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| MoR Mode - Business Use     | <Anchor label="View Docs" target="_blank" href="/v3.0/docs/card-issuance-integration-for-mor-mode-business-use#/">View Docs</Anchor>                                      |
| MoR Mode - Consumer Use     | <Anchor label="View Docs" target="_blank" href="https://developer.interlace.money/v3.0/docs/card-issuance-integration-for-mor-mode-consumer-use#/">View Docs</Anchor>     |
| Gateway Mode - Business Use | <Anchor label="View Docs" target="_blank" href="https://developer.interlace.money/v3.0/docs/card-issuance-integration-for-gateway-mode-business-use#/">View Docs</Anchor> |
| Gateway Mode - Consumer Use | <Anchor label="View Docs" target="_blank" href="https://developer.interlace.money/v3.0/docs/card-issuance-integration-for-gateway-mode-consumer-use#/">View Docs</Anchor> |
| Distributor                 | <Anchor label="View Docs" target="_blank" href="https://developer.interlace.money/v3.0/docs/distributor-api-integration#/">View Docs</Anchor>                             |
| Issuing Physical Cards      | <Anchor label="View Docs" target="_blank" href="/v3.0/docs/issuing-physical-cards#/">View Docs</Anchor>                                                                   |

<div
  dangerouslySetInnerHTML={{ __html: `
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Batch Card Issuance API - Submission Limit Alert</title>
    <style>
        .card-limit-alert {
            width: 100%;
            max-width: 600px;
            padding: 16px 20px;
            margin: 20px 0;
            border-radius: 8px;
            background-color: #fff8e6;
            border-left: 4px solid #ffc107;
            box-sizing: border-box;
        }
        .alert-title {
            font-size: 16px;
            font-weight: 600;
            color: #e65100;
            margin: 0 0 8px 0;
        }
        .alert-content {
            font-size: 14px;
            color: #333;
            line-height: 1.5;
            margin: 0;
        }
        .alert-emphasis {
            color: #e65100;
            font-weight: 600;
        }
    </style>
</head>
<body>
    <div class="card-limit-alert">
        <h3 class="alert-title">Batch Card Issuance API - Submission Quantity Limit</h3>
        <p class="alert-content">To ensure API stability and data processing efficiency, when using this batch card issuance API, you can submit information for <span class="alert-emphasis">a maximum of 100 cards at a time</span>.</p>
        <p class="alert-content">If you need to process more than 100 cards, please split the request into multiple submissions to avoid API timeouts or failures caused by excessive data volume.</p>
    </div>
</body>
</html>
` }}
/>

# OpenAPI definition

```json
{
  "openapi": "3.0.1",
  "info": {
    "title": "Infinity Card",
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
    "/open-api/v3/budget-cards": {
      "post": {
        "tags": [
          "Card"
        ],
        "summary": "Batch Create Budget Card",
        "operationId": "batchCreateBudgetCard",
        "parameters": [
          {
            "name": "Idempotency-Key",
            "in": "header",
            "description": "Universally unique identifier idempotency key. This key is utilized to ensure exactly-once execution of mutating requests.",
            "required": true,
            "schema": {
              "type": "string"
            }
          }
        ],
        "requestBody": {
          "content": {
            "application/json": {
              "schema": {
                "type": "array",
                "items": {
                  "title": "Create Budget Card",
                  "required": [
                    "accountId",
                    "binId",
                    "budgetId",
                    "cardMode",
                    "cardholderId",
                    "referenceId"
                  ],
                  "type": "object",
                  "properties": {
                    "accountId": {
                      "type": "string",
                      "description": "The UUID of the Account.",
                      "format": "uuid"
                    },
                    "binId": {
                      "type": "string",
                      "description": "The Id of the bin."
                    },
                    "cardMode": {
                      "type": "string",
                      "description": "Card mode. Example: VIRTUAL_CARD",
                      "enum": [
                        "PHYSICAL_CARD",
                        "VIRTUAL_CARD"
                      ]
                    },
                    "useType": {
                      "type": "string",
                      "description": "Custom use type. Example: Online advertising"
                    },
                    "label": {
                      "type": "string",
                      "description": "Custom card label or tag"
                    },
                    "cardholderId": {
                      "type": "string",
                      "description": "cardholder id"
                    },
                    "physicalCardDesignId": {
                      "type": "string",
                      "description": "Physical Card Design ID."
                    },
                    "referenceId": {
                      "type": "string",
                      "description": "A unique identifier assigned by you for each card. This value must be unique per card request and will be used later to query or track the corresponding card."
                    },
                    "budgetId": {
                      "type": "string",
                      "description": "The UUID of the Budget.",
                      "format": "uuid"
                    }
                  },
                  "description": "Create Budget Card",
                  "x-readme-ref-name": "CreateBudgetCardReqDTO"
                }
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
                      "required": [
                        "batchNumber",
                        "taskId"
                      ],
                      "type": "object",
                      "properties": {
                        "batchNumber": {
                          "type": "string",
                          "description": "Batch number."
                        },
                        "taskId": {
                          "type": "string",
                          "description": "taskId."
                        }
                      },
                      "x-readme-ref-name": "BatchCard"
                    }
                  },
                  "x-readme-ref-name": "BatchCardRespDTO"
                },
                "example": {
                  "code": "000000",
                  "message": "success",
                  "data": {
                    "batchNumber": "3e7f9d2b-4a5c-8e1b-2d5f-7a9b4c6d1e3f",
                    "taskId": "4874986465454854985f"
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