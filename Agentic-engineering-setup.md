This guidance is based on our [agentic engineering recommendations](https://wagtail.org/ai/agentic-engineering-recommendations/), for people who want to follow [Wagtail’s AI guiding principles](https://wagtail.org/ai/ai-guiding-principles/). Use that website page for high-level recommendations, and this page for more specific setup instructions.

## Harness configurations

### Pi coding agent

Here is an example with [TensorX models](https://tensorx.ai/models/), which pi doesn’t automatically detect as a provider. Follow the [pi Custom Models](https://pi.dev/docs/latest/models) documentation.

```json
{
  "providers": {
    "TensorX": {
      "baseUrl": "https://api.tensorx.ai/v1",
      "api": "openai-completions",
      "apiKey": "${TENSORX_API_KEY}",
      "models": [
        {
          "id": "deepseek/deepseek-v4-flash-0731",
          "name": "DeepSeek V4 Flash",
          "reasoning": true,
          "input": ["text"],
          "contextWindow": 1048576,
          "maxTokens": 32768,
          "cost": {
            "input": 0.25,
            "output": 0.3,
            "cacheRead": 0.06,
            "cacheWrite": 0
          }
        },
        {
          "id": "z-ai/glm-5.3-flash",
          "name": "GLM 5.3 Flash",
          "input": ["text", "image"],
          "contextWindow": 1048576,
          "maxTokens": 32768,
          "reasoning": true,
          "thinkingLevelMap": {
            "minimal": null,
            "low": "low",
            "medium": null,
            "high": "high",
            "xhigh": null,
            "max": "max"
          },
          "cost": {
            "input": 0.2,
            "output": 0.5,
            "cacheRead": 0.05,
            "cacheWrite": 0
          }
        },
        {
          "id": "z-ai/glm-5.3",
          "name": "GLM 5.3",
          "input": ["text"],
          "contextWindow": 1048576,
          "maxTokens": 32768,
          "reasoning": true,
          "thinkingLevelMap": {
            "minimal": null,
            "low": "low",
            "medium": null,
            "high": "high",
            "xhigh": null,
            "max": "max"
          },
          "cost": {
            "input": 1.75,
            "output": 4.5,
            "cacheRead": 0.44,
            "cacheWrite": 0
          }
        },
        {
          "id": "qwen/qwen3.8-flash-next",
          "name": "Qwen 3.8 Flash Next",
          "input": ["text", "image"],
          "contextWindow": 262144,
          "maxTokens": 32768,
          "reasoning": true,
          "thinkingLevelMap": {
            "minimal": null,
            "low": "low",
            "medium": "medium",
            "high": null,
            "xhigh": "xhigh",
            "max": null
          },
          "cost": {
            "input": 0.2,
            "output": 0.5,
            "cacheRead": 0.05,
            "cacheWrite": 0
          }
        }
      ]
    }
  }
}
```

### OpenCode

OpenCode auto-detects models provided by TensorX. You can spend time to [Configure models](https://opencode.ai/docs/models/#configure-models) to avoid listing every single option but it's not needed. Sample configuration:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "provider": {
    "tensorx": {
      "npm": "@ai-sdk/openai-compatible",
      "name": "TensorX",
      "options": {
        "baseURL": "https://api.tensorx.ai/v1"
      }
    }
  }
}
```

### omp

Follow the official [models and providers configuration](https://github.com/can1357/oh-my-pi/blob/main/docs/models.md#model-and-provider-configuration-modelsyml--modelsyaml). Sample configuration:

```yaml
providers:
  TensorX:
    baseUrl: https://api.tensorx.ai/
    apiKey: TENSORX_API_KEY
    api: openai-completions
    authHeader: true
    auth: apiKey
    disableStrictTools: false
    discovery:
      type: openai-models-list
```

### Open Code Review

Setting it up is very simple,

1.  install via the [official instructions](https://open-codereview.ai/)
2.  configure environment variables

Environment variables example:

```bash
export OCR_LLM_URL=$TENSORX_BASE_URL
export OCR_LLM_TOKEN=$TENSORX_API_KEY
export OCR_LLM_MODEL=z-ai/glm-5.3-flash
```

Use `ocr llm test` to check all is working.

### VS Code

VS Code does not auto-detect models, so we need to specificy the exact configuration options. See their [Model configuration reference](https://code.visualstudio.com/docs/agent-customization/language-models#_model-configuration-reference).

```json
[
  {
    "name": "TensorX",
    "vendor": "customendpoint",
    "apiKey": "${input:chat.lm.secret.55552a16}",
    "apiType": "chat-completions",
    "models": [
      {
        "id": "deepseek/deepseek-v4-flash-0731",
        "name": "DeepSeek V4 Flash",
        "url": "https://api.tensorx.ai/v1",
        "toolCalling": true,
        "vision": false,
        "thinking": true,
        "supportsReasoningEffort": ["none", "low", "high", "max"],
        "maxInputTokens": 1048576,
        "maxOutputTokens": 16384
      },
      {
        "id": "z-ai/glm-5.3-flash",
        "name": "GLM 5.3 Flash",
        "url": "https://api.tensorx.ai/v1",
        "toolCalling": true,
        "vision": true,
        "thinking": true,
        "supportsReasoningEffort": ["low", "high", "max"],
        "maxInputTokens": 1048576,
        "maxOutputTokens": 16384
      },
      {
        "id": "z-ai/glm-5.3",
        "name": "GLM 5.3",
        "url": "https://api.tensorx.ai/v1",
        "toolCalling": true,
        "vision": true,
        "thinking": true,
        "supportsReasoningEffort": ["low", "high", "max"],
        "maxInputTokens": 1048576,
        "maxOutputTokens": 16384
      }
    ]
  }
]
```

## Troubleshooting

-   "key not allowed to access model": make sure you are using the correct model identifier
-   "quota reached": make sure you set "max tokens" / "max output tokens" to a low value (16384 or 32768).