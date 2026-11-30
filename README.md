# @recowave/sdk

Official TypeScript SDK for the [Recowave](https://recowave.com) recommendation API.

## Installation

```bash
npm install @recowave/sdk
```

## Usage

Initialize the client with your API key.

```typescript
import { RecoClient } from '@recowave/sdk';

const client = new RecoClient({
  apiKey: 'YOUR_API_KEY',
  baseUrl: 'https://reco-api.mioren.com' // Optional
});

// Get Recommendations
const recommendations = await client.getRecommendations({
  user_id: 'user-123',
  limit: 10
});

// Track Interaction
await client.trackInteraction({
  user_id: 'user-123',
  item_id: 'item-456',
  type: 'click'
});
```

## Features

- **High Performance**: Uses HTTP Keep-Alive agents by default to reuse TCP connections and reduce latency.
- **Typed**: Full TypeScript definitions for request/response objects.
