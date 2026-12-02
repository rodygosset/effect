# `effect/ui/ai` — draft public API

> Status: **draft for discussion**. Nothing here is implemented. Based on
> `effect@4.2.0` (`effect/ai`, `effect/ui`, `effect/ui/html`, `effect/ui/kit`).

The front-end half of the Effect AI SDK: what `@ai-sdk/react`'s `useChat`,
`useCompletion` and `useObject`, `UIMessage` and `ChatTransport` are to
the Vercel AI SDK, but in Effect UI's terms. There are no hooks. There are
Schemas, Commands, Subscriptions, Layers and headless components.

---

## 0. What exists today, and the gaps

Already in `effect@4.2.0`:

| Piece | Where | Relevance |
| --- | --- | --- |
| `Response.StreamPart(toolkit)` | `ai/Response.ts:427` | A Schema codec for every stream part. A JSON wire format almost for free (`error.error` is `unknown`). |
| `Prompt.fromResponseParts` | `ai/Prompt.ts:2240` | Folds start/delta/end runs into a `Prompt`. The reference algorithm for a client reducer. |
| `Chat.streamText({ maxSteps })` | `ai/Chat.ts:337` | Multi-step loop. It **stops** on a pending client tool call (`shouldContinue`, `:458`). |
| `Tool.make(…, { execution: "client", needsApproval })` | `ai/Tool.ts:1327` | Client tools and approvals already exist on the server (`tool-approval-request` part, `ToolApprovalResponsePart`). |
| `AgUi`, `AgUiServer` | `ai/AgUi*.ts` | An AG-UI **server** only. It drops approvals, files, sources and preliminary results. There is no client. |
| `Command.Service({ stream: true, mode: "switch" })` | `ui/Command.ts:1403` | One message per stream element. `Command.interrupt` cancels it, and `h.isRunning` tracks it. |
| Headless owners (`shares` / `receives` / `reads`) | `ui/Component.ts`, `ui/kit/Toast.ts:944` | `ToastProvider` is the template: an owner of a list that any descendant posts to. |
| `MarkdownParser.parseMarkdownLenient` | `ui/html/MarkdownParser.ts:270` | Documented for "a model's answer parsed repeatedly as it streams". |
| `Story.next(Cmd, element)` / `.end(Cmd)` | `ui/testing/Steps.ts` | Pure tests of stream Commands. |

What is missing, and what this draft adds:

1. **A UI message model.** A Schema-backed, accumulated, render-friendly
   message with tool-call state machines (the `UIMessage` equivalent).
2. **A shared wire contract** between the server route and the browser, typed
   by the app's `Toolkit`.
3. **A client transport service**: HTTP (NDJSON or SSE), RPC, AG-UI, and
   in-process.
4. **A headless `Conversation` owner**: the `useChat` equivalent.
5. **Client tool execution**, human-in-the-loop tool output, and approvals.
6. **Streaming render helpers**: Markdown, partial JSON, and autoscroll.
7. **`Completion` and `ObjectStream`**: the `useCompletion` and `useObject`
   equivalents.

---

## 1. Design principles

1. **Define once, derive both sides.** As with `HttpApi` and `RpcGroup`, one
   `ChatProtocol` value (toolkit, metadata, custom data parts, request
   context) types the server handler, the transport and the component. Tool
   params and results arrive in `view` already **decoded by the tool's
   Schema**, not as `unknown`.
2. **The Model is data, and it is a Schema.** Effect UI requires Schemas
   for its Model (history restore, devtools, `MessageLog`, SSR hydration). So
   `UiMessage` is a Schema, and the conversation state is plain data that can be
   rendered, restored, persisted and replayed.
3. **Layered API, use the layer you need**:
   - **L0, pure.** `UiMessage.apply(messages, part)` reduces parts into
     messages, and `UiMessage.toPrompt` converts back. No runtime at all.
   - **L1, Commands.** `ChatTransport.Send` is a `stream: true` Command, for
     apps that keep chat state in their own Model.
   - **L2, the headless owner.** `Conversation` owns the messages, status,
     tools and approvals. The app only draws markup.
4. **Services are swapped with Layers.** The transport, client tool handlers,
   the id generator and persistence are each a `Context.Service`. Tests and
   stories provide fakes. Nothing is a callback prop.
5. **Errors are typed values in the Model**, never thrown. `AiError` already
   has a Schema, so a provider's rate limit reaches `view` as
   `RateLimitError { retryAfter }`.
6. **Interop without lock-in.** The native wire format keeps everything the
   backend has (approvals, files, sources, preliminary results). An AG-UI
   transport is provided for third-party agents, with its losses documented.

---

## 2. Module map

