# Walkthrough: a minimal AI chat app with `effect/ui/ai`

> This uses the **draft** API from [`ui-ai.md`](./ui-ai.md). None of it is
> implemented yet. Every snippet is written from the point of view of an app
> author using the public API.

We build a chat page where:

- the user types a message and sees the assistant's answer stream in as
  Markdown;
- the model can call one **server tool** (`GetWeather`), and the page shows
  the call while it runs and the result when it lands;
- the user can **stop** a generation;
- (in part 2) the model can call one **browser tool** (`GetLocation`) and one
  tool that needs the user's **approval** (`BookTable`).

The files:

```
src/
  shared/chat.ts        the contract, imported by both sides
  server/main.ts        ~20 lines, for completeness
  client/Message.ts     how one message is drawn
  client/ChatPage.ts    the page
  client/main.ts        wiring and mount
  client/ChatPage.test.ts
```

---

## Step 1: the shared contract

Everything starts with one value that both the server and the browser import.
It holds the tools and anything else that crosses the wire. Its types reach
every later step, so nothing on the client is `unknown`.

```ts
// src/shared/chat.ts
import { Schema } from "effect"
import { ChatProtocol, Tool, Toolkit } from "effect/ai"

export const GetWeather = Tool.make("GetWeather", {
  description: "Get the current weather for a city",
  parameters: { city: Schema.String },
  success: Schema.Struct({ tempC: Schema.Number, sky: Schema.String })
})

export const Tools = Toolkit.make(GetWeather)

export class AppChat extends ChatProtocol.Service<AppChat>()("AppChat", {
  toolkit: Tools
}) {}
```

`AppChat` is the protocol. From it we get `AppChat.Message`, the Schema of a
message in this chat, with `GetWeather`'s params and result typed. We also get
the request and chunk codecs, which the transport and the server use and which
we never touch.

---

## Step 2: the server (briefly)

This guide is about the front end, but the browser needs something to talk to.
`ChatServer.fromChat` is the common case: an `effect/ai` `Chat` with the
protocol's toolkit, streamed back in the protocol's format.

```ts
// src/server/main.ts
import { Effect, Layer } from "effect"
import { ChatServer } from "effect/ai"
import { HttpRouter } from "effect/http"
import { AppChat, Tools } from "../shared/chat.ts"

const ToolsLive = Tools.toLayer({
  GetWeather: ({ city }) => Effect.succeed({ tempC: 21, sky: `Sunny in ${city}` })
})

const ChatRoute = ChatServer.layerHttp(AppChat, {
  path: "/api/chat",
  handler: ChatServer.fromChat(AppChat, {
    system: "You are a helpful assistant. Be brief.",
    maxSteps: 5
  })
})

HttpRouter.serve(ChatRoute).pipe(
  Layer.provide([ToolsLive, LanguageModelLive /* your provider, e.g. @effect/ai-anthropic */]),
  Layer.provide(NodeHttpServer.layer(createServer, { port: 3000 })),
  Layer.launch,
  NodeRuntime.runMain
)
```

The rest of this guide is front end only.

---

## Step 3: define the conversation

`Conversation.make` turns the protocol into a component. That component owns
the whole chat: the messages, the status, the running generation and the
composer's draft. It draws nothing itself, and we give it the markup in
step 5.

```ts
// src/client/ChatPage.ts
import { Conversation } from "effect/ui/ai"
import { AppChat } from "../shared/chat.ts"

export const AppConversation = Conversation.make(AppChat)
```

That's the whole definition. Its props are:

```ts
{ id: string; initialMessages?: ReadonlyArray<AppChat.Message>; context: {} }
```

What its view callback gets, named `chat` below:

```ts
chat.messages        // ReadonlyArray<UiMessage<AppChat>>
chat.status          // "Ready" | "Submitted" | "Streaming" | "AwaitingTools" | "Error"
chat.isBusy          // Submitted or Streaming
chat.error           // Option<ConversationError>
chat.root / chat.log / chat.message / chat.form / chat.input / chat.submit / chat.stop
                     // parts: each takes your element and returns it, ready to chain
```

---

## Step 4: draw one message

A message is a list of **parts**. In this app we care about three kinds: text
(streamed Markdown), tool calls, and step boundaries.

