# AI-Content-Creation
{
  "name": "AI Content Creator Agent",
  "nodes": [
    {
      "parameters": {
        "pollTimes": {
          "item": [
            {
              "mode": "everyMinute"
            }
          ]
        },
        "documentId": {
          "__rl": true,
          "value": "17GgNI2SjPokJerpf8oTEQ7ZmUgQzfgSlgJk-xOc4eDA",
          "mode": "list",
          "cachedResultName": "Untitled spreadsheet",
          "cachedResultUrl": "https://docs.google.com/spreadsheets/d/17GgNI2SjPokJerpf8oTEQ7ZmUgQzfgSlgJk-xOc4eDA/edit?usp=drivesdk"
        },
        "sheetName": {
          "__rl": true,
          "value": "gid=0",
          "mode": "list",
          "cachedResultName": "Sheet1",
          "cachedResultUrl": "https://docs.google.com/spreadsheets/d/17GgNI2SjPokJerpf8oTEQ7ZmUgQzfgSlgJk-xOc4eDA/edit#gid=0"
        },
        "event": "rowAdded",
        "options": {}
      },
      "type": "n8n-nodes-base.googleSheetsTrigger",
      "typeVersion": 1,
      "position": [
        160,
        -144
      ],
      "id": "07210979-0ee1-4085-ac9a-a76cf4d6af71",
      "name": "Google Sheets Trigger",
      "credentials": {
        "googleSheetsTriggerOAuth2Api": {
          "id": "EUSC4UUQ1IXdWJtP",
          "name": "Google Sheets Trigger account"
        }
      }
    },
    {
      "parameters": {
        "fieldToSplitOut": "results",
        "options": {}
      },
      "type": "n8n-nodes-base.splitOut",
      "typeVersion": 1,
      "position": [
        160,
        80
      ],
      "id": "91bb8793-1229-49d4-98d5-40bb65e3c461",
      "name": "Split Out"
    },
    {
      "parameters": {
        "fieldsToAggregate": {
          "fieldToAggregate": [
            {
              "fieldToAggregate": "Aggregate Items"
            },
            {
              "fieldToAggregate": "content"
            }
          ]
        },
        "options": {}
      },
      "type": "n8n-nodes-base.aggregate",
      "typeVersion": 1,
      "position": [
        160,
        288
      ],
      "id": "d3e1a2fa-ec43-4e51-9c81-325861a6dbf4",
      "name": "Aggregate"
    },
    {
      "parameters": {
        "promptType": "define",
        "text": "=You are a professional LinkedIn content strategist.\n\nWrite an engaging LinkedIn post using the research provided.\n\nGuidelines:\n- Professional and insightful tone\n- 120–180 words\n- Start with a strong hook\n- Summarize key insights clearly\n- End with a thought-provoking question\n- Add 3–5 relevant hashtags\n\n\nResearch Data:\n{{ $json.content }}\n\nWrite a LinkedIn post about this topic using the research above.",
        "hasOutputParser": true,
        "options": {}
      },
      "type": "@n8n/n8n-nodes-langchain.agent",
      "typeVersion": 3.1,
      "position": [
        480,
        -256
      ],
      "id": "640a86d3-d31f-42c2-bd71-e607610694a7",
      "name": "LinkedIn Post Generator"
    },
    {
      "parameters": {
        "promptType": "define",
        "text": "=\nResearch Data:{{ $('Aggregate').item.json.content }}\n\nGenerate a tweet about this topic.",
        "options": {}
      },
      "type": "@n8n/n8n-nodes-langchain.agent",
      "typeVersion": 3.1,
      "position": [
        880,
        -256
      ],
      "id": "ec83a3f1-5425-4f86-ad5e-ecb622060c35",
      "name": "X Post Generator"
    },
    {
      "parameters": {
        "promptType": "define",
        "text": "=You are a professional technology blogger.\n\nWrite a short blog summary based on the provided research.\n\nGuidelines:\n- 150–200 words\n- Informative and structured\n- Explain the topic clearly\n- Highlight key insights from the research\n- Use a professional tone suitable for a blog article\n\nResearch Data:\n{{ $('Aggregate').item.json.content }}\n\nWrite a 150–200 word blog summary about this topic using the research above.",
        "hasOutputParser": true,
        "options": {}
      },
      "type": "@n8n/n8n-nodes-langchain.agent",
      "typeVersion": 3.1,
      "position": [
        1312,
        -256
      ],
      "id": "06d8e54f-59da-4a1c-ac7f-121276076a9e",
      "name": "Blog Summary Generator"
    },
    {
      "parameters": {
        "model": "llama-3.3-70b-versatile",
        "options": {}
      },
      "type": "@n8n/n8n-nodes-langchain.lmChatGroq",
      "typeVersion": 1,
      "position": [
        480,
        -96
      ],
      "id": "34733847-6508-404c-b657-8fd009d525f8",
      "name": "Groq Chat Model",
      "credentials": {
        "groqApi": {
          "id": "Rxxdb1uyqIrFLJxP",
          "name": "Groq account 2"
        }
      }
    },
    {
      "parameters": {
        "model": "llama-3.3-70b-versatile",
        "options": {}
      },
      "type": "@n8n/n8n-nodes-langchain.lmChatGroq",
      "typeVersion": 1,
      "position": [
        880,
        -80
      ],
      "id": "ba30e57a-0bc6-4244-8109-345c4995b8cd",
      "name": "Groq Chat Model1",
      "credentials": {
        "groqApi": {
          "id": "Rxxdb1uyqIrFLJxP",
          "name": "Groq account 2"
        }
      }
    },
    {
      "parameters": {
        "model": "llama-3.3-70b-versatile",
        "options": {}
      },
      "type": "@n8n/n8n-nodes-langchain.lmChatGroq",
      "typeVersion": 1,
      "position": [
        1312,
        -96
      ],
      "id": "73c0a78f-4536-4f73-b752-6640d957c503",
      "name": "Groq Chat Model2",
      "credentials": {
        "groqApi": {
          "id": "nFYXIFJLwNrJV7Yv",
          "name": "Groq account"
        }
      }
    },
    {
      "parameters": {},
      "type": "n8n-nodes-base.wait",
      "typeVersion": 1.1,
      "position": [
        1168,
        -128
      ],
      "id": "80455216-44bc-4f8f-bdf7-9d786191b45e",
      "name": "Wait",
      "webhookId": "094b27db-169a-4598-9883-e25be8c04bd8"
    },
    {
      "parameters": {
        "amount": 15
      },
      "type": "n8n-nodes-base.wait",
      "typeVersion": 1.1,
      "position": [
        736,
        -128
      ],
      "id": "60480845-2a69-4e10-81e1-d74f376d829e",
      "name": "Wait1",
      "webhookId": "2a25675f-670a-4a5f-a1cd-4fc16c74f68e"
    },
    {
      "parameters": {
        "operation": "appendOrUpdate",
        "documentId": {
          "__rl": true,
          "mode": "url",
          "value": "https://docs.google.com/spreadsheets/d/17GgNI2SjPokJerpf8oTEQ7ZmUgQzfgSlgJk-xOc4eDA/edit?usp=drivesdk",
          "__regex": "https:\\/\\/(?:drive|docs)\\.google\\.com(?:\\/.*|)\\/d\\/([0-9a-zA-Z\\-_]+)(?:\\/.*|)"
        },
        "sheetName": {
          "__rl": true,
          "value": "gid=0",
          "mode": "list",
          "cachedResultName": "Sheet1",
          "cachedResultUrl": "https://docs.google.com/spreadsheets/d/17GgNI2SjPokJerpf8oTEQ7ZmUgQzfgSlgJk-xOc4eDA/edit#gid=0"
        },
        "columns": {
          "mappingMode": "defineBelow",
          "value": {
            "LinkedPost": "={{ $('LinkedIn Post Generator').item.json.output }}",
            "X_Post": "={{ $('X Post Generator').item.json.output }}",
            "Blog_Summary": "={{ $json.output }}"
          },
          "matchingColumns": [
            "LinkedPost"
          ],
          "schema": [
            {
              "id": "Topic",
              "displayName": "Topic",
              "required": false,
              "defaultMatch": false,
              "display": true,
              "type": "string",
              "canBeUsedToMatch": true,
              "removed": true
            },
            {
              "id": "Status",
              "displayName": "Status",
              "required": false,
              "defaultMatch": false,
              "display": true,
              "type": "string",
              "canBeUsedToMatch": true,
              "removed": true
            },
            {
              "id": "LinkedPost",
              "displayName": "LinkedPost",
              "required": false,
              "defaultMatch": false,
              "display": true,
              "type": "string",
              "canBeUsedToMatch": true,
              "removed": false
            },
            {
              "id": "X_Post",
              "displayName": "X_Post",
              "required": false,
              "defaultMatch": false,
              "display": true,
              "type": "string",
              "canBeUsedToMatch": true
            },
            {
              "id": "Blog_Summary",
              "displayName": "Blog_Summary",
              "required": false,
              "defaultMatch": false,
              "display": true,
              "type": "string",
              "canBeUsedToMatch": true
            },
            {
              "id": "Published_Date",
              "displayName": "Published_Date",
              "required": false,
              "defaultMatch": false,
              "display": true,
              "type": "string",
              "canBeUsedToMatch": true,
              "removed": true
            }
          ],
          "attemptToConvertTypes": false,
          "convertFieldsToString": false
        },
        "options": {}
      },
      "type": "n8n-nodes-base.googleSheets",
      "typeVersion": 4.7,
      "position": [
        1744,
        -240
      ],
      "id": "dfe07a04-e975-41e4-bfc3-fb7a19247b10",
      "name": "Append or update row in sheet",
      "credentials": {
        "googleSheetsOAuth2Api": {
          "id": "4RcVZgFwBZPdYQDP",
          "name": "Google Sheets account 3"
        }
      }
    },
    {
      "parameters": {
        "query": "={{ $json.Topic }}",
        "options": {}
      },
      "type": "@tavily/n8n-nodes-tavily.tavily",
      "typeVersion": 1,
      "position": [
        176,
        -352
      ],
      "id": "fcf3d68c-d4d2-4e7a-a807-3b745b86a6b2",
      "name": "Search",
      "credentials": {
        "tavilyApi": {
          "id": "7daUu1FWqbxgkhxB",
          "name": "Tavily account 2"
        }
      }
    }
  ],
  "pinData": {},
  "connections": {
    "Google Sheets Trigger": {
      "main": [
        [
          {
            "node": "Search",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Split Out": {
      "main": [
        [
          {
            "node": "Aggregate",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Aggregate": {
      "main": [
        [
          {
            "node": "LinkedIn Post Generator",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "LinkedIn Post Generator": {
      "main": [
        [
          {
            "node": "Wait1",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "X Post Generator": {
      "main": [
        [
          {
            "node": "Wait",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Blog Summary Generator": {
      "main": [
        [
          {
            "node": "Append or update row in sheet",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Groq Chat Model": {
      "ai_languageModel": [
        [
          {
            "node": "LinkedIn Post Generator",
            "type": "ai_languageModel",
            "index": 0
          }
        ]
      ]
    },
    "Groq Chat Model1": {
      "ai_languageModel": [
        [
          {
            "node": "X Post Generator",
            "type": "ai_languageModel",
            "index": 0
          }
        ]
      ]
    },
    "Groq Chat Model2": {
      "ai_languageModel": [
        [
          {
            "node": "Blog Summary Generator",
            "type": "ai_languageModel",
            "index": 0
          }
        ]
      ]
    },
    "Wait": {
      "main": [
        [
          {
            "node": "Blog Summary Generator",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Wait1": {
      "main": [
        [
          {
            "node": "X Post Generator",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Search": {
      "main": [
        [
          {
            "node": "Split Out",
            "type": "main",
            "index": 0
          }
        ]
      ]
    }
  },
  "active": true,
  "settings": {
    "executionOrder": "v1",
    "binaryMode": "separate",
    "availableInMCP": false
  },
  "versionId": "fe3ebba4-572d-4d9c-be1b-8a726b19252b",
  "meta": {
    "templateCredsSetupCompleted": true,
    "instanceId": "278eda741d0aa0728e885fc8442e23d257bf7b350529832a300342a01e1844a7"
  },
  "id": "XgV4VQgaIQRI85lY",
  "tags": []
}