```
effect/ai                      (shared by server and client, no DOM)
  UiMessage.ts                 the message model, reducer, toPrompt/fromPrompt
  ChatProtocol.ts              define-once contract: toolkit, data parts, metadata, context
  ChatServer.ts                server side: handler, HttpApi/Rpc layers, persistence hooks
  PartialJson.ts               incremental JSON parsing (for streamed tool params / objects)

effect/ui/ai                   (client, host-agnostic: html, native, opentui)
  ChatTransport.ts             transport service + Send stream Command
  ClientTools.ts               client-side tool handlers as a Layer
  Conversation.ts              headless owner: the useChat equivalent
  Completion.ts                useCompletion equivalent
  ObjectStream.ts              useObject equivalent

effect/ui/ai/html              (DOM-specific helpers)
  StreamingMarkdown.ts         block-memoized markdown for growing text
  ChatScroll.ts                stick-to-bottom autoscroll (Mount + Subscription)

effect/ui/ai/testing
  TestChatTransport.ts         scripted transport for TestHost / Scene
```

Why `UiMessage` and `ChatProtocol` live in `effect/ai`: the server needs them
too, to convert a request into a `Prompt`, to persist conversations, and to
stream custom data parts. Nothing in them touches the UI runtime.

---

## 3. `ChatProtocol`: the shared contract

```ts
// shared/chat.ts: imported by the server and by the browser bundle
import { Schema } from "effect"
import { Tool, Toolkit, ChatProtocol } from "effect/ai"

export const GetWeather = Tool.make("GetWeather", {
  description: "Current weather for a city",
  parameters: { city: Schema.String },
  success: Schema.Struct({ tempC: Schema.Number, sky: Schema.String })
})

// Runs in the browser. The server stops and waits for its result.
export const GetLocation = Tool.make("GetLocation", {
  execution: "client",
  success: Schema.Struct({ lat: Schema.Number, lon: Schema.Number })
})

// A client tool with no handler. The *user* answers it in the UI.
export const AskConfirmation = Tool.make("AskConfirmation", {
  execution: "client",
  parameters: { question: Schema.String },
  success: Schema.Struct({ confirmed: Schema.Boolean })
})

// A server tool that needs the user's approval before it runs.
export const DeleteFile = Tool.make("DeleteFile", {
  parameters: { path: Schema.String },
  success: Schema.Void,
  needsApproval: true
})

export const Tools = Toolkit.make(GetWeather, GetLocation, AskConfirmation, DeleteFile)

export class SupportChat extends ChatProtocol.Service<SupportChat>()("SupportChat", {
  toolkit: Tools,
  // Typed custom parts the server streams beside the model's output
  // (AI SDK's `data-*` parts). The key is the part's name.
  data: {
    Progress: Schema.Struct({ step: Schema.String, pct: Schema.Number }),
    Citation: Schema.Struct({ url: Schema.String, title: Schema.String })
  },
  // Per-message metadata the server attaches (usage, model id, timestamps)
  metadata: Schema.Struct({
    model: Schema.optional(Schema.String),
    usage: Schema.optional(Schema.Number)
  }),
  // Extra per-request input the client sends (AI SDK's `body`)
  context: Schema.Struct({
    model: Schema.Literals(["fast", "smart"])
  })
}) {}
```

`ChatProtocol.Service` derives the following:

```ts
SupportChat.Message            // UiMessage.Schema for this protocol (typed tool/data parts)
SupportChat.Request            // Schema of a request: see below
SupportChat.Chunk              // Schema codec of a wire chunk (StreamPart ∪ data ∪ metadata ∪ lifecycle)
SupportChat.Rpcs               // RpcGroup with one streaming Rpc, "SupportChat/Send"
SupportChat.endpoint(path)     // HttpApiEndpoint POST with StreamSse/StreamNdjson success
```

### The request

```ts
interface Request<P> {
  readonly chatId: string
  readonly trigger: "submit" | "regenerate" | "continue" // continue = after tool output or approval
  readonly messageId: string | undefined                  // the message regenerate replaces
  readonly messages: ReadonlyArray<UiMessage<P>>         // the whole thread (stateless servers)
  readonly context: Context<P>                             // typed by the protocol
}
```

Sending the whole thread is the default, because it keeps servers stateless
(as `AgUiServer` already is). `ChatServer.persisted` (§5) switches it to
"only the new message", with the history loaded on the server from
`Chat.Persistence`.

### The wire chunk

The wire chunk is `Response.StreamPart(toolkit)`, plus four lifecycle and app
parts that `Response` has no use for:

```ts
type Chunk<P> =
  | Response.StreamPart<Tools<P>>                       // reused as is (approvals, files, sources…)
  | { type: "message-start"; messageId: string; metadata?: Metadata<P> }
  | { type: "message-metadata"; metadata: Metadata<P> }
  | { type: "data"; name: keyof Data<P>; id?: string; value: …; transient?: boolean }
  | { type: "abort" }
```

`error` parts are sanitized on the server into an encodable `AiError`, or into
a generic `ChatProtocol.ServerError`. This fixes the one non-JSON-safe field.

---

## 4. `UiMessage`: the message model (`effect/ai/UiMessage.ts`)

