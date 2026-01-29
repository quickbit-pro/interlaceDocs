# Get Shipping Information

### Shipping Information Retrieval

This API retrieves the shipping information of a physical card, including:
- **Courier company**
- **Tracking number**
- **Tracking URL**
- **Remarks**

### No Shipping Information Case
If the request succeeds but **no shipping information is found**, the API returns an empty `data` object:

```json
{
  "code": "000000",
  "message": "success",
  "data": {}
}
```


# OpenAPI definition

````json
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
    "/open-api/v3/physical-cards/{id}/shipping-info": {
      "get": {
        "tags": [
          "Physical Card"
        ],
        "summary": "Get Shipping Information",
        "description": "### Shipping Information Retrieval\n\nThis API retrieves the shipping information of a physical card, including:\n- **Courier company**\n- **Tracking number**\n- **Tracking URL**\n- **Remarks**\n\n### No Shipping Information Case\nIf the request succeeds but **no shipping information is found**, the API returns an empty `data` object:\n\n```json\n{\n  \"code\": \"000000\",\n  \"message\": \"success\",\n  \"data\": {}\n}\n```\n",
        "operationId": "getShippingInfo",
        "parameters": [
          {
            "name": "id",
            "in": "path",
            "description": "The UUID of the Card.",
            "required": true,
            "schema": {
              "type": "string",
              "format": "uuid"
            }
          },
          {
            "name": "accountId",
            "in": "query",
            "description": "The UUID of the Account.",
            "required": true,
            "schema": {
              "type": "string",
              "format": "uuid"
            }
          }
        ],
        "responses": {
          "200": {
            "description": "Success",
            "content": {
              "application/json": {
                "schema": {
                  "type": "object",
                  "properties": {
                    "expressCompany": {
                      "type": "string",
                      "description": "Courier company handling the shipment"
                    },
                    "trackingNumber": {
                      "type": "string",
                      "description": "Shipment tracking number"
                    },
                    "trackingUrl": {
                      "type": "string",
                      "description": "Tracking URL for checking shipment status"
                    },
                    "time": {
                      "type": "string",
                      "description": "time"
                    }
                  },
                  "x-readme-ref-name": "ShippingInfoResource"
                },
                "example": {
                  "code": "000000",
                  "message": "success",
                  "data": {
                    "expressCompany": "SF Express",
                    "trackingNumber": "SF1234567890",
                    "trackingUrl": "https://www.sf-express.com/track?num=SF1234567890",
                    "time": "1546272000000"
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
````