```ts
// src/client/Message.ts
import { UiMessage } from "effect/ai"
import type { Html } from "effect/ui/html"
import { StreamingMarkdown } from "effect/ui/ai/html"
import type { AppChat } from "../shared/chat.ts"

export const viewMessage = <M>(h: Html.H<M>, message: UiMessage<AppChat>) =>
  h.div.class("bubble").children(
    ...message.parts.map((part) =>
      UiMessage.matchPart(part, {
        // Re-parses only the unfinished tail while the text streams
        Text: (text) => StreamingMarkdown.view(h, text),

        Tool: (tool) =>
          UiMessage.matchTool(tool, {
            GetWeather: (call) => viewWeather(h, call)
          }),

        orElse: () => null
      })
    )
  )
```

`matchTool` is exhaustive over the protocol's tools. Add a tool to `Tools` and
this line stops compiling until you handle it.

A tool call moves through states as the stream arrives. Each state carries
only what is known at that point, already decoded:

```ts
const viewWeather = <M>(h: Html.H<M>, call: UiMessage.ToolPart<AppChat, "GetWeather">) => {
  switch (call.state) {
    case "InputStreaming":
      // The model is still writing the arguments. partialInput is a best-effort DeepPartial.
      return h.p.class("tool").children(`Looking up the weather…`)
    case "InputAvailable":
      return h.p.class("tool").children(`Checking the weather in ${call.input.city}…`)
    case "OutputAvailable":
      // call.output: { tempC: number; sky: string }, decoded with GetWeather's success Schema
      return h.p.class("tool done").children(`${call.input.city}: ${call.output.tempC}°C, ${call.output.sky}`)
    case "OutputError":
      return h.p.class("tool error").children(`Couldn't get the weather.`)
    default:
      return null
  }
}
```

---

## Step 5: the page

The page is an ordinary Effect UI component. It renders the `AppConversation`
and passes it a view made of parts. The parts add the behaviour:

- `form` sends on submit;
- `input` is the controlled draft, where Enter sends and Shift+Enter makes a
  new line;
- `submit` is disabled while busy or empty;
- `stop` interrupts the generation;
- `log` is an ARIA live region that sticks to the bottom as text streams in.

```ts
// src/client/ChatPage.ts (continued)
import { Option, Schema } from "effect"
import { Html } from "effect/ui/html"
import { Conversation } from "effect/ui/ai"
import { viewMessage } from "./Message.ts"

export const ChatPage = Html.component({
  name: "ChatPage",
  props: Schema.Struct({ chatId: Schema.String }),
  model: Schema.Struct({}),
  message: Schema.Never
}).make({
  init: () => ({}),
  update: ($) => $.model,
  view: (h) =>
    AppConversation(h, {
      key: h.props.chatId,
      props: { id: h.props.chatId, context: {} },
      view: (chat) =>
        chat.root(h.main).children(
          chat.log(h.ol).children(
            chat.messages.map((message) =>
              chat.message({ element: h.li, message }).children(
                // Finished messages are === between frames, so lazy skips them.
                h.lazy((m) => viewMessage(h, m), message)
              )
            )
          ),

          Option.match(chat.error, {
            onNone: () => null,
            onSome: (error) => h.p.attr("role", "alert").children(Conversation.describeError(error))
          }),

          chat.form(h.form).children(
            chat.input(h.textarea).attr("aria-label", "Message").attr("placeholder", "Ask anything"),
            chat.isBusy
              ? chat.stop(h.button).children("Stop")
              : chat.submit(h.button).children("Send")
          )
        )
    })
})
```

There is no `update` logic. Sending, streaming, stopping, the status and errors
all belong to `AppConversation`. The page's own Model stays empty until the
page has state of its own.

---

## Step 6: wire it up and mount

The page needs a `ChatTransport`, which is the only place the network appears.
We provide it with a Layer.

```ts
// src/client/main.ts
import { Effect, Layer } from "effect"
import { FetchHttpClient } from "effect/http"
import { Component } from "effect/ui"
import { BrowserHost } from "effect/ui/html"
import { ChatTransport } from "effect/ui/ai"
import { AppChat } from "../shared/chat.ts"
import { ChatPage } from "./ChatPage.ts"

const TransportLive = ChatTransport.layerHttp(AppChat, { url: "/api/chat" }).pipe(
  ChatTransport.withBatching({ window: "frame" }), // at most one update per frame, however fast the tokens come
  Layer.provide(FetchHttpClient.layer)
)

const App = Component.provide(ChatPage, TransportLive)