```ts
interface UiMessage<P = ChatProtocol.Any> {
  readonly id: string
  readonly role: "user" | "assistant" | "system"
  readonly parts: ReadonlyArray<Part<P>>
  readonly metadata: Option.Option<Metadata<P>>
}

type Part<P> =
  | TextPart        // { _tag: "Text", id, text, state: "streaming" | "done", metadata }
  | ReasoningPart   // { _tag: "Reasoning", id, text, state, metadata }
  | FilePart        // { _tag: "File", mediaType, url | data, fileName? }
  | SourcePart      // { _tag: "Source", source: UrlSource | DocumentSource }
  | StepPart        // { _tag: "Step" }: a boundary between model rounds
  | ToolPart<P>     // one per tool name, discriminated on `name`, see below
  | DataPart<P>     // { _tag: "Data", name, id?, value }, one per protocol `data` key
```

### Tool parts are state machines

The tool part is the main design object, because tool-call UIs need it most:

```ts
type ToolPart<P, Name extends ToolName<P> = ToolName<P>> = {
  readonly _tag: "Tool"
  readonly name: Name
  readonly id: string                              // the tool call id
  readonly providerExecuted: boolean
  readonly execution: "server" | "client"
} & (
  | { readonly state: "InputStreaming"; readonly partialInput: Option<DeepPartial<Params<P, Name>>> }
  | { readonly state: "InputAvailable"; readonly input: Params<P, Name> }
  | { readonly state: "ApprovalRequested"; readonly input: Params<P, Name>; readonly approvalId: string }
  | { readonly state: "ApprovalResponded"; readonly input: Params<P, Name>; readonly approval: Approval }
  | { readonly state: "OutputPreliminary"; readonly input: Params<P, Name>; readonly output: Success<P, Name> }
  | { readonly state: "OutputAvailable"; readonly input: Params<P, Name>; readonly output: Success<P, Name> }
  | { readonly state: "OutputError"; readonly input: Params<P, Name>; readonly error: Failure<P, Name> | AiError | Tool.ExecutionFailure }
  | { readonly state: "OutputDenied"; readonly input: Params<P, Name>; readonly reason: Option<string> }
)
```

- `partialInput` comes from `tool-params-delta` through `PartialJson.parse`.
  It is shaped like the params, with everything optional, and is **not**
  validated.
- `input`, `output` and `error` are **decoded** with the tool's Schemas. A
  decode failure becomes `OutputError` with a `ToolParameterValidationError` or
  an `InvalidToolResultError`, so `view` never sees `unknown`.
- `OutputPreliminary` comes from `HandlerContext.preliminary`. Tool progress
  is supported end to end.

Matching follows the usual `UiSchema` style:

```ts
UiMessage.matchPart(part, { Text, Reasoning, File, Source, Step, Tool, Data, orElse })
UiMessage.matchTool(part, {
  GetWeather: (p) => …,          // p: ToolPart<SupportChat, "GetWeather">
  AskConfirmation: (p) => …,
  orElse: () => null
})
UiMessage.isTool(part, "GetWeather")   // refinement
```

### Schemas and pure functions

```ts
// Schemas
UiMessage.Schema(protocol)                 // Schema.Codec<UiMessage<P>, UiMessageEncoded<P>>
UiMessage.Any                              // untyped: tools with unknown params/results

// Constructors
UiMessage.user(text: string, options?: { files?: ReadonlyArray<FileInput>; metadata? }): Effect<UiMessage, never, IdGenerator>
UiMessage.make(fields)                     // plain

// L0 reducer: the core of the client, and pure
UiMessage.apply: {
  (chunk: Chunk<P>): (messages: ReadonlyArray<UiMessage<P>>) => ReadonlyArray<UiMessage<P>>
  (messages: ReadonlyArray<UiMessage<P>>, chunk: Chunk<P>): ReadonlyArray<UiMessage<P>>
}
UiMessage.applyAll(messages, chunks: Iterable<Chunk<P>>)

// Conversions with effect/ai
UiMessage.toPrompt(messages, options?: { includeReasoning?: boolean; data?: (part) => Prompt.Part | undefined }): Prompt.Prompt
UiMessage.fromPrompt(prompt): ReadonlyArray<UiMessage>          // for loading `Chat.history`
UiMessage.toResponseParts(message): ReadonlyArray<Response.AnyPart>

// Queries over a thread
UiMessage.lastAssistant(messages): Option<UiMessage<P>>
UiMessage.pendingTools(messages): ReadonlyArray<ToolPart<P>>     // client tools with InputAvailable
UiMessage.pendingApprovals(messages): ReadonlyArray<ToolPart<P>> // ApprovalRequested
UiMessage.isComplete(message): boolean                           // every tool part has a final state
UiMessage.text(message): string                                  // concatenated text parts
```

`apply` mirrors `Prompt.fromResponseParts` and should share its tests. It
also keys every streaming part by id, so a late `text-delta` for a part that
has already ended is a no-op rather than an error. It is total: an unknown
chunk returns the same array, and the result is `===` when nothing changed,
which `h.lazy` relies on.

