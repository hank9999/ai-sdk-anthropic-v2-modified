# AI SDK - Anthropic Provider (Modified)

This is a modified version of the Anthropic provider from the [Vercel AI SDK](https://github.com/vercel/ai).

## Attribution

This project is a derivative work based on [@ai-sdk/anthropic](https://www.npmjs.com/package/@ai-sdk/anthropic) from the [Vercel AI SDK](https://github.com/vercel/ai), originally created by Vercel, Inc.

Original source: https://github.com/vercel/ai

## License

This project is licensed under the Apache License, Version 2.0 - see the [LICENSE](LICENSE) file for details.

The original work is Copyright 2023 Vercel, Inc., licensed under the Apache License 2.0.

## Setup

```bash
npm i @hank9999/ai-sdk-anthropic-v2-modified
```

## Provider Instance

```ts
import { anthropic } from '@hank9999/ai-sdk-anthropic-v2-modified';
```

## Example

```ts
import { anthropic } from '@hank9999/ai-sdk-anthropic-v2-modified';
import { generateText } from 'ai';

const { text } = await generateText({
  model: anthropic('claude-3-haiku-20240307'),
  prompt: 'Write a vegetarian lasagna recipe for 4 people.',
});
```

## Documentation

For general usage documentation, please refer to the **[Anthropic provider documentation](https://ai-sdk.dev/providers/ai-sdk-providers/anthropic)** from the original AI SDK.
