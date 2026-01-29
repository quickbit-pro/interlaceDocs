# Get KYC and KYB verification result

Retrieve KYC and KYB verification details for a given account.
This endpoint returns both individual KYC verification results and
business KYB verification results associated with the specified account.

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
    "/open-api/v3/accounts/cdd/detail/{accountId}": {
      "get": {
        "tags": [
          "CDD"
        ],
        "summary": "Get KYC and KYB verification result",
        "description": "Retrieve KYC and KYB verification details for a given account.\nThis endpoint returns both individual KYC verification results and\nbusiness KYB verification results associated with the specified account.",
        "operationId": "get-cdd-detail",
        "parameters": [
          {
            "name": "accountId",
            "in": "path",
            "description": "Unique Account Id generated for the entity.",
            "required": true,
            "schema": {
              "type": "string"
            }
          }
        ],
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
                        "kyb",
                        "kyc"
                      ],
                      "type": "object",
                      "properties": {
                        "kyc": {
                          "required": [
                            "accountId",
                            "caseId",
                            "createTime",
                            "status"
                          ],
                          "type": "object",
                          "properties": {
                            "caseId": {
                              "type": "string",
                              "description": "Unique case identifier for KYC."
                            },
                            "accountId": {
                              "type": "string",
                              "description": "Associated account identifier."
                            },
                            "createTime": {
                              "type": "string",
                              "description": "Creation timestamp in milliseconds."
                            },
                            "status": {
                              "type": "string",
                              "description": "status result.\nPASSED verification passed.\nBLACKLISTED blacklisted. Account cannot be submitted under any circumstances.\nCANCELED All information must be resubmitted.\nREQUEST Partial information must be resubmitted.\nAWAIT_ADDITIONAL pending additional information from user.\nCHECK_ADDITIONAL additional information submitted, waiting for review.\nPENDING\tcurrently under review.\n"
                            },
                            "reason": {
                              "type": "string",
                              "description": "Reason or message for the status."
                            }
                          },
                          "description": "KYC case details.",
                          "x-readme-ref-name": "Kyc"
                        },
                        "kyb": {
                          "type": "array",
                          "description": "List of KYB case details.",
                          "items": {
                            "required": [
                              "accountId",
                              "businessType",
                              "caseId",
                              "createTime",
                              "status"
                            ],
                            "type": "object",
                            "properties": {
                              "caseId": {
                                "type": "string",
                                "description": "Unique case identifier for KYB."
                              },
                              "accountId": {
                                "type": "string",
                                "description": "Associated account identifier."
                              },
                              "createTime": {
                                "type": "string",
                                "description": "Creation timestamp in milliseconds."
                              },
                              "businessType": {
                                "type": "integer",
                                "description": "        The status values:\n        0: (VirtualCard): Virtual payment card services (issuance/management).\n        1: (ParticleFinance): Microfinance or small-scale financial services.\n        2: (Acquiring): Payment processing and merchant settlement services.\n        3: (DigitalCurrencies): Cryptocurrency or digital asset-related services.\n        4: (BusinessAccount): Automate opening and managing FDIC-insured US and European bank accounts for your customers via our API.\n",
                                "format": "int32"
                              },
                              "status": {
                                "type": "string",
                                "description": "status result.\n- NA: Not Available. process has not been initiated or no information is present.\n- PENDING: application has been submitted and is under review.\n- PASSED: verification has been successfully approved.\n- REQUEST: Additional information or documents are required to proceed."
                              },
                              "reason": {
                                "type": "string",
                                "description": "Reason or message for the status."
                              }
                            },
                            "description": "List of KYB case details.",
                            "x-readme-ref-name": "Kyb"
                          }
                        }
                      },
                      "x-readme-ref-name": "CddData"
                    }
                  },
                  "x-readme-ref-name": "CddDetailsRespDTO"
                },
                "example": {
                  "code": "000000",
                  "message": "success",
                  "data": {
                    "kyc": {
                      "caseId": "cae9efe2-b577-4632-8c57-8822ddb8542a",
                      "accountId": "053b4288-7f47-4dc5-bf59-402a5bebf44c",
                      "createTime": "1755498145103",
                      "status": "PASSED",
                      "reason": "ok"
                    },
                    "kyb": [
                      {
                        "caseId": "cae9efe2-b577-4632-8c57-8822ddb8542a",
                        "accountId": "053b4288-7f47-4dc5-bf59-402a5bebf44c",
                        "createTime": "1755498145103",
                        "businessType": 0,
                        "status": "PASSED",
                        "reason": "error"
                      },
                      {
                        "caseId": "cae9efe2-b577-4632-8c57-8822ddb8542a",
                        "accountId": "053b4288-7f47-4dc5-bf59-402a5bebf44c",
                        "createTime": "1755498145103",
                        "businessType": 1,
                        "status": "PASSED",
                        "reason": "ok"
                      }
                    ]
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