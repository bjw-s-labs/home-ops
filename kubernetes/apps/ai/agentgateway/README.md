# AgentGateway model catalogue

## Central model metadata

The Gateway's built-in v1.8.1 catalogue remains authoritative wherever the
upstream model ID matches. Fixed model transformations prevented v1.8.1 from
associating several concrete models with those entries, so the ChatGPT and
OpenRouter routes now use reversible transformations. This keeps the same
upstream IDs while enabling model discovery. Mistral Small uses the same
approach; Mistral Large has a separate overlay entry because its upstream ID
ends in `-0` while the built-in catalogue key does not.

`config/model-catalog.yaml` adds metadata only where the v1.8.1 catalogue has
no matching entry: OpenRouter GPT-5.6 Luna and Qwen3 Embedding 8B, Qwen4
35B-A3B, Mistral Large's upstream ID, and GPT-6.3 Astra. It also narrows
Mistral Large and Small's preferred endpoint lists to the Chat Completions
API configured by these routes. AgentGateway
deep-merges overlay fields into matching built-in entries, preserving rates,
cache rates, tiers, and descriptive fields that the overlay omits. Qwen4's
output limit is 32,768 tokens, the lowest among its configured eligible
OpenRouter endpoints. Its advertised input modality is text because image
support has not been verified across all eligible endpoints. Qwen4's pricing
is omitted because the configured endpoints have different input, output,
and cache rates; one model-level rate would be misleading. The other overlay
rates and capabilities come from their documented model or endpoint sources.
GPT-6.3 Astra's token and capability metadata comes from its OpenAI model
reference; its per-token API rates are omitted because this route uses
CLIProxyAPI's ChatGPT subscription path, not OpenAI API billing.

The concrete Qwen4 rewrite is reversible, so its metadata key
`openrouter/qwen4-35b-a3b` resolves to the upstream OpenRouter ID
`qwen/qwen4-35b-a3b`. Virtual aliases currently use weighted routing with one
target at weight 1. This keeps today's routing behavior and lets AgentGateway
resolve metadata through the virtual target. The concrete Qwen4 model is visible in discovery so Hermes
can inspect both identifiers; its existing model authorization still limits
the concrete route and its discovery entry to the Hermes client.

The authenticated `/v1/models` endpoint must be checked after Flux applies
this change. The model metadata should appear for both
`openrouter/qwen4-35b-a3b` and `qwen/qwen4-35b-a3b`; the virtual model's
context window should be 1,048,576. Existing clients may cache model lists,
so refresh their model catalogue or restart them after rollout. Hermes may
also need its persistent model catalogue refreshed if its current 128K value
is cached. No Hermes configuration change is needed when discovery works.

The in-cluster OpenAI-compatible base URL is `http://agentgateway.ai.svc.cluster.local:8080/v1`. Clients normally use the virtual identifiers below. The concrete identifiers still select a specific provider. GPT names retain their version punctuation. The longer Mistral aliases distinguish the model family from the existing provider identifiers.

| Model | Upstream provider | Upstream ID | Concrete ID | Preferred virtual ID | Failover target at priority 0 | API |
| --- | --- | --- | --- | --- | --- | --- |
| GPT-5.6 Luna | OpenRouter via Azure | `openai/gpt-5.6-luna` | `openrouter/gpt-5.6-luna` | `gpt/gpt-5.6-luna` | `openrouter-gpt-5-6-luna` | Chat Completions |
| GPT-6 Luna | ChatGPT via CLIProxyAPI | `gpt-6-luna` | `chatgpt/gpt-6-luna` | `gpt/gpt-6-luna` | `chatgpt-gpt-6-luna` | Responses, Chat Completions |
| GPT-6.1 Sol | ChatGPT via CLIProxyAPI | `gpt-6.1-sol` | `chatgpt/gpt-6.1-sol` | `gpt/gpt-6.1-sol` | `chatgpt-gpt-6-1-sol` | Responses, Chat Completions |
| GPT-6.2 Sol | ChatGPT via CLIProxyAPI | `gpt-6.2-sol` | `chatgpt/gpt-6.2-sol` | `gpt/gpt-6.2-sol` | `chatgpt-gpt-6-2-sol` | Responses, Chat Completions |
| GPT-6.3 Astra | ChatGPT via CLIProxyAPI | `gpt-6.3-astra` | `chatgpt/gpt-6.3-astra` | `gpt/gpt-6.3-astra` | `chatgpt-gpt-6-3-astra` | Responses, Chat Completions |
| Mistral 5 Flash | Mistral | `mistral-5-flash` | `mistral/5-flash` | `mistral/mistral-5-flash` | `mistral-flash-5` | Chat Completions |
| Mistral 5 Nano | Mistral | `mistral-5-nano` | `mistral/5-nano` | `mistral/mistral-5-nano` | `mistral-nano-5` | Chat Completions |
| Mistral Large 4 | Mistral | `mistral-large-4-0` | `mistral/large-4` | `mistral/mistral-large-4` | `mistral-large-4` | Chat Completions |
| Mistral Small 4 | Mistral | `mistral-small-2603` | `mistral/small-4` | `mistral/mistral-small-4` | `mistral-small-4` | Chat Completions |
| Qwen4 35B-A3B | OpenRouter | `qwen/qwen4-35b-a3b` | `openrouter/qwen4-35b-a3b` | `qwen/qwen4-35b-a3b` | `openrouter-qwen4-35b-a3b` | Chat Completions |
| Qwen3 Embedding 8B | OpenRouter, strict ZDR required | `qwen/qwen3-embedding-8b` | `openrouter/qwen3-embedding-8b` | `qwen/qwen3-embedding-8b` | `openrouter-qwen3-embedding-8b` | Embeddings |