---

## 5. `ChatServer` (`effect/ai/ChatServer.ts`)

Server-side, but drafted here because it fixes the contract the client
consumes.

```ts
// The handler gets the decoded request, and gives a stream of chunks.
export const handler: <P extends ChatProtocol.Any, E, R>(
  protocol: P,
  run: (request: Request<P>, writer: Writer<P>) => Stream.Stream<Response.StreamPart<Tools<P>>, E, R>
) => Handler<P, E, R>

// Writer: app parts beside the model's output (AI SDK's createUIMessageStream writer)
interface Writer<P> {
  readonly data: <K extends keyof Data<P>>(name: K, value: Data<P>[K], options?: { id?: string; transient?: boolean }) => Effect<void>
  readonly metadata: (metadata: Metadata<P>) => Effect<void>
}

// The 90% case: a Chat with the protocol's toolkit, client tools left pending
export const fromChat: <P extends ChatProtocol.Any>(protocol: P, options: {
  readonly system?: string | ((request: Request<P>) => string)
  readonly maxSteps?: number
  readonly onFinish?: (messages: ReadonlyArray<UiMessage<P>>, request: Request<P>) => Effect<void>
}) => Handler<P, AiError, LanguageModel | Toolkit.HandlersFor<Tools<P>>>

// Hosting
export const layerHttp: <P>(protocol: P, options: { path: HttpRouter.PathInput; handler: Handler<P, E, R>; format?: "sse" | "ndjson" }) => Layer<never, never, HttpRouter | R>
export const layerRpc: <P>(protocol: P, handler: Handler<P, E, R>) => Layer<Rpc.ToHandler<P["Rpcs"]>, never, R>

// Stateful variant: the request carries only the new message, history in Chat.Persistence
export const persisted: <P>(protocol: P, options: { storeId: string; … }) => Handler<P, …, Chat.Persistence | …>

// Resumable streams: a reload re-attaches to an in-flight generation
export const resumable: <P, E, R>(handler: Handler<P, E, R>, options: { store: ResumableStore }) => Handler<P, E, R | ResumableStore>
```

`fromChat` uses `Toolkit.merge` with `Tool.dynamic(…, { execution: "client" })`
in the same way `AgUiServer.agent` does. `Chat.streamText` already stops at a
pending client tool, so the browser answers it and sends `trigger: "continue"`.

---

## 6. `ChatTransport` (`effect/ui/ai/ChatTransport.ts`)

The only thing the client knows about the network.

```ts
export class ChatTransport extends Context.Service<ChatTransport, {
  readonly send: (request: Request.Any) => Stream.Stream<Chunk.Any, ChatTransportError>
  readonly reconnect: (chatId: string) => Stream.Stream<Chunk.Any, ChatTransportError> // resumable streams
}>()("effect/ui/ai/ChatTransport") {}

export class ChatTransportError extends Schema.TaggedError<ChatTransportError>()("ChatTransportError", {
  reason: Schema.Union([AiError.AiError, NetworkFailure, ProtocolMismatch, ServerError])
}) {}

// Layers (each typed by the protocol, so the chunks are decoded with the toolkit's Schemas)
ChatTransport.layerHttp(protocol, { url: string; headers?: Effect<Headers>; format?: "sse" | "ndjson" })
  // Layer<ChatTransport, never, HttpClient>
ChatTransport.layerRpc(protocol)                        // Layer<ChatTransport, never, RpcClient.Protocol>
ChatTransport.layerLocal(protocol, handler)            // in-process: Electron, native, dev, tests
ChatTransport.layerAgUi(protocol, { url })             // interop: no approvals/files/sources (documented)

// Chunk batching, so a token stream doesn't cost one `update` per token
ChatTransport.withBatching(options: { window: "frame" | Duration.Input }): (self: Layer<ChatTransport>) => Layer<ChatTransport>
```

### L1: the stream Command

For apps that want to keep the state in their own Model:

```ts
export class Send extends Command.Service<Send>()("ai/ChatTransport/Send", {
  args: { request: Request.Any },
  success: Received,        // { _tag: "Received", chunks: NonEmptyArray<Chunk> }, batched
  error: ChatTransportError,
  stream: true,
  mode: "switch",
  group: ["request.chatId"]  // one generation per chat; a new one interrupts the old
}) {}

// In the app's own update:
Submitted: ($, { text }) =>
  $.evolve({ messages: (ms) => [...ms, userMessage] })
   .run(ChatTransport.Send.make({ request }).pipe(Command.match({
     onSuccess: ({ chunks }) => Msg.ReceivedChunks({ chunks }),
     onFailure: (error) => Msg.FailedSend({ error })
   }))),
ReceivedChunks: ($, { chunks }) => $.evolve({ messages: UiMessage.applyAll(chunks) }),
ClickedStop: ($) => $.run(Command.interrupt(ChatTransport.Send, { request: { chatId } }))
```

