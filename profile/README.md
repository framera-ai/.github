<p align="center">
  <a href="https://developer.framera.ai"><img src="https://raw.githubusercontent.com/framera-ai/.github/main/profile/assets/framera-org-banner.jpg" alt="Framera AI: finished AI films from one API call" width="100%"></a>
</p>

**Finished AI films from one prompt or one API call.** Framera AI writes the story, keeps the characters consistent, shoots the scenes and cuts them together with dialogue, sound and music: a finished film of up to a minute, in 720p or 1080p. The same API key also makes talking avatars, UGC ads, images, voice and audio.

**Highest quality, lowest price.** Pay per request from a prepaid balance, with no plans and no seats. A request that fails is never charged.

### Official SDKs

| | Install | Repository |
|---|---|---|
| **Node.js / TypeScript** | `npm install @framera/sdk` | [framera-node](https://github.com/framera-ai/framera-node) |
| **Python** | `pip install framera` | [framera-python](https://github.com/framera-ai/framera-python) |

```ts
const job = await framera.videos.create({
  prompt: 'A candlelit tea room at sunset, soft piano',
  durationSeconds: 60,
  resolution: '1080p',
});
const film = await framera.jobs.wait(job.id);
```

<p align="center">
  <a href="https://developer.framera.ai"><img src="https://raw.githubusercontent.com/framera-ai/.github/main/profile/assets/framera-api-products.jpg" alt="Everything you can make with the Framera API" width="100%"></a>
</p>

### Start here

- [Get an API key](https://developer.framera.ai/register)
- [Quickstart](https://developer.framera.ai/docs/quickstart)
- [API reference](https://developer.framera.ai/docs/api)
- [Playground](https://developer.framera.ai/playground)
- [Run in Postman](https://www.postman.com/framera-ai-8225569/framera-ai/collection/60662239-1d27c93f-f556-44f2-b090-8126cdaba95e)
- [Pricing](https://developer.framera.ai/pricing)
- [Make films in the browser at framera.ai](https://framera.ai)

Questions: [hello@framera.ai](mailto:hello@framera.ai)
