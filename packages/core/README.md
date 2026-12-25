# @poyoapi/core

Catalog-driven JavaScript client for the PoYo Agent API. Endpoint schemas are loaded from the hosted Capability Registry instead of being duplicated in this package.

## Install

```bash
npm install @poyoapi/core
```

Node.js 20 or newer is required.

## Usage

```ts
import {PoyoClient} from "@poyoapi/core";

const client = new PoyoClient({apiKey: process.env.POYO_API_KEY});
const capability = await client.capability("gpt-image-2");
const task = await client.submit("gpt-image-2", {
  prompt: "A mountain lake at sunrise",
  size: "4:3",
});
const completed = await client.waitTask(task.task_id);
```


See the [PoYo website](https://poyo.ai/).

## License

MIT
