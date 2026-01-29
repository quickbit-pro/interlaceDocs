# Create a blockchain transfer

A transfer can be made from an existing funded wallet to a blockchain address or another wallet.

# OpenAPI definition

```json
{
  "openapi": "3.0.0",
  "info": {
    "title": "Crypto Connect",
    "version": "v3"
  },
  "externalDocs": {
    "url": "https://developer.interlace.money",
    "description": "Interface Developer"
  },
  "tags": [
    {
      "name": "Blockchain Transfer"
    }
  ],
  "paths": {
    "/open-api/v3/cryptoconnect/transfers": {
      "post": {
        "operationId": "cryptoconnect-create-transfer",
        "summary": "Create a blockchain transfer",
        "description": "A transfer can be made from an existing funded wallet to a blockchain address or another wallet.",
        "parameters": [
          {
            "name": "Idempotency-Key",
            "in": "header",
            "required": false,
            "description": "Universally unique identifier.",
            "schema": {
              "type": "string"
            }
          }
        ],
        "responses": {
          "200": {
            "description": "The request has succeeded.",
            "content": {
              "application/json": {
                "schema": {
                  "type": "object",
                  "required": [
                    "code",
                    "message",
                    "data"
                  ],
                  "properties": {
                    "code": {
                      "type": "string",
                      "description": "Code"
                    },
                    "message": {
                      "type": "string",
                      "description": "Message"
                    },
                    "data": {
                      "allOf": [
                        {
                          "type": "object",
                          "required": [
                            "id",
                            "accountId",
                            "referenceId",
                            "source",
                            "destination",
                            "amount",
                            "fees",
                            "status",
                            "createTime",
                            "completeTime"
                          ],
                          "properties": {
                            "id": {
                              "allOf": [
                                {
                                  "type": "string",
                                  "format": "uuid",
                                  "x-readme-ref-name": "Reference.Common.Types.UUID"
                                }
                              ],
                              "description": "Unique ID generated for the entity."
                            },
                            "accountId": {
                              "allOf": [
                                {
                                  "type": "string",
                                  "format": "uuid",
                                  "x-readme-ref-name": "Reference.Common.Types.UUID"
                                }
                              ],
                              "description": "The UUID of the Account."
                            },
                            "referenceId": {
                              "allOf": [
                                {
                                  "type": "string",
                                  "format": "uuid",
                                  "x-readme-ref-name": "Reference.Common.Types.UUID"
                                }
                              ],
                              "description": "Merchant unique business identifier (UUID v4)."
                            },
                            "source": {
                              "anyOf": [
                                {
                                  "type": "object",
                                  "required": [
                                    "type",
                                    "id"
                                  ],
                                  "properties": {
                                    "type": {
                                      "type": "string",
                                      "enum": [
                                        "WALLET"
                                      ]
                                    },
                                    "id": {
                                      "type": "string",
                                      "description": "The id of the wallet."
                                    }
                                  },
                                  "description": "CryptoConnect wallet",
                                  "title": "CryptoConnect wallet",
                                  "x-readme-ref-name": "WalletSourceLocation"
                                },
                                {
                                  "type": "object",
                                  "required": [
                                    "type",
                                    "chain",
                                    "address"
                                  ],
                                  "properties": {
                                    "type": {
                                      "type": "string",
                                      "enum": [
                                        "BLOCKCHAIN"
                                      ]
                                    },
                                    "chain": {
                                      "allOf": [
                                        {
                                          "type": "string",
                                          "enum": [
                                            "ARB",
                                            "AVAX",
                                            "BASE",
                                            "BNB",
                                            "BTC",
                                            "ETH",
                                            "MATIC",
                                            "OP",
                                            "SOL",
                                            "TON",
                                            "TRX"
                                          ],
                                          "x-readme-ref-name": "Chain"
                                        }
                                      ],
                                      "description": "Blockchains on which the selected currency is supported.For more info, https://developer.interlace.money/v1.0/docs/supported-chains-and-currencies"
                                    },
                                    "address": {
                                      "type": "string",
                                      "description": "An alphanumeric string which indicates the wallet address used to receive the transfer. Will only be set when the transfer source is a blockchain address."
                                    }
                                  },
                                  "description": "Blockchain wallet address",
                                  "title": "Blockchain wallet address",
                                  "x-readme-ref-name": "BlockchainLocation"
                                }
                              ],
                              "description": "A source of funds."
                            },
                            "destination": {
                              "anyOf": [
                                {
                                  "type": "object",
                                  "required": [
                                    "type",
                                    "chain",
                                    "address"
                                  ],
                                  "properties": {
                                    "type": {
                                      "type": "string",
                                      "enum": [
                                        "BLOCKCHAIN"
                                      ]
                                    },
                                    "chain": {
                                      "allOf": [
                                        {
                                          "type": "string",
                                          "enum": [
                                            "ARB",
                                            "AVAX",
                                            "BASE",
                                            "BNB",
                                            "BTC",
                                            "ETH",
                                            "MATIC",
                                            "OP",
                                            "SOL",
                                            "TON",
                                            "TRX"
                                          ],
                                          "x-readme-ref-name": "Chain"
                                        }
                                      ],
                                      "description": "Blockchains on which the selected currency is supported.For more info, https://developer.interlace.money/v1.0/docs/supported-chains-and-currencies"
                                    },
                                    "address": {
                                      "type": "string",
                                      "description": "An alphanumeric string which indicates the wallet address used to receive the transfer. Will only be set when the transfer source is a blockchain address."
                                    }
                                  },
                                  "description": "Blockchain wallet address",
                                  "title": "Blockchain wallet address",
                                  "x-readme-ref-name": "BlockchainLocation"
                                },
                                {
                                  "type": "object",
                                  "required": [
                                    "type",
                                    "id",
                                    "address"
                                  ],
                                  "properties": {
                                    "type": {
                                      "type": "string",
                                      "enum": [
                                        "WALLET"
                                      ]
                                    },
                                    "id": {
                                      "type": "string",
                                      "description": "The id of the wallet."
                                    },
                                    "address": {
                                      "type": "string",
                                      "description": "An alphanumeric string which indicates the wallet address used to receive the transfer. Will only be set when the transfer source is a blockchain address."
                                    }
                                  },
                                  "description": "CryptoConnect wallet",
                                  "title": "CryptoConnect wallet",
                                  "x-readme-ref-name": "WalletDestinationLocation"
                                }
                              ],
                              "description": "A blockchain address."
                            },
                            "amount": {
                              "type": "object",
                              "required": [
                                "currency",
                                "amount"
                              ],
                              "properties": {
                                "currency": {
                                  "allOf": [
                                    {
                                      "type": "string",
                                      "enum": [
                                        "BTC",
                                        "ETH",
                                        "USDC",
                                        "USDT",
                                        "WUSD"
                                      ],
                                      "x-readme-ref-name": "Coin"
                                    }
                                  ],
                                  "description": "Currency code for the amount."
                                },
                                "amount": {
                                  "type": "string",
                                  "format": "number",
                                  "description": "The transaction amount."
                                }
                              },
                              "x-readme-ref-name": "Money"
                            },
                            "fees": {
                              "type": "array",
                              "items": {
                                "type": "object",
                                "required": [
                                  "currency",
                                  "amount",
                                  "type"
                                ],
                                "properties": {
                                  "currency": {
                                    "allOf": [
                                      {
                                        "type": "string",
                                        "enum": [
                                          "BTC",
                                          "ETH",
                                          "USDC",
                                          "USDT",
                                          "WUSD"
                                        ],
                                        "x-readme-ref-name": "Coin"
                                      }
                                    ],
                                    "description": "Currency code for the amount."
                                  },
                                  "amount": {
                                    "type": "string",
                                    "format": "number",
                                    "description": "The transaction amount."
                                  },
                                  "type": {
                                    "allOf": [
                                      {
                                        "type": "string",
                                        "enum": [
                                          "GAS",
                                          "CROSS_CHAIN",
                                          "SERVICE"
                                        ],
                                        "x-readme-ref-name": "BlockchainTransferFeeType"
                                      }
                                    ],
                                    "description": "An array of fees applied to a transaction."
                                  }
                                },
                                "x-readme-ref-name": "BlockchainTransferFee"
                              },
                              "description": "An array of fees applied to a transaction."
                            },
                            "status": {
                              "allOf": [
                                {
                                  "type": "string",
                                  "enum": [
                                    "PENDING",
                                    "COMPLETE",
                                    "FAILED",
                                    "ONHOLD",
                                    "IN_PROGRESS",
                                    "REFUNDED"
                                  ],
                                  "x-readme-ref-name": "BlockchainTransferStatus"
                                }
                              ],
                              "description": "Status of the transfer.\n<br /><br />\n`PENDING`: The transaction is under internal review or awaiting on-chain confirmation.\n<br /><br />\n`COMPLETE`: The transaction has been successfully processed and confirmed on the blockchain. The funds have been credited to the destination address.\n<br /><br />\n`FAILED`: The transaction has failed. This can occur due to network congestion, insufficient gas fees, an invalid address, or other blockchain errors.\n<br /><br />\n`ONHOLD`: Deposits Only: The deposit has been paused. This occurs when our risk monitoring system (KYT) flags the originating address as High Risk or Extreme Risk. The funds will be temporarily held pending further review.\n<br /><br />\n`IN_PROGRESS`: A blockchain refund has been submitted and is currently being processed. This status applies to orders that are being refunded.\n<br /><br />\n`REFUNDED`: The blockchain refund process is complete. The funds have been successfully sent to the designated refund address provided by the client. This address may differ from the original source address."
                            },
                            "transactionHash": {
                              "type": "string",
                              "description": "A hash that uniquely identifies an on-chain transaction."
                            },
                            "riskLevel": {
                              "type": "string",
                              "enum": [
                                "LOW",
                                "MIDDLE",
                                "HIGH",
                                "SEVERE"
                              ],
                              "description": "KYT risk level."
                            },
                            "createTime": {
                              "type": "string",
                              "format": "timestamp",
                              "description": "Timestamp."
                            },
                            "completeTime": {
                              "type": "string",
                              "format": "timestamp",
                              "description": "Timestamp."
                            }
                          },
                          "x-readme-ref-name": "BlockchainTransfer"
                        }
                      ],
                      "description": "Data"
                    }
                  }
                },
                "example": {
                  "code": "000000",
                  "message": "success",
                  "data": {
                    "id": "710867f2-9f76-4eb3-8e3f-5e8e87916613",
                    "accountId": "b27c8873-e400-47cd-adc1-035cfa0d5347",
                    "referenceId": "863813a0-635c-41b6-a5e0-2ae7ce73eac2",
                    "source": {
                      "type": "WALLET",
                      "id": "52539595-ca29-4847-b0d1-a443fb0cb36c"
                    },
                    "destination": {
                      "type": "BLOCKCHAIN",
                      "chain": "ETH",
                      "address": "0x89F9Cfaa0dA076351DdfC6E320bD8df8b538dB17"
                    },
                    "amount": {
                      "amount": "1.2",
                      "currency": "USDC"
                    },
                    "fees": [
                      {
                        "amount": "0.2",
                        "currency": "USDC",
                        "type": "GAS"
                      }
                    ],
                    "status": "PENDING",
                    "createTime": "1733963498149",
                    "completeTime": "1733963498842"
                  }
                }
              }
            }
          },
          "400": {
            "description": "The server could not understand the request due to invalid syntax.",
            "content": {
              "application/json": {
                "schema": {
                  "anyOf": [
                    {
                      "type": "object",
                      "allOf": [
                        {
                          "type": "object",
                          "required": [
                            "code",
                            "message"
                          ],
                          "properties": {
                            "code": {
                              "type": "string",
                              "description": "Code"
                            },
                            "message": {
                              "type": "string",
                              "description": "Message"
                            }
                          },
                          "x-readme-ref-name": "Reference.Common.ErrorResult"
                        }
                      ],
                      "example": {
                        "code": "400001",
                        "message": "Invalid parameter"
                      },
                      "x-readme-ref-name": "Reference.Common.InvalidParameterErrorResult"
                    },
                    {
                      "type": "object",
                      "allOf": [
                        {
                          "type": "object",
                          "required": [
                            "code",
                            "message"
                          ],
                          "properties": {
                            "code": {
                              "type": "string",
                              "description": "Code"
                            },
                            "message": {
                              "type": "string",
                              "description": "Message"
                            }
                          },
                          "x-readme-ref-name": "Reference.Common.ErrorResult"
                        }
                      ],
                      "example": {
                        "code": "010011",
                        "message": "Insufficient balance"
                      },
                      "x-readme-ref-name": "Reference.Common.InsufficientBalanceErrorResult"
                    }
                  ]
                }
              }
            }
          },
          "403": {
            "description": "Access is forbidden.",
            "content": {
              "application/json": {
                "schema": {
                  "type": "object",
                  "allOf": [
                    {
                      "type": "object",
                      "required": [
                        "code",
                        "message"
                      ],
                      "properties": {
                        "code": {
                          "type": "string",
                          "description": "Code"
                        },
                        "message": {
                          "type": "string",
                          "description": "Message"
                        }
                      },
                      "x-readme-ref-name": "Reference.Common.ErrorResult"
                    }
                  ],
                  "example": {
                    "code": "403000",
                    "message": "Permission denied"
                  },
                  "x-readme-ref-name": "Reference.Common.ForbiddenErrorResult"
                }
              }
            }
          },
          "409": {
            "description": "The request conflicts with the current state of the server.",
            "content": {
              "application/json": {
                "schema": {
                  "type": "object",
                  "allOf": [
                    {
                      "type": "object",
                      "required": [
                        "code",
                        "message"
                      ],
                      "properties": {
                        "code": {
                          "type": "string",
                          "description": "Code"
                        },
                        "message": {
                          "type": "string",
                          "description": "Message"
                        }
                      },
                      "x-readme-ref-name": "Reference.Common.ErrorResult"
                    }
                  ],
                  "example": {
                    "code": "409000",
                    "message": "{0} conflict"
                  },
                  "x-readme-ref-name": "Reference.Common.ConflictErrorResult"
                }
              }
            }
          }
        },
        "tags": [
          "Blockchain Transfer"
        ],
        "requestBody": {
          "required": true,
          "content": {
            "application/json": {
              "schema": {
                "type": "object",
                "required": [
                  "referenceId",
                  "accountId",
                  "source",
                  "destination",
                  "amount"
                ],
                "properties": {
                  "referenceId": {
                    "allOf": [
                      {
                        "type": "string",
                        "format": "uuid",
                        "x-readme-ref-name": "Reference.Common.Types.UUID"
                      }
                    ],
                    "description": "Merchant unique business identifier (UUID v4)."
                  },
                  "accountId": {
                    "allOf": [
                      {
                        "type": "string",
                        "format": "uuid",
                        "x-readme-ref-name": "Reference.Common.Types.UUID"
                      }
                    ],
                    "description": "The UUID of the Account."
                  },
                  "source": {
                    "allOf": [
                      {
                        "type": "object",
                        "required": [
                          "type",
                          "id"
                        ],
                        "properties": {
                          "type": {
                            "type": "string",
                            "enum": [
                              "WALLET"
                            ]
                          },
                          "id": {
                            "type": "string",
                            "description": "The id of the wallet."
                          }
                        },
                        "description": "CryptoConnect wallet",
                        "title": "CryptoConnect wallet",
                        "x-readme-ref-name": "WalletSourceLocation"
                      }
                    ],
                    "description": "A source of funds.",
                    "title": "Source of transfer - CryptoConnect wallet"
                  },
                  "destination": {
                    "allOf": [
                      {
                        "type": "object",
                        "required": [
                          "type",
                          "chain",
                          "address"
                        ],
                        "properties": {
                          "type": {
                            "type": "string",
                            "enum": [
                              "BLOCKCHAIN"
                            ]
                          },
                          "chain": {
                            "allOf": [
                              {
                                "type": "string",
                                "enum": [
                                  "ARB",
                                  "AVAX",
                                  "BASE",
                                  "BNB",
                                  "BTC",
                                  "ETH",
                                  "MATIC",
                                  "OP",
                                  "SOL",
                                  "TON",
                                  "TRX"
                                ],
                                "x-readme-ref-name": "Chain"
                              }
                            ],
                            "description": "Blockchains on which the selected currency is supported.For more info, https://developer.interlace.money/v1.0/docs/supported-chains-and-currencies"
                          },
                          "address": {
                            "type": "string",
                            "description": "An alphanumeric string which indicates the wallet address used to receive the transfer. Will only be set when the transfer source is a blockchain address."
                          }
                        },
                        "description": "Blockchain wallet address",
                        "title": "Blockchain wallet address",
                        "x-readme-ref-name": "BlockchainLocation"
                      }
                    ],
                    "description": "A blockchain address.",
                    "title": "Destination of transfer - Blockchain wallet address"
                  },
                  "amount": {
                    "type": "object",
                    "required": [
                      "currency",
                      "amount"
                    ],
                    "properties": {
                      "currency": {
                        "allOf": [
                          {
                            "type": "string",
                            "enum": [
                              "BTC",
                              "ETH",
                              "USDC",
                              "USDT",
                              "WUSD"
                            ],
                            "x-readme-ref-name": "Coin"
                          }
                        ],
                        "description": "Currency code for the amount."
                      },
                      "amount": {
                        "type": "string",
                        "format": "number",
                        "description": "The transaction amount."
                      }
                    },
                    "x-readme-ref-name": "Money"
                  }
                },
                "x-readme-ref-name": "CreationBlockchainTransferRequest"
              },
              "example": {
                "accountId": "b27c8873-e400-47cd-adc1-035cfa0d5347",
                "referenceId": "863813a0-635c-41b6-a5e0-2ae7ce73eac2",
                "source": {
                  "type": "WALLET",
                  "id": "d75e6335-a0c8-4be8-bbfe-915931f9344f"
                },
                "destination": {
                  "type": "BLOCKCHAIN",
                  "chain": "ETH",
                  "address": "0x8dc1ff3741037adcaa26c5d648e1afcad325625f"
                },
                "amount": {
                  "currency": "USDC",
                  "amount": "1.2"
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
        "in": "header",
        "name": "x-access-token"
      }
    }
  },
  "servers": [
    {
      "url": "https://api-sandbox.interlace.money",
      "description": "Sandbox",
      "variables": {}
    }
  ]
}
```