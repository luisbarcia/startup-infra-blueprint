# 09 — AI Stack

## TL;DR

Use Vercel AI SDK for application integration. LiteLLM for multi-model routing in dev, Vercel AI Gateway for production. Langfuse for LLM observability. pgvector for RAG under 50M vectors. Prompt caching saves 45-80% on costs. Promptfoo for evals.

---

## Phase: Solo

### LLM Integration (Vercel AI SDK)

Don't build your own LLM client. Use Vercel AI SDK — it handles streaming, tool calling, structured output, and multi-provider support.

```typescript
import { generateText, streamText, tool } from 'ai';
import { anthropic } from '@ai-sdk/anthropic';
import { z } from 'zod';

// Simple generation
const { text } = await generateText({
    model: anthropic('claude-sonnet-4-5'),
    prompt: 'Summarize this customer feedback...',
});

// Streaming (for chat UIs)
const result = streamText({
    model: anthropic('claude-sonnet-4-5'),
    messages: conversationHistory,
    tools: {
        lookupOrder: tool({
            description: 'Look up order details by ID',
            parameters: z.object({
                orderId: z.string(),
            }),
            execute: async ({ orderId }) => {
                return await db.query('SELECT * FROM orders WHERE id = $1', [orderId]);
            },
        }),
    },
});
```

**Model selection (2026):**

| Model | Use case | Cost (1M tokens) | Speed |
|-------|---------|-------------------|-------|
| Claude Haiku | Classification, extraction, routing | ~$0.25 input | Fast |
| Claude Sonnet | General tasks, coding, analysis | ~$3 input | Medium |
| Claude Opus | Complex reasoning, long documents | ~$15 input | Slow |
| GPT-4o Mini | Budget tasks, high volume | ~$0.15 input | Fast |

### Prompt Management

Treat prompts as production assets, not strings in your code.

```typescript
// prompts/customer-summary.ts
export const CUSTOMER_SUMMARY_PROMPT = {
    version: '2.1',
    system: `You are a customer success analyst. Analyze the provided data and return a structured summary.

Rules:
- Be concise (max 3 sentences per section)
- Include specific numbers
- Flag anomalies
- Never fabricate data not present in the input`,
    
    buildUserMessage: (data: CustomerData) => `
<customer_data>
${JSON.stringify(data, null, 2)}
</customer_data>

