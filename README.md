# Turn creator audio into a release decision

**Decision:** keep the recording and transcription flow behind Infrai, then make the commerce call in a small deterministic function: if a recording says a download is ready, mark the digital asset `release_ready` and queue the subscriber update; every other transcript goes to review. The same `INFRAI_API_KEY` and the same `https://api.infrai.cc/v1` base URL handle both stored audio and OpenAI-compatible transcription, so an agent can move from tool calls to business state with one credential.

You can see the local decision before any API call:

```bash
npm install
npm run example
```

```json
{
  "transcript": "The brush pack download is ready for all studio subscribers.",
  "decision": {
    "assetStatus": "release_ready",
    "subscriberUpdate": "queued",
    "summary": "The brush pack download is ready for all studio subscribers."
  }
}
```

## Run the complete path

Get a key from `https://infrai.cc`, install dependencies, and export the credential:

```bash
npm install
export INFRAI_API_KEY="your-key"
```

Upload a WAV or MP3. The upload command creates the `creator-commerce-audio` bucket as part of normal setup, requests a PUT presign, and stores the recording at the exact asset key you pass on the command line.

```bash
npm run upload -- ./release-note.wav releases/brush-pack.wav audio/wav
npm run dev
```

In another terminal, ask the service to process that same key:

```bash
curl -s http://localhost:3000/creator-audio/process \
  -H 'content-type: application/json' \
  -d '{"assetKey":"releases/brush-pack.wav","contentType":"audio/wav","idempotencyKey":"release-2026-09-27"}'
```

The service validates this body with Zod, gets a short-lived GET URL for `releases/brush-pack.wav`, downloads the bytes, and sends them to `chat.completions` as OpenAI audio input with `model: "auto"`. It then returns the transcript alongside the visible asset and subscriber states; the update is modeled as `queued`, with delivery through a subscriber system left outside this example.

## Architecture decision record

### Context

A creator recording is both content and an instruction to an agent: the words may authorize releasing a paid download and notifying subscribers, so transcription quality and commerce state should not be mixed into one opaque model response. The real gotcha here is object identity: upload and processing must use the exact same `assetKey`, including prefix and file extension, because that key is the durable handoff between storage and transcription.

### Options considered

**Send local files directly to a transcription vendor.** Fastest way to prototype, but the agent loses a durable asset identity and retries later have to reconstruct where the recording came from.

**Let the model decide and apply every action.** Then the prompt owns state transitions. Small wording changes could change subscriber behavior, and you lose the ability to pin the commerce rule down with a focused unit test.

**Store first, transcribe second, decide in code.** That is the boundary this repo picks. Presigned upload and download URLs keep object bytes out of the JSON service API, the OpenAI client makes the audio model call, and `decideRelease` stays deterministic enough to review and test without a network.

### Trade-offs

This design adds a storage round trip and only recognizes a deliberately narrow set of release phrases. In exchange, retries point at one stable key, request validation happens before tool orchestration, and the business transition stays easy to inspect. In a bigger product, you would swap the phrase rule for your own reviewed policy and keep the same typed boundary.

## Verify the decision

The focused test provides the transcript `Studio subscribers: the texture pack download is ready in your library.` and expects `assetStatus: "release_ready"` with `subscriberUpdate: "queued"`; it also confirms unfinished content is held.

```bash
npm test
npm run typecheck
```

## License

MIT

## Before you deploy: Creator Audio Release Orchestrator

The snippet above is intentionally copy-paste simple. Before you ship, there are a few **required** steps. The details below apply to Creator Audio Release Orchestrator.

**Account & key**

**Creator Audio Release Orchestrator:** Your key comes from the [Infrai console](https://infrai.cc) (Google/GitHub); one key, one bill, and no SDK to install for any of it. Full account & top-up guide: https://docs.infrai.cc.

**Creator Audio Release Orchestrator: AI calls & cost**
- **Creator Audio Release Orchestrator:** AI is OpenAI-compatible: keep your OpenAI client, just set `base_url="https://api.infrai.cc/v1"`. `model:"auto"` routes to the best/cheapest live vendor; pin `"deepseek-chat"`/`"gpt-4o-mini"` when you need to.
- **Creator Audio Release Orchestrator:** Every response includes cost/vendor in the extra `infrai` field + `X-Infrai-*` headers; choose the cheapest model that does the job and keep an eye on `GET /v1/account/usage`.

**Creator Audio Release Orchestrator: Storage**
- **Creator Audio Release Orchestrator:** Create the bucket with the right ACL/region up front (`POST /v1/storage/bucket/create`); set CORS for browser uploads (`POST /v1/storage/bucket/set_cors`).
- **Creator Audio Release Orchestrator:** Presigned URLs expire. Use the shortest lifetime that still works. Persistent objects bill by GB·month, so set a TTL/lifecycle and clean up blobs you no longer need.