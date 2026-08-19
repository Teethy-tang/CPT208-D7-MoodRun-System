# Mood Analysis Product Design

## Purpose

Mood analysis helps a user name a possible emotional state and choose an appropriate next step. It does not diagnose a condition, measure a person's true internal state, or replace the user's own judgement.

## Current gap

The local classifier already emits a `supportLevel: crisis` signal for selected expressions, but the current UI flow retains only the suggested mood and continues to expose the normal acceptance path. This safety integration must be corrected before a remote model is introduced.

The existing rule engine remains useful as:

- an immediate safety signal;
- an offline fallback;
- a deterministic baseline for evaluation;
- a source of regression fixtures.

## Required flow

```mermaid
flowchart TD
    Input[User text] --> LocalGate[Local deterministic safety gate]
    LocalGate -->|Crisis signal| Support[Stop normal recommendation and show support flow]
    LocalGate -->|No crisis signal| Gateway[MoodRun server API]
    Gateway --> Provider[Model provider adapter]
    Provider --> Validate[Schema and policy validation]
    Validate -->|Invalid or unavailable| Fallback[Rule fallback or clarification]
    Validate -->|Low confidence| Clarify[Ask a short clarification]
    Validate -->|Usable suggestion| Confirm[User confirms or corrects]
    Confirm --> Policy[Deterministic running policy]
```

The local safety gate cannot be replaced by a cheap or capable large model. The final safety level should use the most cautious valid signal from deterministic policy and model-assisted analysis.

## Stable domain result

Provider output must be translated into a provider-neutral result and validated before use:

```ts
type MoodId =
  | 'happy'
  | 'sad'
  | 'angry'
  | 'anxious'
  | 'tired'
  | 'neutral'
  | 'uncertain';

interface MoodAnalysisResult {
  primaryMood: MoodId;
  secondaryMood?: MoodId;
  intensity: 'low' | 'medium' | 'high';
  confidenceBand: 'low' | 'medium' | 'high';
  safetyLevel: 'normal' | 'concern' | 'crisis';
  shouldRecommendRun: boolean;
  evidence: string[];
  supportiveReply: string;
  clarificationQuestion?: string;
}
```

Numeric confidence must not be shown as a calibrated probability unless calibration has been measured on a representative evaluation set.

## Provider contract

The product should depend on an interface rather than an SDK:

```ts
interface MoodAnalysisProvider {
  analyze(
    input: MoodAnalysisInput,
    signal: AbortSignal,
  ): Promise<MoodAnalysisResult>;
}
```

Expected implementations:

- `RuleBasedMoodProvider`
- at least two remote-provider experiments
- `HybridMoodProvider` for safety, remote analysis, validation, and fallback

Model-provider credentials belong only on the server. A `VITE_` environment variable is public client configuration and is never suitable for a provider secret.

## Server endpoint

Initial contract:

```text
POST /api/v1/mood/analyze
```

The endpoint should enforce input length, authentication or anonymous quotas, request timeouts, schema validation, provider budgets, and safe error responses. It should not log raw mood text by default.

## Running-policy boundary

The model may suggest an emotional state. Deterministic product code decides whether to offer a run, walk, pause, meditation, clarification, or support flow. A provider response cannot directly set distance, pace, medical advice, or emergency instructions.

## Evaluation before selection

Build a bilingual, privacy-safe labelled set covering:

- clear and mixed emotions;
- neutral and uncertain text;
- negation and double negation;
- quotation and third-person statements;
- sarcasm, slang, emojis, and spelling errors;
- physical discomfort and fatigue;
- crisis and ambiguous-risk expressions.

Measure at least:

- safety recall and false escalation rate;
- macro agreement across mood categories;
- abstention quality for `uncertain`;
- user correction rate;
- structured-output validity;
- P50 and P95 latency;
- failure and fallback rate;
- cost per valid analysis.

Do not choose a provider from public benchmarks or price alone. Run the same versioned prompt and fixtures against every candidate.

## Privacy requirements

- Obtain appropriate notice and consent before remote processing.
- Send only the minimum text required for the current analysis.
- Do not send location, profile, or historical reflections unless a separately reviewed feature needs them.
- Document provider retention, training, region, and deletion behaviour.
- Avoid free tiers that may use sensitive prompts for product improvement in a real-user deployment.
- Store corrections only with a clear purpose and without unnecessary raw text.

## Release gates

1. Crisis signals block the normal recommendation path.
2. Invalid model output cannot reach product policy.
3. Provider timeout and quota exhaustion have a tested fallback.
4. The user can reject or correct every inferred mood.
5. Safety, validity, latency, and cost thresholds are recorded before rollout.
6. A feature flag can disable remote analysis without shipping a new client.
