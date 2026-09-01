# Agentic engineering setup

We [chose TensorX for AI inference](https://wagtail.org/blog/comparing-open-weight-ai-models-and-providers/). Here is guidance on how to use it. This guidance is also suitable for any other provider with comparable models.

## Pick a harness for SWE

We recommend using a harness that has good support for multiple inference providers. This will allow you to easily switch between TensorX models and those of Anthropic or OpenAI on occasion.

Recommended CLI harnesses:

-   [OpenCode](https://opencode.ai/). Automatically configures [TensorX models via the models.dev database](https://models.dev/providers/tensorx/).
-   [pi](https://pi.dev/). Requires manual [custom models](https://pi.dev/docs/latest/models) configuration.
-   [Open Code Review](https://open-codereview.ai/). For code review only.
-   **Add any other recommendations?** The most important factor is support for multiple providers, with the OpenAPI Chat Completions API.

Recommended IDEs:

-   VS Code. Requires [manual models configuration](https://code.visualstudio.com/docs/agent-customization/language-models#_manage-language-models).
-   Other recommendations welcome!

## Pick a model for SWE

**Expect to change models every 2-3 months**. TensorX has [great options](https://tensorx.ai/models/) and they change often. See [comparing open weight AI models](https://wagtail.org/blog/comparing-open-weight-ai-models-and-providers/) for the rationale.

Current recommendations (2026-09-01):

-   [GLM 5.3 Flash](https://tensorx.ai/models/z-ai--glm-5.3-flash/) for 90% of tasks (capable, cheap, fast). **This model requires reasoning to provide competitive results**. Make sure your harness can set thinking/reasoning to "high" or "max" effort for the best results.
-   [GLM 5.3](https://tensorx.ai/models/z-ai--glm-5.3/) for the top 10% of more demanding tasks.

## Monitor your usage and its cost

Make sure your harness is set up to report on tokens usage, cache hit rates, and costs, with the correct cost rates per TensorX docs. We recommend a personal budget of:

-   $100 per month
-   This translates to 833M total tokens per month with an efficient model
-   Or 38M tokens per month with a flagship model.

Use [AgentsView](https://www.agentsview.io/) to track your personal usage across projects / providers / models. Tips to more efficiently use AI:

1.  Write scripts with code for tasks that could be deterministic and AI-free.
2.  Use smaller models like DeepSeek V4 Flash.
3.  Switch to more recent and efficient models.
4.  Provide automated verification for AI agents so they complete tasks more reliably.
5.  Use more advanced prompting techniques to get better results out of smaller models.

Note: AgentsView reports correct token counts for a wide range of agents. Costs are indicative only, they are based on [manually-updated LiteLLM data](https://github.com/BerriAI/litellm/commits/main/model_prices_and_context_window.json) that will always be out of sync with inference providers.

## Harness configurations

### Pi coding agent

pi doesn’t automatically detect TensorX as a provider. Follow their [Custom Models](https://pi.dev/docs/latest/models) documentation.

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

```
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

### Open Code Review

Setting it up is very simple,

1.  install via the [official instructions](https://open-codereview.ai/)
2.  configure environment variables

Environment variables example:

```
export OCR_LLM_URL=$TENSORX_BASE_URL
export OCR_LLM_TOKEN=$TENSORX_API_KEY
export OCR_LLM_MODEL=z-ai/glm-5.3-flash
```

Use `ocr llm test` to check all is working.

### VS Code

VS Code does not auto-detect models, so we need to specificy the exact configuration options. See their [Model configuration reference](https://code.visualstudio.com/docs/agent-customization/language-models#_model-configuration-reference).

```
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