Effect.runFork(
  Layer.launch(BrowserHost.mount(App, { chatId: crypto.randomUUID() }, document.getElementById("app")!))
)
```

That is a working chat app. If you forget `TransportLive`, `ChatPage` does not
compile when mounted, because its requirements include `ChatTransport`.

---

## What happens when the user presses Enter

You never write this code, but it helps to know which messages flow. Tracing
the user typing "Weather in Paris?":

1. `input` sees Enter, and the conversation receives `RequestedSend({ text })`.
2. The user message is appended at once, the draft is cleared, and the status
   is `Submitted`.
3. A `ChatTransport.Send` Command starts. This is one HTTP request with the
   whole thread and `trigger: "submit"`.
4. The first chunk arrives and the status becomes `Streaming`. A new assistant
   message appears.
5. `tool-params-*` chunks add a `GetWeather` part in `InputStreaming`, then in
   `InputAvailable`. Our view shows "Checking the weather in Paris…".
6. The server runs the tool, and a `tool-result` chunk moves the part to
   `OutputAvailable`, so the view shows "Paris: 21°C…".
7. The model's next step streams text, which grows a `Text` part frame by
   frame.
8. `finish` arrives, the stream ends, the status is `Ready`, and the
   conversation emits `Finished`.

If the user presses **Stop** at step 7, the `stop` part sends `RequestedStop`.
This becomes `Command.interrupt(ChatTransport.Send, …)`. The fiber, and with it
the HTTP request, is interrupted, and the partial text stays. If the user
navigates away, unmounting `ChatPage` does the same, because the run belongs to
the instance.

---

## Step 7: test it

The transport is a service, so a test swaps it for a scripted one. There is no
`fetch` mock and no server.

```ts
// src/client/ChatPage.test.ts
import { assert, describe, it } from "@effect/vitest"
import { Effect } from "effect"
import { Locator, TestHost } from "effect/ui/testing"
import { TestChatTransport } from "effect/ui/ai/testing"
import { AppChat } from "../shared/chat.ts"
import { ChatPage } from "./ChatPage.ts"

const Scripted = TestChatTransport.layer(AppChat, {
  script: () =>
    TestChatTransport.steps(
      TestChatTransport.toolCall("GetWeather", { city: "Paris" }, { output: { tempC: 21, sky: "Sunny" } }),
      TestChatTransport.text("It's sunny in Paris.", { chunkSize: 4, delay: "10 millis" })
    )
})

describe("ChatPage", () => {
  it.effect("streams an answer with a tool call", () =>
    Effect.gen(function*() {
      const root = yield* TestHost.mount(ChatPage, { chatId: "c1" })
      Locator.fire(root.get(Locator.attr("aria-label", "Message")), "input", { value: "Weather in Paris?" })
      Locator.fire(root.get(Locator.tag("form")), "submit")
      yield* TestHost.settle

      assert.include(root.text(), "Paris: 21°C")
      assert.include(root.text(), "Stop")           // still streaming

      yield* TestChatTransport.finish               // let the script run out
      assert.include(root.text(), "It's sunny in Paris.")
      assert.include(root.text(), "Send")
    }).pipe(Effect.scoped, Effect.provide([Scripted, TestHost.layer()])))
})
```

---

# Part 2: tools that need the browser or the user

Two additions to the contract. Neither changes the page's structure.

```ts
// src/shared/chat.ts (additions)
export const GetLocation = Tool.make("GetLocation", {
  description: "The user's current location",
  execution: "client",               // the server stops and waits for the browser to answer
  success: Schema.Struct({ lat: Schema.Number, lon: Schema.Number })
})

export const BookTable = Tool.make("BookTable", {
  description: "Book a restaurant table",
  parameters: { restaurant: Schema.String, time: Schema.String },
  success: Schema.Struct({ confirmation: Schema.String }),
  needsApproval: true                // the server asks the user before running it
})

export const Tools = Toolkit.make(GetWeather, GetLocation, BookTable)
```

`matchTool` in `Message.ts` now fails to compile until both tools are handled.
That compile error is the to-do list.

## Step 8: answer a browser tool with a Layer

A client tool's handler is an Effect, provided like any other service:

```ts
// src/client/main.ts (addition)
import { ClientTools } from "effect/ui/ai"