This is all FoldKit-style apps need. `Conversation` (§7) packages this
pattern, the tool loop and the status logic.

---

## 7. `Conversation`: the `useChat` equivalent (`effect/ui/ai/Conversation.ts`)

A **headless owner component** in the style of `ToastProvider`:

- It owns the messages and the generation, and draws nothing. The consumer
  draws every element through `parts`.
- Any descendant reads it (`reads: { chat: SupportConversation }`) and posts
  to it (`$.send(SupportConversation, …)`), so a composer, a sidebar or a tool
  card deep in the tree needs no prop drilling.

### Defining one for a protocol

```ts
import { Conversation } from "effect/ui/ai"

export const SupportConversation = Conversation.make(SupportChat, {
  // Optional; these are the defaults
  continueWhen: Conversation.toolsResolved,     // auto-send after client tools/approvals settle
  maxContinuations: 8,                          // guards against client-side loops
  batching: "frame"                             // see ChatTransport.withBatching
})
```

`Conversation.make` returns an ordinary Effect UI `Component` (from
`Html.component`, or the host-agnostic `Component.define`) with:

```ts
// Props
{
  readonly id: string                                     // chatId; changing it switches threads
  readonly initialMessages?: ReadonlyArray<UiMessage<P>>  // or use the `history` query below
  readonly context: Context<P>                            // sent with every request (typed)
}

// Model (Schema; restored from history.state minus any in-flight run)
{
  readonly messages: ReadonlyArray<UiMessage<P>>
  readonly status: "Ready" | "Submitted" | "Streaming" | "AwaitingTools" | "Error"
  readonly error: Option<ConversationError>
  readonly continuations: number
}
```

### Messages it receives (sent with `$.send` from anywhere below)

```ts
Conversation.RequestedSend({ text, files?, metadata? })          // also accepts { message: UiMessage }
Conversation.RequestedStop()
Conversation.RequestedRegenerate({ messageId? })                  // default: the last assistant message
Conversation.RequestedToolOutput({ id, output })                  // typed per tool via `SupportConversation.toolOutput`
Conversation.RequestedToolError({ id, error })
Conversation.RequestedApproval({ approvalId, approved, reason? })
Conversation.RequestedSetMessages({ messages })                   // edit or truncate history
Conversation.RequestedClearError()
Conversation.RequestedResume()                                    // reattach to a resumable stream
```

Typed helpers, so a tool's output is checked against its `success` Schema at
the send site:

```ts
SupportConversation.toolOutput("AskConfirmation", { id, output: { confirmed: true } })
//                               ^ name narrows `output` to the tool's Success type
```

### Events it emits (`onEmit` on the parent)

```ts
Finished({ message, reason: Response.FinishReason, usage: Option<Response.Usage> })
Failed({ error: ConversationError })
Stopped({ message: Option<UiMessage<P>> })
DataReceived({ name, value })      // transient data parts that are not stored in messages
```

### What it shares (`h.reads.chat` in readers)

```ts
{
  messages, status, error,
  isBusy: boolean,                      // Submitted | Streaming
  pendingTools: ReadonlyArray<ToolPart<P>>,
  pendingApprovals: ReadonlyArray<ToolPart<P>>
}
```

### Parts (the headless anatomy)

| Part | Element | Behaviour it adds |
| --- | --- | --- |
| `root` | any | `aria-busy`, `data-status` |
| `log` | `<div>` / `<ol>` | `role="log"`, `aria-live="polite"`, `aria-relevant="additions"`, stick-to-bottom scroll (§9) |
| `message` | any | `{ element, message }`: key = id, `data-role`, `data-streaming` |
| `form` | `<form>` | submit sends `RequestedSend` with the composer's text, then clears it |
| `input` | `<textarea>` / `<input>` | controlled draft (owned by the Conversation), Enter submits, Shift+Enter newline, IME-safe |
| `submit` | `<button>` | disabled while busy or empty, `type="submit"` |
| `stop` | `<button>` | visible while busy, sends `RequestedStop` |
| `regenerate` | `<button>` | `{ element, message? }` |
| `approve` / `deny` | `<button>` | `{ element, part }` for an `ApprovalRequested` tool part |
| `attachments` | `<input type=file>` | uses `HtmlFiles`; adds `File` parts to the draft |

### Behaviour

- **Send.** The user message is appended **optimistically**. A
  `ChatTransport.Send` run (group `chatId`, mode `switch`) starts. Status goes
  `Submitted`, then `Streaming` on the first chunk, then `Ready`.
- **Stop.** `Command.interrupt(Send, { chatId })`. Partial text stays and is
  marked `done`. Tool calls still streaming become `OutputError` with
  `execution-interrupted`, the same as the server does.
- **Client tools.** On `tool-call` for a tool with `execution: "client"`:
  - If `ClientTools` (§8) has a handler, a Command runs it, and the result
    arrives as `RequestedToolOutput`.
  - Otherwise the part stays `InputAvailable`. The status becomes
    `AwaitingTools`, and the app's view renders UI that answers it.
