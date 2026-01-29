# Get Card details

Obtain secure card details, including sensitive information such as card number and secure tokens, for specific use cases. Sensitive card information (e.g., full card number, CVV) in the API response is encrypted using the Advanced Encryption Standard (AES) algorithm. The encryption key for AES is derived from the clientSecret. Non-sensitive fields (e.g., card BIN, last 4 digits of the card number) remain in plaintext to ensure business usability, as they do not involve core sensitive data.

<br />

## 💡Important Notice:

<div
  style={{
  border: '2px solid #d32f2f',
  backgroundColor: '#fff5f5',
  padding: '16px',
  borderRadius: '8px',
  marginBottom: '24px'
}}
>
  ### 🚨 PCI DSS Level 1 Certification Required

  **This endpoint exposes sensitive card data and is strictly restricted.**

  * ✅ Only clients with **PCI DSS Level 1 Certification** may access this API
  * ❌ If you are **NOT PCI DSS Level 1 certified**, **DO NOT** call this endpoint

  Instead, please integrate via **Widget.js iframe**:

  👉 <a href="https://developer.interlace.money/docs/pci-compliance#/" target="_blank">PCI compliance & Widget.js integration guide</a>
</div>

<div
  style={{
  backgroundColor: "var(--rm-dark-card, #f8f9fa)",
  borderRadius: "8px",
  padding: "18px 20px",
  border: "1px solid var(--rm-dark-border, #eee)",
  marginBottom: "20px",
  fontSize: "15px",
  lineHeight: "1.6"
}}
>
  <strong>Encryption Specification</strong>

  <ul style={{ margin: "8px 0 0 18px" }}>
    <li>Algorithm: AES</li>
    <li>Mode: ECB</li>
    <li>Padding: PKCS7</li>
    <li>Key: <code>clientSecret</code> (UTF-8 bytes)</li>
    <li>Output Format: Hex string</li>
  </ul>
</div>

<div
  style={{
  backgroundColor: "var(--rm-dark-warning-bg, #fff7e6)",
  borderLeft: "4px solid #faad14",
  padding: "14px 18px",
  borderRadius: "6px",
  marginBottom: "24px",
  fontSize: "14px"
}}
>
  <strong>⚠️ Security Notes</strong>

  <ul style={{ margin: "8px 0 0 18px" }}>
    <li>ECB mode does not use an IV.</li>
    <li>Never expose your <code>clientSecret</code>.</li>
  </ul>
</div>

***

### Decryption Examples

<Tabs>
  <Tab title="Java">
    ```java
    public String decrypt(String secretContent) {
        String clientSecret = "your client secret";
        byte[] key = clientSecret.getBytes(StandardCharsets.UTF_8);

        SymmetricCrypto aes = new SymmetricCrypto(SymmetricAlgorithm.AES, key);
        byte[] cipherBytes = HexUtil.decodeHex(secretContent);
        return aes.decryptStr(cipherBytes, StandardCharsets.UTF_8);
    }
    ```
  </Tab>

  <Tab title="Node.js">
    ```ts
    import * as crypto from "crypto";

    const key = Buffer.from("your client secret");

    export function decryptECB(cipherHex: string): string {
      const decipher = crypto.createDecipheriv("aes-256-ecb", key, null);
      let decrypted = decipher.update(cipherHex, "hex", "utf8");
      decrypted += decipher.final("utf8");
      return decrypted;
    }
    ```
  </Tab>

  <Tab title="Python">
    ```python
    from Crypto.Cipher import AES
    from Crypto.Util.Padding import unpad
    import binascii

    def decrypt(secret_content: str) -> str:
        key = "your client secret".encode("utf-8")
        cipher_bytes = binascii.unhexlify(secret_content)
        cipher = AES.new(key, AES.MODE_ECB)
        return unpad(cipher.decrypt(cipher_bytes), AES.block_size).decode("utf-8")
    ```
  </Tab>

  <Tab title="Go">
    ```go
    func Decrypt(secretContent string) (string, error) {
        key := []byte("your client secret")
        cipherBytes, _ := hex.DecodeString(secretContent)

        block, err := aes.NewCipher(key)
        if err != nil {
            return "", err
        }

        decrypted := make([]byte, len(cipherBytes))
        for i := 0; i < len(cipherBytes); i += block.BlockSize() {
            block.Decrypt(decrypted[i:], cipherBytes[i:])
        }

        decrypted, err = pkcs7Unpad(decrypted, block.BlockSize())
        if err != nil {
            return "", err
        }
        return string(decrypted), nil
    }
    ```
  </Tab>
</Tabs>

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
    "/open-api/v3/cards/{id}": {
      "get": {
        "tags": [
          "Card"
        ],
        "summary": "Get Card details",
        "description": "Obtain secure card details, including sensitive information such as card number and secure tokens, for specific use cases. Sensitive card information (e.g., full card number, CVV) in the API response is encrypted using the Advanced Encryption Standard (AES) algorithm. The encryption key for AES is derived from the clientSecret. Non-sensitive fields (e.g., card BIN, last 4 digits of the card number) remain in plaintext to ensure business usability, as they do not involve core sensitive data.",
        "operationId": "getPrivateInfo",
        "parameters": [
          {
            "name": "accountId",
            "in": "query",
            "description": "accountId",
            "required": true,
            "schema": {
              "type": "string"
            }
          },
          {
            "name": "id",
            "in": "path",
            "description": "card id",
            "required": true,
            "schema": {
              "type": "string",
              "description": "card id"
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
                      "description": "Return code"
                    },
                    "message": {
                      "type": "string",
                      "description": "Error message"
                    },
                    "data": {
                      "type": "object",
                      "properties": {
                        "pan": {
                          "type": "string",
                          "description": "Primary Account Number, Returned as an AES-encrypted hex string."
                        },
                        "cvv": {
                          "type": "string",
                          "description": "Card Verification Value, Returned as an AES-encrypted hex string."
                        },
                        "expYear": {
                          "type": "string",
                          "description": "Expiration year, Returned as an AES-encrypted hex string."
                        },
                        "expMonth": {
                          "type": "string",
                          "description": "Expiration month, Returned as an AES-encrypted hex string."
                        },
                        "bin": {
                          "type": "string",
                          "description": "Card BIN"
                        },
                        "cardLastFour": {
                          "type": "string",
                          "description": "Last four digits of the card number"
                        }
                      },
                      "description": "Returned data",
                      "x-readme-ref-name": "CardPanResource"
                    }
                  },
                  "description": "card pan resources",
                  "x-readme-ref-name": "CardPanResponse"
                },
                "example": {
                  "code": "000000",
                  "message": "success",
                  "data": {
                    "pan": "3d91e3efd3bb64d8a5ba465470f4dc1973c5e951bea20b01ff7d1c1f90f4e32b",
                    "cvv": "1f58406cc7d858578fedf4a9a9ae18a9",
                    "expYear": "19980571355d04c6aef36001c878f994",
                    "expMonth": "18fe21de46aea89042fdf7b311ced454",
                    "bin": "49387519",
                    "cardLastFour": "4425"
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