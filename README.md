openai-api-curl-snippets
========================
From [LM Studio - Local AI on your computer](https://lmstudio.ai/)
```bash
curl http://0.0.0.0:1234/v1/models/
```
```bash
curl http://0.0.0.0:1234/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "<your-model-here>",
    "messages": [ 
      { "role": "system", "content": "Always answer in rhymes." },
      { "role": "user", "content": "Introduce yourself." }
    ], 
    "temperature": 0.7, 
    "max_tokens": -1,
    "stream": true
  }'
```
```bash
curl http://0.0.0.0:1234/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "<your-model-here>",
    "messages": [
      {
        "role": "system",
        "content": "You are a helpful jokester."
      },
      {
        "role": "user",
        "content": "Tell me a joke."
      }
    ],
    "response_format": {
      "type": "json_schema",
      "json_schema": {
        "name": "joke_response",
        "strict": "true",
        "schema": {
          "type": "object",
          "properties": {
            "joke": {
              "type": "string"
            }
          },
        "required": ["joke"]
        }
      }
    },
    "temperature": 0.7,
    "max_tokens": 50,
    "stream": false
  }'

```
```bash
curl http://0.0.0.0:1234/v1/embeddings \
  -H  "Content-Type: application/json" \
  -d '{
    "model": "<your-model-here>",
    "input": "Embed this string for me!"
  }'
```
```bash
curl http://0.0.0.0:1234/v1/embeddings \
  -H  "Content-Type: application/json" \
  -d '{
    "model": "<your-model-here>",
    "input": [
      "Embed this string for me!",
      "Also embed this one!"
    ]
  }'
```