- **Approvals.** `ApprovalRequested` parts wait for `RequestedApproval`.
- **Continue.** When `continueWhen(messages)` holds (by default, every tool
  part of the last assistant message is final and no approval is pending), it
  sends `trigger: "continue"`. `maxContinuations` caps the loop, and reaching
  it gives `Failed({ error: ContinuationLimit })`.
- **Errors.** A transport failure sets `status: "Error"` and fills `error`.
  Messages are kept. `RequestedRegenerate` or `RequestedSend` retries. A
  `RateLimitError`'s `retryAfter` is in the error for the view to use.
- **Restore.** `restore: (model) => ({ ...model, status: model.status === "Error" ? "Error" : "Ready" })`.
  As `test/ui/fixtures/users.ts` notes, a run ends with its instance, so a
  `Streaming` flag restored from `history.state` would come back stuck.
- **Switching threads.** A new `id` prop interrupts the run, resets the
  Model, and loads `initialMessages` or the history query.

### Loading history from the server

There are two options, and they compose:

```ts
// a) A Query, so cached, revalidated and SSR-able, like any other read
class GetThread extends Query.Service<GetThread>()("chat/GetThread", {
  args: { id: Schema.String },
  success: Schema.Array(SupportChat.Message),
  staleTime: "1 minute"
}) {}

export const SupportConversation = Conversation.make(SupportChat, { history: GetThread })

// b) or initialMessages as props, for apps that already hold them
```

### Full example: an HTML chat page

```ts
import { Effect, Layer, Option, Schema } from "effect"
import { FetchHttpClient } from "effect/http"
import { Component, UiSchema } from "effect/ui"
import { Html, BrowserHost } from "effect/ui/html"
import { Conversation, ChatTransport, ClientTools } from "effect/ui/ai"
import { StreamingMarkdown } from "effect/ui/ai/html"
import { UiMessage } from "effect/ai"
import { SupportChat } from "../shared/chat.ts"
import { Geolocation } from "./geolocation.ts" // app service

const SupportConversation = Conversation.make(SupportChat)

const viewMessage = (h: Html.Helper<never>, message: UiMessage<SupportChat>) =>
  h.div(
    ...message.parts.map((part) => UiMessage.matchPart(part, {
      Text: (p) => StreamingMarkdown.view(h, p),        // block-memoized, re-parses only the tail
      Reasoning: (p) => h.details(h.summary("Thinking"), h.p(p.text)),
      Source: (p) => h.a.attr("href", p.source.url).children(p.source.title),
      Data: (p) => p.name === "Progress" ? h.progress.attr("value", p.value.pct) : null,
      Tool: (p) => UiMessage.matchTool(p, {
        GetWeather: (t) => t.state === "OutputAvailable"
          ? h.p(`${t.output.tempC}°C, ${t.output.sky}`)
          : h.p(`Checking the weather in ${t.state === "InputStreaming" ? "…" : t.input.city}`),
        AskConfirmation: (t) => t.state === "InputAvailable" ? ConfirmCard(h, { key: t.id, props: { id: t.id, question: t.input.question } }) : null,
        DeleteFile: (t) => t.state === "ApprovalRequested" ? ApprovalCard(h, { key: t.id, props: { part: t } }) : null,
        orElse: () => null
      }),
      orElse: () => null
    }))
  )

export const ChatPage = Html.component({
  name: "ChatPage",
  props: Schema.Struct({ chatId: Schema.String }),
  model: Schema.Struct({ model: Schema.Literals(["fast", "smart"]) }),
  message: Schema.Never
}).make({
  init: () => ({ model: "fast" as const }),
  update: ($) => $.model,
  view: (h, model) =>
    SupportConversation(h, {
      key: h.props.chatId,
      props: { id: h.props.chatId, context: { model: model.model } },
      onEmit: { Failed: () => undefined, Finished: () => undefined },
      view: (chat) =>
        chat.root(h.main).children(
          chat.log(h.ol).children(
            chat.messages.map((m) => chat.message({ element: h.li, message: m }).children(h.lazy((message) => viewMessage(h, message), m)))
          ),
          chat.error.pipe(Option.match({
            onNone: () => null,
            onSome: (e) => h.p.attr("role", "alert").children(Conversation.describeError(e))
          })),
          chat.form(h.form).children(
            chat.input(h.textarea).attr("aria-label", "Message"),
            chat.isBusy ? chat.stop(h.button).children("Stop") : chat.submit(h.button).children("Send")
          )
        )
    })
})

// A deep descendant answers a client tool. No props are threaded through.
const ConfirmCard = Html.component({
  name: "ConfirmCard",
  props: Schema.Struct({ id: Schema.String, question: Schema.String }),
  model: Schema.Struct({}),
  message: UiSchema.TaggedEnum({ Answered: { confirmed: Schema.Boolean } })
}).make({
  init: () => ({}),
  update: ($, { confirmed }) =>
    $.send(SupportConversation, SupportConversation.toolOutput("AskConfirmation", { id: $.props.id, output: { confirmed } })),
  view: (h) => h.div(h.p(h.props.question), /* Yes / No buttons */)
})

// Wiring: the only place the network appears
const AppLive = Layer.mergeAll(
  ChatTransport.layerHttp(SupportChat, { url: "/api/chat" }).pipe(ChatTransport.withBatching({ window: "frame" })),
  ClientTools.layer(SupportChat, {
    GetLocation: () => Geolocation.current.pipe(Effect.map(({ coords }) => ({ lat: coords.latitude, lon: coords.longitude })))
  })
).pipe(Layer.provide(FetchHttpClient.layer))

Effect.runFork(Layer.launch(BrowserHost.mount(Component.provide(ChatPage, AppLive), { chatId: "c1" }, document.getElementById("app")!)))
```