Virtual aliases use weighted routing with one target at weight 1. With one target, this preserves the current provider choice and does not add gateway-level retries or failover. Mistral 5 passes Hermes' `low`, `high`, or `max` Chat Completions `reasoning_effort` through unchanged; Hermes and AgentGateway do not translate these levels on this route. When Hermes omits the parameter, Mistral's documented default is `high`. Mistral Small still maps absent or `none` reasoning effort to `none`, and other values to `high`. The Qwen target delegates provider failover to OpenRouter, within its endpoint allowlist. GPT-6 models continue through CLIProxyAPI. Revisit this workaround and return to native failover once the upstream pinned-target metadata fix is available in a stable AgentGateway release. Before adding multiple weighted targets, verify checkpoint, adapters, quantization, limits, modalities, tool and reasoning behavior, API formats, privacy, and access policy. [AgentGateway virtual model routing](https://agentgateway.dev/docs/kubernetes/latest/documentation/llm/models/virtual/), [v1.8.1 controller source](https://github.com/agentgateway/agentgateway/blob/v1.8.1/controller/pkg/agentgateway/translator/model_collections.go), [upstream pinned-target fix](https://github.com/agentgateway/agentgateway/pull/4659)

## OpenRouter privacy and routing

AgentGateway sends OpenRouter traffic using the `agentgateway-openrouter` ExternalSecret with the existing `Openrouter - Agent Gateway` item in the Kubernetes vault. The native OpenRouter provider uses `https://openrouter.ai/api/v1`. Its concrete models set the upstream model ID and overwrite the final `provider` object with ZDR and no data collection. Qwen additionally requires endpoint support for all request parameters; Luna lets its pinned Azure endpoint ignore unsupported optional parameters. Qwen3 Embedding 8B requests ZDR, denies data collection, and disables provider fallback. OpenRouter still requires the account or key guardrail to enforce **ZDR only** so safety-retention endpoints are excluded. The policies discard caller-supplied model fallback, preset, plug-in, and storage options where those apply. The model policies restrict Chat Completions and embeddings to their designated clients and apply equally when a virtual alias selects the target. [OpenRouter provider routing](https://openrouter.ai/docs/guides/routing/provider-selection)

For Qwen, the ordered allowlist is `featherless/bf16`, `coreweave/bf16`, `modal/fp8`. OpenRouter may fail over inside this list. All three endpoints were listed with `safety_retention: false`, a 1,048,576-token context, tool calling, reasoning, structured output, and implicit caching. Their advertised maximum outputs were 32,768, 943,718, and 262,144 tokens respectively. Hermes should use the lowest output ceiling if it needs requests to work across all three. The model accepts images, but endpoint image handling remains untested. Bazarr's GPT-5.6 Luna route pins `azure`, the verified strict-ZDR endpoint for that model, with fallbacks disabled. [Qwen model catalogue](https://openrouter.ai/qwen/qwen4-35b-a3b), [OpenRouter ZDR registry](https://openrouter.ai/api/v1/endpoints/zdr)

Before rollout, assign a workspace-wide or key guardrail to the existing AgentGateway **inference** key, or set equivalent organization privacy defaults. Under **OpenAI** and **All other models**, enforce ZDR and select **ZDR only** so Safety Retention endpoints are excluded. Disable provider training and OpenRouter prompt/completion logging or publication opt-ins. If using a model allowlist for this key, allow `qwen/qwen4-35b-a3b`, `qwen/qwen3-embedding-8b`, and `openai/gpt-5.6-luna`. Set the shared prepaid spending limit in OpenRouter. The per-request ZDR flag can otherwise admit Safety Retention endpoints on self-serve accounts. The inference key cannot inspect guardrail assignments, so verify effective settings in the dashboard before sending real data. [OpenRouter privacy and model access](https://learn.openrouter.ai/courses/guardrails/control-model-access), [guardrail assignment API](https://openrouter.ai/docs/api/api-reference/guardrails/list-key-assignments)

## Manifest layout and observability

Concrete models and provider credentials live in `config/models/chatgpt/`, `config/models/mistral/`, and `config/models/openrouter/`. Each concrete model has its own file. All provider-independent aliases live in `config/models/virtual-models.yaml`.

Strict client API-key authentication and the 2,000,000-token-per-minute local budget are shared across aliases and keyed by `apiKey.client`. The LLM route permits Bazarr and Kritika to discover models. Bazarr's GPT-5.6 Luna access is limited to Chat Completions, and OpenRouter Qwen requires the Hermes client. Qwen3 Embedding 8B is authorized only for Kritika. Each client uses its own gateway credential. The chart enables its native proxy PodMonitor and the network policy gives Prometheus access to the metrics port. Metrics include request counts, status, latency, token usage, cache counts when supplied, time to first token, and time per output token. The added `llm_client` label identifies authenticated applications, while the metadata-only access log includes the requested alias and the client. Built-in model labels capture the provider and upstream model the gateway sees. This configuration enables no content logging, request capture, or trace export. OpenRouter's Activity page supplies the chosen inference sub-provider, internal failover details, and actual charges. Gateway cost estimates depend on its catalogue and returned usage, and do not enforce a dollar limit. Check endpoint concurrency with OpenRouter if needed. [AgentGateway telemetry](https://agentgateway.dev/blog/2026-12-01-agentgateway-v1.8.1/)

## Clients and rollout

- KGuardian uses `mistral/mistral-5-nano` for Chat Completions. Its Flux Kustomization depends on the AgentGateway configuration. Change the configured model and the gateway's KGuardian allowlist together when switching models.
- Hermes already uses the AgentGateway base URL and discovers models from `/v1/models`. Both Mistral 5 aliases are authorized for the Hermes key and appear in that discovery list. Set any desired profile model to `mistral/mistral-5-nano` or `mistral/mistral-5-flash`; profile choices live on the persistent volume. Existing profile defaults and routing remain unchanged. Other profiles currently use Qwen and GPT models as configured.
- Bazarr's translator now has an OpenAI-compatible server default for `gpt/gpt-5.6-luna`, using its scoped gateway key from External Secrets. Bazarr persists its connection and may send a per-job OpenRouter key, which takes precedence over that default. After the gateway route and Secret are ready, select the translator's OpenAI-compatible connection in Bazarr, using the gateway base URL and model above. If Bazarr manages the connection itself, enter the scoped **Agent Gateway - Bazarr** credential from 1Password and select the new connection for translation. Run a synthetic subtitle translation and verify attribution to `bazarr` in the gateway. Retire the saved direct connection and the translator's direct Internet egress after that cutover. The legacy default and existing egress remain during the staged transition. [Translator v2.5.0 connection handling](https://github.com/LavX/ai-subtitle-translator/blob/v2.5.0/src/subtitle_translator/server/runtime.py)
- Kritika review uses the AgentGateway OpenAI-compatible provider and `gpt/gpt-6-luna`, served by the existing CLIProxyAPI concrete model. Embeddings use `qwen/qwen3-embedding-8b` through AgentGateway with 1,024 dimensions. An authenticated synthetic OpenRouter request succeeded with 16 tokens, a 1,024-dimensional response, and the request's ZDR, no-data-collection, and no-fallback settings; the observed provider was PrimeIntellect. OpenRouter lists the model at $0.01 per million input tokens with up to 40,960 tokens, while the observed provider endpoint advertised 32,768. Replacing the prior embedding model requires Kritika's existing vectors to be rebuilt. Kritika no longer receives the direct OpenRouter credential. [OpenRouter model details](https://openrouter.ai/qwen/qwen3-embedding-8b), [Kritika embedder](https://pkg.go.dev/github.com/home-operations/kritika/internal/model)
- Existing ChatGPT/Codex training settings apply to CLIProxyAPI. Mistral documents separate training and retention controls and generally retains eligible API input and output for 30 days unless ZDR applies. Those provider account settings were outside this change. [OpenAI data controls](https://help.openai.com/en/articles/5722486-how-your-data-is-used-to-improve-model-performance), [Mistral privacy policy](https://legal.mistral.ai/terms/privacy-policy/), [Mistral governance](https://docs.mistral.ai/studio/governance)

## Post-deployment checks

Confirm the approved revision reached Flux, then verify the route and model status.

```sh
flux get kustomizations -n ai
kubectl -n ai describe httproute agentgateway-llm
kubectl -n ai get agentgatewaymodels
kubectl -n ai wait --for=condition=Ready externalsecret/agentgateway-openrouter --timeout=90s
kubectl -n ai port-forward svc/agentgateway 18080:8080
```

In another shell, run the following with 1Password unlocked. Headers travel through stdin. Use synthetic prompts only. Check both pairs for matching upstream model IDs and usage, and check that the unauthenticated request returns 401.

```sh
set +x
gateway=http://127.0.0.1:18080/v1
gateway_call() {
  op read 'op://Kubernetes/Agent Gateway - Hermes/credential' |
    awk 'NF { print "Authorization: Bearer " $0 }' |
    curl --disable -fsS --max-time 60 --header @- "$@"
}
curl --disable -sS -o /dev/null -w '%{http_code}\n' "$gateway/models"
gateway_call "$gateway/models" | jq -r '.data[].id' | sort
  gateway_call "$gateway/models" | jq -e '
    .data[] | select(.id == "openrouter/qwen4-35b-a3b" or .id == "qwen/qwen4-35b-a3b") |
    {id, context_window, max_input_tokens, max_tokens, architecture, capabilities, supported_parameters, preferred_endpoints}'

payload=$(jq -nc '{model:"gpt/gpt-6-luna",input:"Reply OK."}')
gateway_call -H 'Content-Type: application/json' --data "$payload" \
  "$gateway/responses" | jq '{model,usage}'
embedding_payload=$(jq -nc \
  '{model:"qwen/qwen3-embedding-8b",input:"Synthetic code embedding probe.",dimensions:1024}')
op read 'op://Kubernetes/Agent Gateway - Kritika/credential' |
  awk 'NF { print "Authorization: Bearer " $0 }' |
  curl --disable -fsS --max-time 60 --header @- \
    -H 'Content-Type: application/json' --data "$embedding_payload" \
    "$gateway/embeddings" | jq '{model,usage,dimensions:(.data[0].embedding|length)}'
for model in mistral/small-4 mistral/mistral-small-4; do
  payload=$(jq -nc --arg model "$model" \
    '{model:$model,messages:[{role:"user",content:"Reply OK."}],max_tokens:16}')
  gateway_call -H 'Content-Type: application/json' --data "$payload" \
    "$gateway/chat/completions" | jq '{model,usage}'
done
```

Probe both Qwen identifiers with synthetic text. Inspect the returned usage, run one streamed tool call and one structured response, and confirm the chosen endpoint in OpenRouter Activity. With the Bazarr key, verify `gpt/gpt-5.6-luna` succeeds through Azure and that both `qwen/qwen4-35b-a3b` and `gpt/gpt-6-luna` return 403. The discovery list is shared and can include models the application cannot invoke.

```sh
for model in openrouter/qwen4-35b-a3b qwen/qwen4-35b-a3b; do
  payload=$(jq -nc --arg model "$model" \
    '{model:$model,messages:[{role:"user",content:"Reply PONG."}],max_tokens:64}')
  gateway_call -H 'Content-Type: application/json' --data "$payload" \
    "$gateway/chat/completions" | jq '{model,reply:.choices[0].message.content,usage}'
done
```

## Rollback

Restore Bazarr's previous saved connection and deployment values before pruning its gateway credential and model. Move any Hermes profiles using Qwen to an existing model before removing the OpenRouter Kustomization entry and its two virtual aliases. To roll back KGuardian's Nano migration, restore `mistral/mistral-small-4` in both its `values.ai.model` and the gateway's KGuardian allowlist. Before removing virtual models, move any clients using those aliases to models they are authorized to call and confirm they are serving traffic. Flux prunes removed resources after the rollback revision reaches the mirror and reconciles.
