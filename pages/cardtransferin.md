# Prepaid Card transfer in

This API allows prepaid card transfer in from Quantum account.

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
    "/open-api/v3/cards/transfer-in": {
      "post": {
        "tags": [
          "Card Transaction"
        ],
        "summary": "Prepaid Card transfer in",
        "description": "This API allows prepaid card transfer in from Quantum account.",
        "operationId": "cardTransferIn",
        "requestBody": {
          "content": {
            "application/json": {
              "schema": {
                "required": [
                  "accountId",
                  "amount",
                  "cardId",
                  "clientTransactionId"
                ],
                "type": "object",
                "properties": {
                  "accountId": {
                    "type": "string",
                    "description": "The UUID of the Account.",
                    "format": "uuid"
                  },
                  "cardId": {
                    "type": "string",
                    "description": "The UUID of the Card.",
                    "format": "uuid"
                  },
                  "clientTransactionId": {
                    "type": "string",
                    "description": "Custom client transaction id"
                  },
                  "amount": {
                    "type": "string",
                    "description": "Transfer in amount"
                  }
                },
                "x-readme-ref-name": "CardTransferInReqDTO"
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
                      "description": "Return code"
                    },
                    "message": {
                      "type": "string",
                      "description": "Error message"
                    },
                    "data": {
                      "type": "object",
                      "properties": {
                        "id": {
                          "type": "string"
                        },
                        "accountId": {
                          "type": "string",
                          "description": "Associated account ID"
                        },
                        "cardId": {
                          "type": "string",
                          "description": "Associated card ID"
                        },
                        "cardholderId": {
                          "type": "string",
                          "description": "Cardholder ID"
                        },
                        "cardTransactionId": {
                          "type": "string",
                          "description": "Card transaction ID"
                        },
                        "currency": {
                          "type": "string",
                          "description": "Currency code"
                        },
                        "amount": {
                          "type": "string",
                          "description": "Transaction amount"
                        },
                        "fee": {
                          "type": "string",
                          "description": "Transaction fee, The fee is not included in the `amount`."
                        },
                        "feeDetails": {
                          "type": "array",
                          "description": "Transaction fee details,Detail items of `fee`",
                          "items": {
                            "type": "object",
                            "properties": {
                              "amount": {
                                "type": "string",
                                "description": "Amount"
                              },
                              "currency": {
                                "type": "string",
                                "description": "Currency code"
                              },
                              "feeType": {
                                "type": "string",
                                "description": "Fee Type: 0:Platform Settlement Fee, 1:Apple Pay Fee, 2:ATM Withdrawal Fee, 3:Reversal Fee, 4:Refund Fee"
                              }
                            },
                            "description": "Transaction feeDetails",
                            "x-readme-ref-name": "FeeDetail"
                          }
                        },
                        "clientTransactionId": {
                          "type": "string",
                          "description": "Client custom transaction ID"
                        },
                        "relatedCardTransactionId": {
                          "type": "string",
                          "description": "Related card transaction ID"
                        },
                        "transactionDisplayId": {
                          "type": "string",
                          "description": "transaction display id"
                        },
                        "type": {
                          "type": "integer",
                          "description": "Transaction type: Values: 0:Credit, 1:Consumption, 2:TransferIn, 3:TransferOut, 9:Fee_Consumption, 10:Declined_Fee, 14:Reversal",
                          "format": "int32"
                        },
                        "status": {
                          "type": "string",
                          "description": "Transaction status. values: CLOSED,PENDING,FAIL"
                        },
                        "merchantName": {
                          "type": "string",
                          "description": "Merchant name"
                        },
                        "mcc": {
                          "type": "string",
                          "description": "Merchant category code (MCC) ,exists in consumer transactions."
                        },
                        "mccCategory": {
                          "type": "string",
                          "description": "Industry category of MCC,exists in consumer transactions."
                        },
                        "merchantCity": {
                          "type": "string",
                          "description": "Merchant city,exists in consumer transactions."
                        },
                        "merchantCountry": {
                          "type": "string",
                          "description": "Merchant country,exists in consumer transactions."
                        },
                        "merchantState": {
                          "type": "string",
                          "description": "Merchant state/province,exists in consumer transactions."
                        },
                        "merchantZipcode": {
                          "type": "string",
                          "description": "Merchant postal code,exists in consumer transactions."
                        },
                        "merchantMid": {
                          "type": "string",
                          "description": "Merchant identification number (MID),exists in consumer transactions."
                        },
                        "transactionTime": {
                          "type": "string",
                          "description": "Transaction time"
                        },
                        "transactionCurrency": {
                          "type": "string",
                          "description": "Original transaction currency"
                        },
                        "transactionAmount": {
                          "type": "string",
                          "description": "Original transaction amount"
                        },
                        "createTime": {
                          "type": "string",
                          "description": "Creation time"
                        },
                        "completeTime": {
                          "type": "string",
                          "description": "CompleteTime time"
                        },
                        "remark": {
                          "type": "string",
                          "description": "Reason for transaction failure"
                        },
                        "detail": {
                          "type": "string",
                          "description": "some merchant info"
                        },
                        "businessCodeList": {
                          "type": "array",
                          "description": "Business code identifiers. The complete list of supported business codes and their meanings can be found in the [Business Code Reference](https://developer.interlace.money/docs/card-business-code-reference).",
                          "items": {
                            "type": "integer",
                            "description": "Business code identifiers. The complete list of supported business codes and their meanings can be found in the [Business Code Reference](https://developer.interlace.money/docs/card-business-code-reference).",
                            "format": "int32"
                          }
                        },
                        "direction": {
                          "type": "integer",
                          "description": "Transaction direction: 1 - Credit (incoming funds), 2 - Debit (outgoing funds)",
                          "format": "int32"
                        }
                      },
                      "description": "List of data items",
                      "x-readme-ref-name": "CardTransactionResource"
                    }
                  },
                  "description": "card transaction resources",
                  "x-readme-ref-name": "CardTransactionResponse"
                },
                "example": {
                  "code": "000000",
                  "message": "success",
                  "data": {
                    "id": "6e3a4808-e20a-4644-bdc0-fdebb279fbdd",
                    "accountId": "ba0a5c6d-ee96-4c44-82f1-dc306d325d8e",
                    "cardId": "d33dd952-d8ea-4259-8b9b-1750d64f0380",
                    "cardTransactionId": "8ec805df-d22c-44a2-922a-5e7064861451",
                    "currency": "USD",
                    "amount": "1",
                    "fee": "0",
                    "feeDetails": [],
                    "clientTransactionId": "",
                    "transactionDisplayId": "2509102101000001",
                    "type": 1,
                    "status": "CLOSED",
                    "merchantName": "",
                    "mcc": "",
                    "mccCategory": "",
                    "merchantCity": "",
                    "merchantCountry": "",
                    "merchantState": "",
                    "merchantZipcode": "",
                    "merchantMid": "",
                    "createTime": "1755672929877",
                    "transactionTime": "1755672929877",
                    "transactionCurrency": "",
                    "transactionAmount": "",
                    "remark": "",
                    "direction": 1,
                    "businessCodeList": [
                      1001
                    ],
                    "detail": "Millaneous General Merchandise US"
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