---

## 8. `ClientTools` (`effect/ui/ai/ClientTools.ts`)

Client tools are handled with Effects, provided as a Layer, and typed by the
protocol. The API mirrors `Toolkit.toLayer` on the server:

```ts
export const layer: <P extends ChatProtocol.Any, const H extends Partial<ClientHandlers<P>>>(
  protocol: P,
  handlers: H
) => Layer<ClientTools<P>, never, HandlerServices<H>>

type ClientHandlers<P> = {
  readonly [Name in ClientToolName<P>]: (
    input: Params<P, Name>,
    context: { readonly toolCallId: string; readonly preliminary: (output: Success<P, Name>) => Effect<void> }
  ) => Effect<Success<P, Name>, Failure<P, Name>, any>
}
```

- **`Partial`** lets a tool with no handler wait for the UI, as
  `AskConfirmation` does above. This is the same mechanism as human-in-the-loop.
- Handler runs are Commands in group `toolCallId`. They are interrupted by
  `RequestedStop`, and show in `MessageLog` and devtools like any other
  Command.
- If a server tool name is listed, the code doesn't compile. If a handler is
  missing, the tool falls back to the UI.

---

## 9. Streaming rendering helpers (`effect/ui/ai/html`)

### `StreamingMarkdown`

Re-parsing the whole message for every chunk is O(n²) over a long answer.
`StreamingMarkdown` splits the text at the last **closed** top-level block
boundary. It parses and memoizes (`h.lazy`) the closed prefix once, and
re-parses only the open tail with `parseMarkdownLenient`. Unclosed code fences
and emphasis in the tail render as text until they close.

```ts
StreamingMarkdown.view(h, part: TextPart | ReasoningPart, options?: Markdown.ViewOptions): View.Node
StreamingMarkdown.parse(text: string, previous?: Parsed): Parsed   // pure, for tests and other hosts
```

### `ChatScroll`

```ts
// "Stick to bottom unless the user scrolled up"; a Mount on the log element
chat.log(h.ol).onMount(ChatScroll.stickToBottom({ threshold: 48 }))
ChatScroll.scrollToBottom(ref)   // a Command, for a "jump to latest" button
```

### `PartialJson` (`effect/ai/PartialJson.ts`)

```ts
PartialJson.parse(text: string): Option<unknown>               // repairs truncated JSON
PartialJson.decode(schema)(text): Option<DeepPartial<A>>      // best-effort, no validation
```

It is used by the `InputStreaming` tool state and by `ObjectStream`.

---

## 10. `Completion` and `ObjectStream`

These are smaller siblings with the same shape: a protocol value, a headless
owner and a stream Command.

```ts
// useCompletion: one prompt, one text, no history
const Summarize = Completion.make("Summarize", { context: Schema.Struct({ length: Schema.Number }) })
Completion.RequestedComplete({ prompt }) / RequestedStop()
// shares: { text, status, error }; server: ChatServer.completion(protocol, …)

// useObject: a typed object streamed as partial JSON
const Recipe = Schema.Struct({ title: Schema.String, steps: Schema.Array(Schema.String) })
const RecipeStream = ObjectStream.make("Recipe", { schema: Recipe, input: Schema.Struct({ dish: Schema.String }) })
// Model: { partial: Option<DeepPartial<Recipe>>, object: Option<Recipe>, status, error }
// `object` is set only once the final value decodes against the Schema.
// Server: ObjectStream.handler(RecipeStream, ({ dish }) => LanguageModel.streamObject(...))
```

---

## 11. Testing

Testing is a major reason to build this on Effect UI.

