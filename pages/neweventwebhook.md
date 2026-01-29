# Receive new event notifications

## Event Webhook Endpoint

This endpoint receives webhook notifications for various events in the system.

### Supported Event Types
  For more information, see [API Notifications Documentation](https://developer.interlace.money/v3.0/docs/api-notifications#/) 

### Security
- All webhook payloads include a `resource` field containing JSON data
- Use the `resource` field to verify the webhook signature
- Ensure your endpoint responds with HTTP 200 status code and response with `{"received":true}` 

### Retry Policy
- Failed webhooks will be retried up to 16 times
- Retry intervals: 10 sec, 30 sec, 1 minutes,2 minutes etc..
- Webhooks that continue to fail will be marked as failed

### Best Practices
1. **Idempotency**: Use the `requestId` to ensure duplicate events are handled properly
2. **Quick Response**: Respond quickly (within 5 seconds) to avoid timeouts
3. **Validation**: Always validate the event payload before processing
4. **Error Handling**: Return appropriate HTTP status codes for different scenarios 

**Important Note**: The receiver side system **must be capable of handling duplicate notifications**. If such handling is not implemented, the merchant shall bear all financial risks (such as duplicate account crediting) caused by duplicate notifications.

<br />

# OpenAPI definition

```json
{
  "openapi": "3.1.0",
  "info": {
    "title": "Webhook API",
    "version": "1.0.0",
    "description": "Webhook for receiving event notifications"
  },
  "servers": [
    {
      "url": "https://api.example.com/webhook/url"
    }
  ],
  "webhooks": {
    "Event": {
      "post": {
        "summary": "Receive new event notifications",
        "description": "## Event Webhook Endpoint\n\nThis endpoint receives webhook notifications for various events in the system.\n\n### Supported Event Types\n  For more information, see [API Notifications Documentation](https://developer.interlace.money/v3.0/docs/api-notifications#/) \n\n### Security\n- All webhook payloads include a `resource` field containing JSON data\n- Use the `resource` field to verify the webhook signature\n- Ensure your endpoint responds with HTTP 200 status code and response with `{\"received\":true}` \n\n### Retry Policy\n- Failed webhooks will be retried up to 16 times\n- Retry intervals: 10 sec, 30 sec, 1 minutes,2 minutes etc..\n- Webhooks that continue to fail will be marked as failed\n\n### Best Practices\n1. **Idempotency**: Use the `requestId` to ensure duplicate events are handled properly\n2. **Quick Response**: Respond quickly (within 5 seconds) to avoid timeouts\n3. **Validation**: Always validate the event payload before processing\n4. **Error Handling**: Return appropriate HTTP status codes for different scenarios \n\n**Important Note**: The receiver side system **must be capable of handling duplicate notifications**. If such handling is not implemented, the merchant shall bear all financial risks (such as duplicate account crediting) caused by duplicate notifications.",
        "operationId": "newEventWebhook",
        "parameters": [
          {
            "name": "Signature-Method",
            "in": "header",
            "required": true,
            "schema": {
              "type": "string",
              "example": "HMAC-SHA256"
            },
            "description": "The method used to generate the signature"
          },
          {
            "name": "Signature",
            "in": "header",
            "required": true,
            "schema": {
              "type": "string",
              "example": "Sj972aD0pmG+zClb7mKoUBZbQd5KlAyxaCKHUSMpBME="
            },
            "description": "HMAC signature for request verification"
          },
          {
            "name": "Timestamp",
            "in": "header",
            "required": true,
            "schema": {
              "type": "string",
              "example": "1756864783911"
            },
            "description": "Unix timestamp in milliseconds when the request was sent"
          },
          {
            "name": "Content-Type",
            "in": "header",
            "required": true,
            "schema": {
              "type": "string",
              "example": "application/json"
            },
            "description": "Media type of the request body"
          }
        ],
        "requestBody": {
          "content": {
            "application/json": {
              "schema": {
                "type": "object",
                "properties": {
                  "id": {
                    "type": "string",
                    "description": "Unique identifier for the event",
                    "example": "req_1234567890abcdef"
                  },
                  "eventType": {
                    "type": "string",
                    "description": "Type of event",
                    "example": "ORDER.CREATED"
                  },
                  "code": {
                    "type": "string",
                    "description": "code",
                    "example": "000000"
                  },
                  "message": {
                    "type": "string",
                    "description": "message",
                    "example": ""
                  },
                  "createTime": {
                    "type": "string",
                    "description": "Time of event occurrence",
                    "example": "1757657700094"
                  },
                  "resource": {
                    "type": "string",
                    "description": "Event-specific data,JSON format, Use this field to check sign",
                    "example": "{\"orderId\":\"order_123\",\"amount\":99.99,\"currency\":\"USD\",\"customerId\":\"cust_456\"}"
                  }
                },
                "required": [
                  "id",
                  "eventType",
                  "createTime",
                  "resource",
                  "code",
                  "message"
                ]
              },
              "examples": {
                "orderCreated": {
                  "summary": "Card Created Event",
                  "value": {
                    "id": "req_1234567890abcdef",
                    "eventType": "card.created",
                    "createTime": "1757657700094",
                    "resource": "{\"cardId\":\"order_123\"}"
                  }
                }
              }
            }
          }
        },
        "responses": {
          "200": {
            "description": "Success handle event",
            "content": {
              "application/json": {
                "schema": {
                  "type": "object",
                  "properties": {
                    "received": {
                      "type": "boolean",
                      "description": "received",
                      "example": true
                    }
                  }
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