Summarize this customer's health status.`,
};
```

**Prompt versioning rules:**
1. Store prompts in code (version-controlled, reviewable)
2. Include version number in prompt metadata
3. Never change a prompt without testing via evals
4. Log which prompt version produced each output

### Cost Management: The 70/20/10 Rule

Route requests to the cheapest model that can handle them:

```
70% → Budget model (Haiku, GPT-4o Mini)     ~$0.15-0.25/1M tokens
20% → Mid-tier model (Sonnet, GPT-4o)       ~$3/1M tokens
10% → Premium model (Opus, o1)              ~$15/1M tokens
```

```typescript
function selectModel(task: string): string {
    // Classification, extraction, simple Q&A → budget
    if (['classify', 'extract', 'route'].includes(task)) {
        return 'claude-3-5-haiku-20241022';
    }
    // Analysis, coding, general tasks → mid-tier
    if (['analyze', 'code', 'summarize'].includes(task)) {
        return 'claude-sonnet-4-5';
    }
    // Complex reasoning, multi-step, critical → premium
    return 'claude-opus-4';
}
```

### Prompt Caching

Anthropic's prompt caching reduces costs by 45-80% for repeated system prompts and context.

```typescript
const result = await generateText({
    model: anthropic('claude-sonnet-4-5'),
    messages: [
        {
            role: 'system',
            content: longSystemPrompt,  // Cached after first call
            experimental_providerMetadata: {
                anthropic: { cacheControl: { type: 'ephemeral' } },
            },
        },
        { role: 'user', content: userQuery },
    ],
});
```

**Cache pricing (Anthropic):**
- Cache write: 25% premium over base price
- Cache read: 90% discount over base price
- Cache TTL: 5 minutes (auto-refreshed on hit)

For a system prompt of 2,000 tokens called 100 times:
- Without caching: 200,000 input tokens billed
- With caching: 2,000 tokens (write) + 198,000 tokens at 90% discount

### Guardrails (Defense-in-Depth)

Never trust LLM output. Validate everything.

```typescript
// Layer 1: Input sanitization
function sanitizeForPrompt(input: string): string {
    return input
        .replace(/```/g, '')           // Prevent code injection
        .replace(/<\/?[^>]+(>|$)/g, '') // Strip HTML
        .slice(0, 10000);               // Limit length
}

// Layer 2: Structured output validation
const responseSchema = z.object({
    summary: z.string().max(500),
    sentiment: z.enum(['positive', 'neutral', 'negative']),
    score: z.number().min(0).max(100),
});

const { object } = await generateObject({
    model: anthropic('claude-sonnet-4-5'),
    schema: responseSchema,
    prompt: sanitizeForPrompt(userInput),
});
// `object` is guaranteed to match the schema

// Layer 3: Output validation before use
if (object.summary.includes('DROP TABLE')) {
    throw new Error('Suspicious LLM output detected');
}
```

---

## Phase: Small Team

### LLM Gateway (LiteLLM)

When you use multiple models, route through a gateway instead of calling each API directly.

**LiteLLM** (self-hosted) — unified API for 100+ LLM providers:

```yaml
services:
  litellm:
    image: ghcr.io/berriai/litellm:main-latest
    restart: unless-stopped
    environment:
      ANTHROPIC_API_KEY: ${ANTHROPIC_API_KEY}
      OPENAI_API_KEY: ${OPENAI_API_KEY}
    volumes:
      - ./litellm-config.yaml:/app/config.yaml
    ports:
      - "4000:4000"
    command: ["--config", "/app/config.yaml"]
```

```yaml
# litellm-config.yaml
model_list:
  - model_name: fast
    litellm_params:
      model: anthropic/claude-3-5-haiku-20241022
  - model_name: balanced
    litellm_params:
      model: anthropic/claude-sonnet-4-5
  - model_name: premium
    litellm_params:
      model: anthropic/claude-opus-4
      
  # Fallback: if Anthropic is down, use OpenAI
  - model_name: balanced
    litellm_params:
      model: openai/gpt-4o

litellm_settings:
  cache: true
  cache_params:
    type: redis
    host: redis
    port: 6379
```

**Benefits:**
- Single API endpoint for all models
- Automatic fallback between providers
- Cost tracking per model/user
- Rate limiting and budget enforcement
- Response caching

**For production at the edge:** Vercel AI Gateway provides model routing, caching, and guardrails without self-hosting.

### Langfuse for LLM Observability

Deploy Langfuse to track every LLM call:

```yaml
services:
  langfuse:
    image: langfuse/langfuse:latest
    restart: unless-stopped
    environment:
      DATABASE_URL: postgres://langfuse:${DB_PASSWORD}@db:5432/langfuse
      NEXTAUTH_SECRET: ${LANGFUSE_SECRET}
      NEXTAUTH_URL: https://langfuse.example.com
      SALT: ${LANGFUSE_SALT}
    ports:
      - "3100:3000"
```

**Integration with Vercel AI SDK:**

```typescript
import { observeOpenAI } from 'langfuse';

// Wrap your AI SDK calls
const traced = observeOpenAI(anthropic('claude-sonnet-4-5'), {
    generationName: 'customer-summary',
    metadata: { tenantId, userId },
});
```

**What Langfuse shows you:**
- Cost per trace, per user, per feature
- Latency distribution by model
- Token usage trends over time
- Prompt version A/B comparison
- User feedback correlation with model output
- Eval scores over time

### Promptfoo for Evals

Test your prompts like you test your code. Promptfoo runs automated evaluations against golden test cases.

```yaml
# promptfoo.yaml
prompts:
  - file://prompts/customer-summary.txt

providers:
  - id: anthropic:messages:claude-sonnet-4-5
    config:
      max_tokens: 1000

tests:
  - vars:
      customer_data: '{"name": "Acme Corp", "mrr": 5000, "churn_risk": "high"}'
    assert:
      - type: contains
        value: "churn"
      - type: llm-rubric
        value: "Response should identify the high churn risk and suggest retention actions"
      - type: cost
        threshold: 0.01  # Max $0.01 per call

  - vars:
      customer_data: '{"name": "Growth Inc", "mrr": 50000, "churn_risk": "low"}'
    assert:
      - type: not-contains
        value: "churn risk"
      - type: latency
        threshold: 5000  # Max 5 seconds
```

```bash
npx promptfoo eval                    # Run against cache
npx promptfoo eval --no-cache         # Run against live API
npx promptfoo eval --grader openai    # Use LLM-as-judge
```

**Eval criteria for LLM-as-judge:**
1. **Clarity** — Is the response clear and well-structured?
2. **Completeness** — Does it address all parts of the query?
3. **Accuracy** — Are the facts correct based on provided data?
4. **Relevance** — Does it stay on topic?

Set threshold at 0.7 (70%). Below that, the prompt needs revision.

---

## Phase: Growth

### RAG Architecture

Retrieval-Augmented Generation — give the LLM relevant context from your data.

```
User Query → Embed → Vector Search → Top-K Results → LLM + Context → Response
```

**pgvector for RAG (recommended under 50M vectors):**

```typescript
import { embed } from 'ai';
import { anthropic } from '@ai-sdk/anthropic';

// 1. Embed the query
const { embedding } = await embed({
    model: anthropic.textEmbeddingModel('voyage-3'),
    value: userQuery,
});

// 2. Vector search in PostgreSQL
const results = await db.query(`
    SELECT id, title, content,
           1 - (embedding <=> $1::vector) AS similarity
    FROM documents
    WHERE tenant_id = $2
    ORDER BY embedding <=> $1::vector
    LIMIT 5
`, [JSON.stringify(embedding), tenantId]);

// 3. Generate response with context
const { text } = await generateText({
    model: anthropic('claude-sonnet-4-5'),
    system: 'Answer based on the provided context. If the context doesn\'t contain the answer, say so.',
    prompt: `Context:\n${results.rows.map(r => r.content).join('\n\n')}\n\nQuestion: ${userQuery}`,
});
```

**When to move beyond pgvector:**

| Metric | pgvector | Qdrant | Weaviate |
|--------|----------|--------|----------|
| Max practical vectors | 50M | Billions | Billions |
| Query latency (1M vectors) | ~5ms | ~2ms | ~3ms |
| Metadata filtering | SQL WHERE (great) | Payload filters | GraphQL filters |
| Self-hosted | Part of PG | Docker container | Docker container |
| Managed cloud | Supabase, Neon | Qdrant Cloud | Weaviate Cloud |

**Switch to Qdrant when:**
- >50M vectors with sub-10ms latency requirement
- Complex metadata filtering during vector search
- Need multi-tenancy with per-tenant vector isolation at scale
- Vector operations compete with transactional queries for resources

### OpenTelemetry GenAI Conventions

OpenTelemetry has standardized semantic conventions for AI/LLM operations. Instrument once, export to any backend.

```typescript
import { trace } from '@opentelemetry/api';

const tracer = trace.getTracer('ai-service');

async function generateSummary(input: string) {
    return tracer.startActiveSpan('gen_ai.generate', async (span) => {
        span.setAttributes({
            'gen_ai.system': 'anthropic',
            'gen_ai.request.model': 'claude-sonnet-4-5',
            'gen_ai.request.max_tokens': 1000,
            'gen_ai.request.temperature': 0.7,
            'gen_ai.usage.input_tokens': inputTokens,
            'gen_ai.usage.output_tokens': outputTokens,
        });

        const result = await generateText({ ... });

        span.setAttributes({
            'gen_ai.response.finish_reason': 'stop',
            'gen_ai.usage.input_tokens': result.usage.promptTokens,
            'gen_ai.usage.output_tokens': result.usage.completionTokens,
        });

        return result;
    });
}
```

This gives you LLM traces in Grafana alongside your HTTP and database traces.

### Cost Monitoring

Track LLM costs as a first-class metric:

```typescript
// Prometheus metrics for LLM costs
const llmCostCounter = new client.Counter({
    name: 'llm_cost_dollars_total',
    help: 'Total LLM API cost in dollars',
    labelNames: ['model', 'feature', 'tenant'],
});

const llmTokensCounter = new client.Counter({
    name: 'llm_tokens_total',
    help: 'Total tokens used',
    labelNames: ['model', 'direction'], // direction: input/output
});

// After each LLM call
llmCostCounter.inc(
    { model: 'claude-sonnet-4-5', feature: 'ask', tenant: tenantId },
    estimatedCost
);
llmTokensCounter.inc(
    { model: 'claude-sonnet-4-5', direction: 'input' },
    result.usage.promptTokens
);
```

**Alert when:** Daily LLM spend exceeds 2x the 7-day average. Catches runaway loops and abuse early.

---

## Decision Matrix

```
Q: Which LLM to use?
  Budget tasks (classification, routing)  → Haiku / GPT-4o Mini
  General tasks (analysis, coding)        → Sonnet / GPT-4o
  Complex reasoning                       → Opus / o1

Q: LLM gateway?
  Single provider  → Direct API (no gateway needed)
  Multiple providers → LiteLLM (self-hosted) or Vercel AI Gateway
  Need fallback    → LiteLLM with model fallback config

Q: Vector database for RAG?
  <50M vectors   → pgvector (keep it in Postgres)
  >50M vectors   → Qdrant (self-hosted or cloud)

Q: LLM observability?
  Self-hosted → Langfuse (MIT license)
  Cloud       → Langfuse Cloud or Braintrust

Q: Prompt testing?
  Always → Promptfoo (free, acquired by OpenAI, still OSS)
  Run evals before every prompt change

Q: How to manage costs?
  [ ] Model routing (70/20/10 rule)
  [ ] Prompt caching (45-80% savings)
  [ ] Token budgets per feature
  [ ] Prometheus cost metrics + alerts
```

---

## Sources

- [Vercel AI SDK Documentation](https://sdk.vercel.ai/)
- [Anthropic Prompt Caching](https://docs.anthropic.com/en/docs/build-with-claude/prompt-caching)
- [LiteLLM — LLM Gateway](https://docs.litellm.ai/)
- [Langfuse — LLM Observability](https://langfuse.com/docs)
- [Promptfoo — LLM Testing](https://promptfoo.dev/)
- [pgvector — PostgreSQL Vector Extension](https://github.com/pgvector/pgvector)
- [Qdrant — Vector Database](https://qdrant.tech/)
- [OpenTelemetry GenAI Semantic Conventions](https://opentelemetry.io/docs/specs/semconv/gen-ai/)
- [Vercel AI Gateway](https://vercel.com/docs/ai-gateway)