```ts
// Pure: the reducer, no runtime
assert.deepStrictEqual(UiMessage.applyAll([], fixtureChunks), expected)

// Story: the update logic, with the stream Command stepped by hand
const s = yield* Story.make(SupportConversation, { id: "c1", context: { model: "fast" } })
s.send(Conversation.RequestedSend({ text: "hi" }))
  .expectHas(ChatTransport.Send)
  .next(ChatTransport.Send, received([{ type: "text-start", id: "t" }, { type: "text-delta", id: "t", delta: "Hel" }]))
assert.strictEqual(s.model.status, "Streaming")
s.end(ChatTransport.Send)
assert.strictEqual(s.model.status, "Ready")

// Scene/TestHost: full runtime with a scripted transport
TestChatTransport.layer(SupportChat, {
  script: (request) => request.trigger === "submit"
    ? TestChatTransport.text("Hello!", { chunkSize: 2, delay: "10 millis" })
    : TestChatTransport.toolCall("GetWeather", { city: "Paris" })
})
```

`ChatTransport.layerLocal(protocol, ChatServer.fromChat(…))` with a fake
`LanguageModel` gives a full-stack test in one process, with no HTTP.

---

## 12. Vercel AI SDK to `effect/ui/ai`

| AI SDK (`@ai-sdk/react` v5) | Here |
| --- | --- |
| `useChat({ id, transport, messages })` | `Conversation.make(protocol)` + props `{ id, initialMessages, context }` |
| `sendMessage({ text, files })` | `$.send(Conv, RequestedSend({ text, files }))` or the `form` / `input` parts |
| `stop()` / `regenerate()` / `resumeStream()` | `RequestedStop` / `RequestedRegenerate` / `RequestedResume` |
| `status: "submitted" \| "streaming" \| "ready" \| "error"` | `status`, plus `AwaitingTools` |
| `addToolResult({ tool, toolCallId, output })` | `Conv.toolOutput(name, { id, output })`, typed |
| `addToolApprovalResponse` | `RequestedApproval({ approvalId, approved, reason })` |
| `onToolCall` | `ClientTools.layer(protocol, handlers)` |
| `sendAutomaticallyWhen` | `continueWhen` (default `Conversation.toolsResolved`) plus `maxContinuations` |
| `onFinish` / `onError` / `onData` | Events `Finished` / `Failed` / `DataReceived` |
| `experimental_throttle` | `ChatTransport.withBatching({ window })` |
| `UIMessage<METADATA, DATA, TOOLS>` | `UiMessage<P>`, typed by one `ChatProtocol` |
| `tool-${name}` part with `state` | `Tool` part, `name` + `state` tagged, decoded by Schema |
| `DefaultChatTransport` / custom `ChatTransport` | `ChatTransport` service; `layerHttp` / `layerRpc` / `layerLocal` / `layerAgUi` |
| `createUIMessageStream` + `writer.write` | `ChatServer.handler(protocol, (req, writer) => …)` |
| `convertToModelMessages` | `UiMessage.toPrompt` |
| `useCompletion` / `useObject` | `Completion` / `ObjectStream` |
| Shared `Chat` instance across components | `shares` + `reads` + `$.send` on the owner |

Differences in kind, not only in name:

- **The state is a Schema-encoded Model.** It survives back and forward
  navigation, it SSR-hydrates, it replays in devtools, and you can
  property-test it with `Story.check`.
- **Tool I/O is decoded on the client** with the same Schemas the server
  uses, so the view works on real types, and on branded types and dates.
- **Cancellation is structural.** Unmounting the conversation or switching
  `id` interrupts the generation fiber, and the server sees the interrupt
  through the transport. There is no `AbortController` plumbing.
- **Everything is swappable with a Layer.** The transport, client tools,
  history and ids can be faked in stories without mocking `fetch`.

---

## 13. Open questions

1. **`UiMessage` home.** This draft puts it in `effect/ai`, which suits server
   persistence. The alternative is `effect/ui/ai`, with the server depending
   on it.
2. **Whole thread or deltas in the request.** Default whole thread
   (stateless, `AgUiServer` precedent). Is `persisted` enough, or should
   deltas be the default?
3. **One `Tool` part tag, or a tag per tool** (`"Tool/GetWeather"`). One tag
   plus `name` keeps `matchPart` small. A tag per tool makes `UiSchema.match`
   exhaustive over tools with no `orElse`.
4. **Batching default.** `"frame"` matches `HtmlScheduler`. Native and
   OpenTUI hosts may want a `Duration` instead. Should batching belong to the
   transport or to `Conversation`?
5. **Should AG-UI be the native wire format?** It is a standard, but today it
   loses approvals, files, sources and preliminary results. One option is to
   extend `AgUi.fromStreamParts` with `CUSTOM` events for them, and make
   `layerAgUi` lossless against Effect servers.
6. **The draft composer state.** It sits in the Conversation, so the `input`
   part can be controlled and cleared on send. Some apps want it outside, for
   per-thread drafts. A `draft: "owned" | "external"` option may cover both.
7. **Multi-agent and subagents.** `AgUiSchema` has `SUBAGENT_*` events, and
   `UiMessage` could add a `Subagent` part grouping nested parts. This is
   deferred.
8. **Stability tags.** Ship as `@stability unstable` next to `effect/ui`, with
   `ChatProtocol` and the wire format versioned (`protocolVersion`) from day
   one.