const ClientToolsLive = ClientTools.layer(AppChat, {
  GetLocation: () =>
    Effect.callback<{ lat: number; lon: number }>((resume) =>
      navigator.geolocation.getCurrentPosition((p) =>
        resume(Effect.succeed({ lat: p.coords.latitude, lon: p.coords.longitude }))
      )
    )
})

const App = Component.provide(ChatPage, [TransportLive, ClientToolsLive])
```

When the stream ends with a pending `GetLocation` call, the conversation runs
the handler. It records the output in the message and sends the thread back
with `trigger: "continue"`. The model then carries on. From the user's side
it is one answer.

In the view it is just another tool part:

```ts
GetLocation: (call) =>
  call.state === "OutputAvailable"
    ? h.p.class("tool done").children("Shared your location")
    : h.p.class("tool").children("Getting your location…"),
```

## Step 9: ask the user before a tool runs

`BookTable` has `needsApproval: true`. Its part reaches `ApprovalRequested`
with the decoded `input`, and the conversation waits (`status:
"AwaitingTools"`). The `approve` and `deny` parts answer it:

```ts
BookTable: (call) => {
  switch (call.state) {
    case "ApprovalRequested":
      return h.div.class("approval").children(
        h.p(`Book ${call.input.restaurant} at ${call.input.time}?`),
        chat.approve({ element: h.button, part: call }).children("Book it"),
        chat.deny({ element: h.button, part: call }).children("No thanks")
      )
    case "OutputAvailable":
      return h.p.class("tool done").children(`Booked: ${call.output.confirmation}`)
    case "OutputDenied":
      return h.p.class("tool").children("Booking cancelled")
    default:
      return h.p.class("tool").children("Preparing booking…")
  }
}
```

`chat` is now used inside the message view, so `viewMessage` takes it as an
argument: `viewMessage(h, chat, message)`. Alternatively, a separate component
can answer from anywhere in the tree, without passing anything down:

```ts
// Any descendant of AppConversation
const ApprovalButtons = Html.component({
  name: "ApprovalButtons",
  props: Schema.Struct({ approvalId: Schema.String }),
  model: Schema.Struct({}),
  message: UiSchema.TaggedEnum({ Clicked: { approved: Schema.Boolean } })
}).make({
  init: () => ({}),
  update: ($, { approved }) =>
    $.send(AppConversation, Conversation.RequestedApproval({ approvalId: $.props.approvalId, approved })),
  view: (h) =>
    h.span(
      h.button.on("click", { _tag: "Clicked", approved: true }).children("Book it"),
      h.button.on("click", { _tag: "Clicked", approved: false }).children("No thanks")
    )
})
```

Once every pending approval is answered, the conversation continues on its
own, as in step 8. The server runs the approved call, or records the denial,
and the model replies.

## Step 10: read the conversation from elsewhere

A header that shows a spinner while the assistant is working reads the owner
instead of taking props:

```ts
const Header = Html.component({
  name: "Header",
  model: Schema.Struct({}),
  message: Schema.Never,
  reads: { chat: AppConversation }
}).make({
  init: () => ({}),
  update: ($) => $.model,
  view: (h) =>
    h.header(
      h.h1("Assistant"),
      h.reads.chat.isBusy && h.span.class("spinner").attr("aria-label", "Thinking"),
      h.reads.chat.pendingApprovals.length > 0 && h.span.class("badge").children("Needs your OK")
    )
})
```

---

## Recap: the public surface this app touched

| Step | API |
| --- | --- |
| Contract | `Tool.make`, `Toolkit.make`, `ChatProtocol.Service` |
| Server | `ChatServer.layerHttp`, `ChatServer.fromChat` |
| Conversation | `Conversation.make(protocol)` |
| Rendering | `UiMessage.matchPart`, `UiMessage.matchTool`, `UiMessage.ToolPart`, `StreamingMarkdown.view` |
| Page | parts `root`, `log`, `message`, `form`, `input`, `submit`, `stop`, `approve`, `deny`; `chat.messages`, `chat.isBusy`, `chat.error` |
| Wiring | `ChatTransport.layerHttp`, `ChatTransport.withBatching`, `ClientTools.layer`, `Component.provide` |
| Elsewhere in the tree | `reads: { chat: AppConversation }`, `$.send(AppConversation, Conversation.RequestedApproval(…))` |
| Tests | `TestChatTransport.layer`, `TestHost.mount` |

There are no hooks, callbacks or effects in render. The app has one contract
value, one component definition, a view and two Layers.
