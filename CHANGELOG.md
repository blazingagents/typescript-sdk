# Changelog

## Unreleased

### Fixed

- `spendingLimitSchema` refuses every `amountUsd` with more than six decimals, such as `4360329.557377999`. It let some through that the API then refused.

## 0.60.0

### Changed

- The `ai` peer dependency is `^7.1.1`, the release the SDK is developed and tested against. An app on `ai` 7.0.x must upgrade it with the SDK.

## 0.59.0

### Changed

- The SDK sends the four Turn operations under `/v1/turns/`. Chat create moves from `POST /v1/agents/{agentId}/sessions` to `POST /v1/turns/agents/{agentId}/sessions`. Chat resume moves from `POST /v1/agents/{agentId}/sessions/{sessionId}` to `POST /v1/turns/agents/{agentId}/sessions/{sessionId}`. The tool approval continuation moves from `POST /v1/agents/{agentId}/sessions/{sessionId}/tool-approvals/continue` to `POST /v1/turns/agents/{agentId}/sessions/{sessionId}/tool-approvals/continue`. Generation moves from `POST /v1/agents/{agentId}/generation` to `POST /v1/turns/agents/{agentId}/generation`. The SDK needs a platform that serves the new paths.

## 0.58.1

### Fixed

- `instantSchema`, and with it a `once` schedule's `at`, refuses an instant whose UTC year is past 9999, such as `9999-12-31T23:00:00-01:00`. The API answered `500` for one where it now answers `validation_failed`.

## 0.58.0

### Added

- Usage buckets and totals now carry `costUsd` and `unpricedTurnCount`.

## 0.57.1

### Fixed

- `instantSchema` is new. It is `z.iso.datetime({ offset: true })` without what PostgreSQL's `timestamptz` cannot hold: year `0000`, an instant before year `0001` in UTC, and an offset of 16 hours or more. A `once` schedule's `at` takes it, so `0000-01-01T00:00:00Z`, `0001-01-01T00:00:00+05:00` and `2026-01-01T00:00:00+23:59` are refused as `validation_failed` where the API answered `500`.

## 0.57.0

The API's shapes follow one rule per subject, so a list, a record, a retry and a missing record read the same on every resource. Each change below breaks the call it names.

### Changed

- Every list returns its records under `data`. `providers.list()`, `providers.listModels()`, `mcpConnections.list()`, `chatConnections.list()` and `agents.listMcpAttachments()` return `{ data }`, and `merchantBindings.list()` and `merchantUsageEvents.list()` return `{ data, nextCursor }`. `skills.copy()` returns `{ data }` in place of a bare array.

  ```ts
  const { data: providers } = await client.providers.list();
  const { data: results } = await client.agent({ agentId }).skills.copy({ skillId, to: { agentIds } });
  ```

- A single record comes back bare. `memories.create()`, `get()` and `update()` return the `Memory`, `merchantBindings.put()` the `MerchantCustomerBinding`, `merchantUsageEvents.get()`, `retry()` and `discard()` the `MerchantUsageEvent`, `merchantUsageEvents.summary()` the `MerchantUsageSummary`, and `merchantConnection.create()` and `update()` the `MerchantConnection`. `merchantConnection.get()` still returns `{ connection }`, which is `null` while you have none.

  ```ts
  const memory = await client.memories.get({ agentId, memoryId }); // was (await ...).memory
  ```

- `sessions.submitInput()` returns `{ input, activity }`, where it returned `{ data, activity }`.
- An artifact's ID is `id`, where it was `artifactId`. Methods still take `artifactId`.
- Providers, MCP connections, sessions, the merchant connection and merchant usage events carry `tenantId`, like every other record.
- `agents.update()` and `workspaces.update()` send `PATCH`, since they change only the fields you send.
- `agents.delete()` takes `deleteArtifacts`, the name `sessions.delete()` uses, where it took `includeArtifacts`.
- `tasks.create()` and `tasks.createRun()` send `idempotencyKey` as the `Idempotency-Key` header, as skills and forks do; `createRun()` sends no body. The option keeps its name.
- A record the path names answers `404 not_found` when it is missing: a provider, a workspace, a skill, the merchant connection, a merchant binding or a merchant usage event. A record a request reaches through another keeps its own code, such as `provider_not_found` for an agent's provider on a turn. An MCP connection an agent lists is `404 mcp_connection_not_found`, and a model its provider does not offer is `422 model_not_found`.

### Added

- `artifacts.list()` takes `limit`, from 1 to 100.

### Removed

- `memoryResponseSchema`, `merchantBindingResponseSchema`, `merchantUsageEventResponseSchema`, `merchantUsageSummaryResponseSchema`, `createTaskRunBodySchema` and their types. Use `memorySchema`, `merchantCustomerBindingSchema`, `merchantUsageEventSchema` and `merchantUsageSummarySchema`.
- The error codes `skill_not_found`, `merchant_connection_not_found`, `merchant_binding_not_found`, `merchant_event_not_found` and `agent_mcp_connection_not_found`. Read `not_found`, or `mcp_connection_not_found` for an agent's MCP connection.

## 0.56.1

### Fixed

- `calendarDateSchema` is new. It is `z.iso.date()` without year `0000`, which PostgreSQL's `date` cannot hold. `spendingLimitSchema` takes it for `resetStartDate`, and `usageOverviewQuerySchema` and `sessionUsageQuerySchema` for `from` and `to`, so a request that names `0000-01-01` is refused as `validation_failed` where the API answered `500`.

## 0.56.0

### Changed

- `metadata` is at most 128 KiB as JSON (`JSON.stringify`, counted in UTF-8 bytes) on every resource that takes it: agents, workspaces, prompts, tasks, sessions started by a turn, and stateless generation. `metadataSchema` refuses a larger value, and the API answers `400 validation_failed`. Before, the only bound was the 15 MiB request body.

### Removed

- `agentConfig`, the configuration a session or task run saves, no longer holds the agent's `metadata`. `sessions.get()` and `tasks.getRun()` return it without that key, and `AgentConfig` drops it. The session and the task run keep their own `metadata`. For the agent's, read the agent: a session is read by its agent's ID, and a task run carries `agentId`.

  ```ts
  const run = await client.tasks.getRun({ taskId, runId });
  const agent = await client.agents.get({ agentId: run.agentId });
  console.log(agent.metadata);
  ```

## 0.55.1

### Changed

- `mcpOauthAuthorizationLaunchResponseSchema` accepts any `http` or `https` `authorizationUrl` without credentials or a fragment. `POST /v1/mcp-connections/{id}/connect` is moving to return the MCP provider's own authorization URL in place of a Blazing Agents setup link, so the schema no longer requires the `/v1/mcp/oauth/authorize?setup=` shape. Follow the returned URL in the browser that made the call, as before.

## 0.55.0

### Added

- `skills.create()`, `skills.upload()` and `skills.copy()` take an optional `idempotencyKey`, sent as the `Idempotency-Key` header (1 to 200 characters, not blank). When the answer to a create is lost, send it again with the same key and the same content: the request returns the Skill the first one created instead of `skill_name_conflict`. A copy returns, for each destination, the copy it already has as `created`. The same key with different content answers `409 idempotency_conflict`, and a copy reports that code on the failed destination. A key belongs to one Agent and is remembered as long as its Skill exists, so deleting the Skill frees it. Without a key nothing changes.

  ```ts
  const skills = client.agent({ agentId }).skills;
  const skill = await skills.create({
    path: "SKILL.md",
    content,
    idempotencyKey: "deploy-skill-v1",
  });
  ```

- `tool_approval_outdated` joins the known error codes (`KnownBlazingAgentsErrorCode`). When an agent's connections, skills or workspace change while a tool approval waits, the continuation (`continueChat()`, or the approval answer of a browser chat) still answers with a `200` stream, and the approved tool does not run. The stream sends a `data-ba-error` event with this code before its `error` chunk, and both carry the same message. Send the user's message again. Before, the stream had only an `error` chunk that said the agent hit an error during generation.

## 0.54.1

### Fixed

- `BlazingAgentsChat` and `useBlazingAgentsChat` forget the stored Session only when the relay answers `404 not_found`. A chat or history read answered with another `404` code, such as `provider_not_found`, `message_not_found`, or `workspace_not_found`, now keeps the Session and its transcript and shows the error, so fixing the Agent's provider or Workspace lets the conversation go on.
- A browser chat whose Tool approval was already decided in another tab or client no longer locks. Answering the stale approval fails with `409 tool_approval_continuation_settled`; the chat now shows the error, reads the stored transcript, and sends any message queued behind the approval. Before, it kept the stale approval request, so every later `send()` waited forever.
- When the automatic approval continuation that follows a Turn fails, a message steered into that Turn stays in the transcript and its `send()` resolves `true`, because the Turn stored it. Before, it disappeared and resolved `false`. Messages queued meanwhile wait for the stored transcript and then go out, instead of resolving `false`.
- When a message is steered into a Turn that finishes before the steer is answered, and the next message's chat request then fails, the steer no longer disappears with that message. A steer the finished Turn stored stays in the transcript and its `send()` resolves `true`; one the relay accepted but no Turn read is sent again as the next message. Only the failed message and the messages queued behind it resolve `false`.
- `createChatRelay` and `createCompletionRelay` work when `resolveContext` reads the request body, for example to pick the Agent from an extra field the browser sends with the transport's `body` option. Before, the relay's own read of the body then failed and every request answered `500 internal_error`. The resolver gets the original request and the relay parses a copy.
- A browser chat's `send()` now resolves `false` when the stored transcript cannot be read. Before, a message sent while the restore kept failing waited forever. The chat still reads the transcript again on new headers, the next `send()`, or `clearError()`.
- `createChatRelay` and `createCompletionRelay` answer a `502 network_error` or `502 stream_error` with a fixed message, `The API could not be reached.` or `The API response stream failed.`, instead of the transport's own error text, which could name an internal host or port. The status and `code` are unchanged.

## 0.54.0

### Added

- Agents have an optional `autoApprovalModel`. When a tool's approval is `auto`, the platform asks a model to review the call before it runs. By default that review uses the agent's own `model`. Set `autoApprovalModel` to the ID of a model on the agent's provider, such as a cheaper one, to run the review there instead, and `null` to go back to the agent's model. The field is on `Agent`, on the `agentConfig` saved with every session and task run, and on `createAgentBodySchema` and `updateAgentBodySchema`. It needs a provider and model on the agent, and the API checks the ID against the provider's models, as it does for `model`. Changing `providerId` without sending `autoApprovalModel` resets it to `null`, because the old model may not exist on the new provider.

  ```ts
  const agent = await client.agents.create({
    name: "Reviewer",
    providerId,
    model: "openai/gpt-6-luna",
    autoApprovalModel: cheaperModelId,
    approvalInChat: { default: "auto" },
  });

  await client.agents.update({ agentId: agent.id, autoApprovalModel: null });
  ```

## 0.53.0

### Added

- `BlazingAgentsChat`, exported from `@blazingagents/sdk`, runs the browser chat of `useBlazingAgentsChat` without React, so Vue, Angular, Svelte, or plain JavaScript apps get the same Session storage, history restore, steering, and rollback. Render `getSnapshot()` and read it again each time a `subscribe` listener runs. The snapshot is a new object only when something in it changed, so it works with `useSyncExternalStore`, Vue refs, and Angular signals. Call `start()` once the component is in the page and `dispose()` when it leaves. The constructor reads no storage, so it is safe in server rendering. `setHeaders()` sends a new token with the next request, and `headers` can also be a function that returns them, read at each request.

  ```ts
  import { BlazingAgentsChat } from "@blazingagents/sdk";

  const chat = new BlazingAgentsChat({ api: "/api/chat", headers });
  chat.subscribe(() => render(chat.getSnapshot()));
  chat.start();
  await chat.send("Hello");
  ```

- `BlazingAgentsChatTransport.loadHistory()` takes `known`, the messages already known to be stored, oldest first. The read stops at the first page whose oldest message is in `known`.

### Changed

- `BlazingAgentsRest` from `@blazingagents/sdk/rest` is smaller. A browser bundle of it is 19.9 KB gzipped, down from 28.4 KB, and 73.4 KB minified, down from 101.2 KB, because the SDK no longer loads a cron parser. Cron validation moved from the client to the API. The SDK still checks that a cron `expression` has five numeric fields and that `timezone` is an IANA name. The API checks the field values and impossible dates, such as `60 9 * * *` or `0 0 31 2 *`, and answers `400 validation_failed`, which `client.tasks.create()` and `client.tasks.update()` reject with as a `BlazingAgentsError`. The client no longer parses a cron schedule it reads back from the API, so a stored schedule never fails a `tasks.get()` or `tasks.list()` call.

  ```ts
  try {
    await client.tasks.create({
      agentId,
      name: "Daily",
      prompt: "Run",
      schedule: { kind: "cron", config: { expression: "60 9 * * *" } },
    });
  } catch (error) {
    // The API's 400, with the same `code` and `message` as before.
    if (BlazingAgentsError.isInstance(error) && error.code === "validation_failed") {
      showScheduleError(error.message);
    }
  }
  ```

  If your own code validates a form with `taskCronConfigSchema`, `taskScheduleInputSchema` or `createTaskBodySchema` from `@blazingagents/sdk/contracts`, those schemas now accept an out-of-range cron expression. Validate the values with a cron library of your own, or let the API answer.

- After a reply ends without finishing, and after a Turn that read a steer, the chat reads history only back to the first page whose oldest message it already holds. A long Session costs one history request there instead of one per 200 messages. Restoring after a reload still reads every page.
- `useBlazingAgentsChat` runs a `BlazingAgentsChat`. Its return type is now named `UseBlazingAgentsChatResult`, because `BlazingAgentsChat` names the class:

  ```ts
  // Before
  import type { BlazingAgentsChat } from "@blazingagents/sdk/react";

  // After
  import type { UseBlazingAgentsChatResult } from "@blazingagents/sdk/react";
  ```

- `useBlazingAgentsChat` reads `api`, `credentials`, `fetch`, and `storageKey` on its first render. New `headers` still apply to the next request.

### Removed

- The `croner` runtime dependency. `@blazingagents/sdk` installs nothing besides its peer dependencies.
- `@ai-sdk/react` is no longer a peer dependency of `@blazingagents/sdk/react`. Uninstall it unless your app imports it itself.

## 0.52.0

### Added

- `@blazingagents/sdk/react` exports `useBlazingAgentsChat`, a React hook for a chat through your relay. It keeps the Session ID in `localStorage`, restores the stored transcript after a reload, steers the running Turn when you send while a reply streams, and rolls back to the stored transcript on an error, Stop, or New Session. When a reply ends without finishing, by Stop, an error, or a dropped connection, the hook reads the stored transcript again and keeps what the Turn stored. `send()` resolves `true` once the message is stored and `false` when it was rolled back. The hook forgets a Session the relay answers `404` for, and keeps the Session in memory where `localStorage` throws. `react` and `@ai-sdk/react` are optional peer dependencies that only this entry loads.

  ```tsx
  import { useBlazingAgentsChat } from "@blazingagents/sdk/react";

  const chat = useBlazingAgentsChat({ api: "/api/chat", headers });
  await chat.send("Hello");
  ```

- `createChatRelay` also answers `{ op: "history" }` with one page of the Session's stored messages and `{ op: "steer" }` by sending a user message into the running Turn. API errors such as `404 not_found` and `409 steer_not_available` keep their status and code. `docs/relay-contract.md` describes the contract for relays in other languages.
- `BlazingAgentsChatTransport` gains `loadHistory()`, which reads the whole stored transcript through the relay, and `steer()`, which answers a `SteerOutcome` of `accepted`, `committed`, or `resend`. It also gains a `sessionId` getter, `onTurnStart`, called when the relay answers a chat with a stream, `onTurnFinish`, called when that stream carries its `finish` chunk, and `onSteerConsumed`, called when the running Turn reads a steer.

### Changed

- The `createChatRelay` request body names its operation in `op`. A body without a known `op` answers `400 invalid_request`. `BlazingAgentsChatTransport` sends `op: "chat"`, so an app that uses both needs no change. Add `op` to a body your own code posts to the relay:

  ```ts
  // Before
  await fetch("/api/chat", { method: "POST", body: JSON.stringify({ message, sessionId }) });

  // After
  await fetch("/api/chat", { method: "POST", body: JSON.stringify({ op: "chat", message, sessionId }) });
  ```

- The `client` passed to `createChatRelay` must provide `sessions` as well as `chat` and `continueChat`. A `BlazingAgents` client already does.
- `BlazingAgentsChatTransport` rejects a relay error response to a chat request with a `BlazingAgentsError` that carries the relay's `status`, `code`, and message. It used to reject with an `Error` whose message was the response body. Read the code instead of parsing the message:

  ```ts
  // Before
  const code = JSON.parse(error.message).error.code;

  // After
  const code = BlazingAgentsError.isInstance(error) ? error.code : undefined;
  ```

## 0.51.0

### Changed

- `BlazingAgentsError.message` is the API's message unchanged. It no longer starts with the error code in brackets, so an app can show it to a user as it is. Read the code from `error.code`. Node's `console.error` still prints `code` with the error's other fields. A stream error that wraps another SDK error now carries only the inner message, without either code. Read the code instead of parsing the message:

  ```ts
  // Before: "[agent_deleting] The agent is being deleted."
  if (error.message.startsWith("[agent_deleting]")) {
    showDeleting();
  }

  // After: "The agent is being deleted."
  if (BlazingAgentsError.isInstance(error) && error.code === "agent_deleting") {
    showDeleting();
  }
  ```

## 0.50.0

### Added

- `@blazingagents/sdk/rest` exports `BlazingAgentsRest`, a client with every `/v1` resource of `BlazingAgents` and no chat or generation methods. It never loads the `ai` peer dependency, so it runs where `ai` cannot: a JavaScript engine with no DOM or Node APIs, such as an Exact app's data module on Hermes. `BlazingAgents` now extends it, so both clients share one set of resources.

  ```ts
  import { BlazingAgentsRest } from "@blazingagents/sdk/rest";

  const client = new BlazingAgentsRest({ apiKey: process.env.BA_API_KEY! });
  const { data: agents } = await client.agents.list();
  ```

### Fixed

- `@blazingagents/sdk/contracts` no longer loads `ai` at runtime. `compactedContext` in `blazingAgentsChatMessageMetadataSchema` is still typed `ModelMessage[]` and now checks only that each entry has a string `role`.
- A response from a `fetch` whose `Response` has no `body` stream is read whole with `arrayBuffer()` instead of failing as `invalid_response`.
- Requests read the clock only when an `onResponse` observer is set, and validating a cron schedule no longer reads the clock, so neither fails on a host that refuses ambient time.

## 0.49.0

### Added

- `mcp_connection_needs_auth` joins the known error codes (`ApiErrorCode`, `KnownBlazingAgentsErrorCode`). A chat turn, resume, tool-approval continuation, `completion()` or `object()` whose agent has an attached MCP connection with status `needs_auth` fails with `409 mcp_connection_needs_auth` before the model runs. The message names the connection, and `error.details.connections` lists each one as `{ connectionId, status }`. Reconnect the connection; retrying does not help until then. A task run that fails this way ends `blocked` with this `errorCode`. A `502 mcp_connection_discovery_failed` from a turn now names its connection the same way, with `status: "error"`.

## 0.48.0

### Added

- `agent_deleting` joins the known error codes (`ApiErrorCode`, `KnownBlazingAgentsErrorCode`). While a delete of an agent that also deletes its artifacts runs, a new chat turn, resume, tool-approval continuation, `completion()`, `object()` or task run for that agent fails with `409 agent_deleting`. If that delete failed, the agent keeps refusing work until you send the delete again, which finishes it.

## 0.47.0

### Changed

- A provider `apiKey`, an MCP connection `bearerToken` or OAuth `clientSecret`, and a merchant connection `credential` must be at least 8 characters, matching the Slack `botToken`. The platform returns the last 4 characters of a stored secret as `keyFragment` or `credentialFragment`, and a client refuses a response that contains a secret it sent, so a secret of 4 characters or fewer came back whole and failed after it was saved. `createProviderBodySchema`, `createMcpConnectionBodySchema`, `reconnectMcpConnectionBodySchema` and the merchant connection create and update body schemas now reject a shorter secret with a validation error. Send a longer secret:

  ```ts
  // Before: accepted, then the client threw on the saved response
  await client.providers.create({ name: "Test", providerType: "openai", apiKey: "k" });

  // After: rejected before it is saved; send the vendor's real key
  await client.providers.create({ name: "Test", providerType: "openai", apiKey: "sk-test-12345" });
  ```

### Fixed

- A credential-bearing call now rejects with `credential_echo` when the response returns a secret you submitted in a string value, matching the Go, Python and Rust SDKs. A secret of 8 or more characters is found anywhere inside a string value, including a secret that contains `"` or `\`. A shorter secret is found only when a string value equals it. An empty secret never matches.

## 0.46.0

### Changed

- `metadata` on a chat request is optional with no `{}` default, the same way `userId` works. A turn's usage records the `metadata` its request sends. A resume or a tool-approval continuation that sends none records the session's metadata, where it used to record `{}`. A new chat that sends none still records `{}`. `chatRequestBodySchema` no longer fills `metadata` in when you parse a body without it. Pass `metadata: {}` to a resume to record an empty object on its usage:

  ```ts
  // Before: records {} on the resume's usage
  await client.chat({ agentId, sessionId, message });

  // After: records the session's metadata; send {} for the old result
  await client.chat({ agentId, sessionId, message, metadata: {} });
  ```

## 0.45.0

The platform has no production users yet, so both removals ship in one release without a deprecation step.

### Removed

- The `oauth_client_credentials` MCP connection auth type. `mcpConnectionAuthTypeSchema`, `createMcpConnectionBodySchema` and `reconnectMcpConnectionBodySchema` no longer accept it. `none`, `bearer` and `oauth_authorization_code` are unchanged, and the optional pre-registered `clientId` and `clientSecret` pair still works with `oauth_authorization_code`. There is no replacement. Delete connections that use it, or connect the server with `bearer` if it accepts a long-lived token:

  ```ts
  // Before
  await client.mcpConnections.create({
    name: "Tools",
    url,
    authType: "oauth_client_credentials",
    clientId,
    clientSecret,
  });

  // After
  await client.mcpConnections.create({
    name: "Tools",
    url,
    authType: "bearer",
    bearerToken,
  });
  ```

- The tenant monthly quota. `tenant.get()` no longer returns `quota`, `tenant.patch()` no longer accepts it, `quotaSchema`, the `Quota` type, `MIN_QUOTA_RESET_DAY` and `MAX_QUOTA_RESET_DAY` are gone, and `quota_exceeded` is no longer an API error code or a `TaskRun.errorCode`. There is no replacement. Delete any `quota` field you send or read and any branch on `quota_exceeded`. The tenant model spending limit (`tenant.updateSpendingLimit()`) is unchanged:

  ```ts
  // Before
  await client.tenant.patch({ name: "Acme", quota: null });

  // After
  await client.tenant.patch({ name: "Acme" });
  ```

## 0.44.0

### Added

- `web_fetch` joins the Agent tool catalog (`AGENT_TOOLS`, `AgentToolName`). It reads a public web page or text document by URL and returns markdown, and needs no Workspace. Like every tool it is off until you list it in `tools`, and a built-in approval policy can now name it. `"web_fetch"` is also a reserved `chatFunctionNameSchema` name, so a caller function can no longer use it. The `web` group description now reads "Search the public web and read pages by URL."

### Fixed

- `chat` with `functions` now rejects with `stream_error` when the API's response to a new chat has a missing or malformed `Location` header, and cancels the stream. It previously returned the stream unfiltered, so `createChatRelay` could forward `data-ba-function-call` events to the browser and the local handlers never ran. `createChatRelay` now answers 502 `stream_error` in that case. Chats without `functions` are unchanged: only `result.sessionId` rejects.

## 0.43.1

### Changed

- The `userId` description on memory creation now says a general memory is seen by unscoped turns only; a turn made through `forUser` sees only its end user's memories.

## 0.43.0

This release moves Session ownership from your backend to the API and removes `workflowIssue` from merchant usage events. The platform has no production users yet, so each removal ships in one release without a deprecation step.

### Changed

- `createChatRelay` and `createCompletionRelay` now run each request as the signed-in End-user through `client.forUser(context.userId)`. The API reaches only that End-user's Agents, Sessions and Workspaces, binds a new Session to that End-user, and answers 404 (`not_found` or `workspace_not_found`) for anything else. The relay no longer puts `userId` in the request body. Make sure `context.agentId` names an Agent that this End-user owns and whose Workspace the same End-user owns. An Admin Agent, or an Agent of another End-user, now answers 404.
- A Session that belongs to another End-user, or does not exist, now yields the API's 404 with its error code and request ID, instead of a local 403 `forbidden`.
- A `context.userId` that `forUser` rejects, such as one with leading or trailing spaces, answers 500 `internal_error` ("Request failed.") without the ID or the validation message, and sends nothing to the API. Fix the resolver that returned it.
- The `client` option must now provide `forUser`. A `BlazingAgents` client does.
- `merchantUsageEventNextAction()` takes `automaticDeliveryStopped: boolean` instead of `workflowIssue`. Pass `true` when automatic delivery has given up on a `pending` event; the result is then `retry`.
- The MCP connection `url` description now says `https`, which is the only scheme the API accepts.

### Removed

- `SessionOwnershipStore` and the `sessions` option of `createChatRelay`. The API now enforces which End-user owns each Session, so delete your ownership table and its reads and writes, and pass the same `BlazingAgents` client:

  ```ts
  // Before
  const relay = createChatRelay({
    client,
    sessions: { ownerOf, recordOwner },
    resolveContext,
  });
  // After
  const relay = createChatRelay({ client, resolveContext });
  ```

- `MerchantUsageEvent.workflowIssue` and `merchantWorkflowIssueSchema`. Read `nextAction` instead. It is `retry` for a `pending` event whose automatic delivery has stopped, which is when `workflowIssue` was set:

  ```ts
  // Before
  if (event.workflowIssue !== null) {
    await client.merchantUsageEvents.retry({ eventId: event.id });
  }
  // After
  if (event.nextAction === "retry") {
    await client.merchantUsageEvents.retry({ eventId: event.id });
  }
  ```

## 0.42.1

### Changed

- The vendored contract now matches the platform, which no longer sends the merchant connection `status`, the usage summary counts `uncertain` and `unmapped`, or the steer receipt states `delivered` and `uncertain`. The SDK stopped reading them in 0.42.0, so no code changes.

## 0.42.0

This release matches the platform contract. The platform has no production users yet, so each removal ships in one release without a deprecation step.

### Added

- `ErrorCode` includes `agent_busy`. `agents.delete()` fails with `agent_busy` (409) while the Agent has a live Turn or a queued or running Task run. Wait for that work to finish, then delete again.

### Changed

- `workspaces.delete()` resolves to `void`. The API now deletes the Workspace before it responds with 204, so the `"pending"` result can no longer occur. Drop any check of the result:

  ```ts
  // Before
  if ((await client.workspaces.delete({ workspaceId })) === "pending") {
    // …
  }
  // After
  await client.workspaces.delete({ workspaceId });
  ```

- A spending limit's `availableUsd` is now `max(0, amountUsd - spentUsd)`, because the platform no longer holds funds for running work. The `unpriced` stop reason now also covers a model response whose cost could not be determined; the Turn stops after that response.
- A Session input receipt `not_placed` now also covers a steer whose Turn read it and then failed or lost its owner (`reason: "owner_lost"`). Send it again as ordinary chat. A resend can repeat Tool effects, as any resend can.

### Removed

- Chat delivery listing and repair: `client.chatDeliveries.list()`, `client.chatConnections.listDeliveries()`, `client.chatConnections.repairDelivery()`, the `ChatDelivery`, `ChatDeliveryList`, `ChatDeliveryListStatus`, `ChatDeliveryResult`, `ChatDeliveryStatus`, `ChatDeliveriesResponse`, `TenantChatDelivery`, `RepairChatDeliveryBody`, `ChatDeliveriesResource` and `ChatDeliveriesListOptions` types, and their schemas in `@blazingagents/sdk/contracts`, including `chatDeliveryIdSchema`. The workflow that runs a Slack or Telegram Turn now posts the reply or approval card itself, at least once with a bounded retry, and a reply that still fails stays in the Session transcript. There is no replacement call; delete code that listed or repaired deliveries.
- `reservedUsd` from the spending-limit `period` and from the `model_spending_limit_exceeded` details, and the `reserved` and `unknown_usage` stop reasons. Stop reading `reservedUsd`; `reason` is now `exhausted` or `unpriced`.
- The `delivered` and `uncertain` Session input states. `SessionInputState` is now `accepted`, `committed` or `not_placed`. Treat code that handled `uncertain` as `not_placed`, and `delivered` as `accepted`.
- The merchant connection's `status` field, the `status` option of `merchantConnection.update()`, and `merchantConnectionStatusSchema`. A current connection is always active. To pause billing, turn monetization off with `client.tenant.patch({ monetizationEnabled: false })` instead of setting `status: "disconnected"`.
- The `uncertain` and `unmapped` merchant usage event statuses, the `bind_and_release` next action, the summary `counts.uncertain` and `counts.unmapped`, and `merchantUsageEvents.release()`. A delivery whose retries run out now ends `failed` with `lastErrorCode` `MERCHANT_RETRIES_EXHAUSTED`; call `merchantUsageEvents.retry()` on it, which is safe because the provider drops duplicates by the event ID. Usage of an End-user with no customer binding is recorded once as `discarded` with `lastErrorCode` `MERCHANT_CUSTOMER_UNMAPPED` and is never billed later. To bill an End-user, bind them with `merchantBindings.put()` before their first Turn, or turn on the guard so an unbound End-user's Turn fails with `merchant_customer_unmapped`.
- The `checkout_evidence_mismatch` and `merchant_binding_required` error codes. The API no longer returns them, so delete any branch that compares against them.
- `approveMcpOauthAuthorizationBodySchema` from `@blazingagents/sdk/contracts`. It described a dashboard-only route that no longer exists.

## 0.41.0

### Changed

- `TaskRunResponse.errorCode` is now `BlazingAgentsErrorCode | null`, an open string, the type thrown errors already use. `tasks.getRun()` and `tasks.listRuns()` no longer throw `invalid_response` on a run that ended with an error code newer than this SDK, and the platform can add a code without an SDK release first. Listed codes still autocomplete. An exhaustive `switch` over `run.errorCode` now needs a `default` branch:

  ```ts
  switch (run.errorCode) {
    case "usage_credit_required":
      // …
      break;
    default:
      // any other code, including one this SDK version does not list
      break;
  }
  ```

## 0.40.0

### Added

- `ErrorCode` includes `merchant_connection_in_use`: `DELETE /v1/merchant-connection` and `POST /v1/merchant-connection` return it with 409 while a request admitted on the current merchant connection is still running. `TaskRun.errorCode` accepts it too.

## 0.39.0

### Added

- `ErrorCode` includes `subscription_not_cancelled`: `DELETE /v1/tenant` returns it with 409 while the tenant's subscription still renews. `TaskRun.errorCode` accepts it too.

## 0.38.0

### Added

- `ErrorCode` includes `subscription_already_paid`: `POST /v1/checkouts` returns it with 409 when the tenant already pays, or when Polar reports an earlier checkout as paid. `TaskRun.errorCode` accepts it too.

## 0.37.0

### Added

- `TaskRun.errorCode` is the API error code a `blocked` or `failed` run ended with, such as `usage_credit_required`, `quota_exceeded` or `provider_required`. It is `null` for every other run and for a failure without a code; `error` still carries the message. `tasks.getRun()` and `tasks.listRuns()` return it.

## 0.36.0

### Added

- Provider, MCP connection, chat connection, chat delivery and merchant connection methods (every operation the API contract marks `x-credential-bearing`) now throw `BlazingAgentsError` with code `credential_echo` when a successful response contains a credential field such as `apiKey`, `botToken` or `clientSecret`. The error carries `details.field` and the request ID; the response body is discarded and never attached to the error. Nothing changes for a correct response.

## 0.35.0

### Changed

- Every method that puts an ID in the URL path now throws `BlazingAgentsError` with code `invalid_request` before any request when that ID is `""`, `.` or `..`. Before, `.` and `..` reached `fetch` unencoded, and URL normalization sent the request to a parent path: `agents.disable({ agentId: ".." })` called `/v1/disable`.
- `forUser(userId)` throws `BlazingAgentsError` with code `invalid_request` and `param: "userId"` for an invalid user ID, instead of a `ZodError`.
- `new BlazingAgentsChatTransport({ sessionId })` and `new BlazingAgentsDirectChatTransport({ sessionId })` throw `BlazingAgentsError` with code `invalid_request` and `param: "sessionId"` for a malformed Session ID, instead of a `ZodError`.
- `sessions.submitInput`, `sessions.inputs`, `sessions.stop`, `mcpConnections.update`, `mcpConnections.reconnect` and `usage.sessions` no longer validate IDs or the request body locally, and so no longer throw `ZodError`. The server validates them and answers `invalid_request`, which the SDK throws as `BlazingAgentsError`. Catch `BlazingAgentsError` in place of `ZodError`:

```ts
// Before
try {
  await client.sessions.stop({ agentId, sessionId, turnId });
} catch (error) {
  if (error instanceof ZodError) showInvalidId();
}

// After
try {
  await client.sessions.stop({ agentId, sessionId, turnId });
} catch (error) {
  if (BlazingAgentsError.isInstance(error) && error.code === "invalid_request") {
    showInvalidId();
  }
}
```

### Added

- Every request schema in `@blazingagents/sdk/contracts` carries the field descriptions of the API reference, so `z.toJSONSchema(createAgentBodySchema)` and editor hovers on a parsed body describe each field. The server generates its OpenAPI document from these same schemas, so the SDK and the API reference cannot drift apart.
- `BlazingAgentsChatMessageMetadata.blazingAgents.compactedContext`: when a turn compacted the conversation, the assistant message's metadata carries the AI SDK `ModelMessage[]` the next turn resumes from.

### Fixed

- `jsonSchemaShapeSchema` accepts a schema whose root `$ref` names a `$defs` entry containing `/` or `~`, escaped as `~1` and `~0` the way JSON Pointer requires. Before, such a schema was rejected as having no schema root.

### Removed

- `tenantSchema`, `tenantResponseSchema` and `subscriptionStatusSchema` from `@blazingagents/sdk/contracts`. They described `GET /v1/me`, which accepts only a dashboard session and refuses every API key, so no SDK method ever returned that shape. There is no replacement: read your tenant's settings with `client.tenant.getSettings()` (`tenantSettingsResponseSchema`).

## 0.34.0

### Changed

- A Turn stream that fails after it starts now names its error in one transient `data-ba-error` event before the `error` chunk. Its `data` has the shape of an HTTP error body's `error`: `code`, `message` and optional `details`. `code` is an `ApiErrorCode` or `turn_interrupted`, which only a stream sends, and stays open to codes added later, as an HTTP error code does. `turnStreamErrorEventSchema` and `TurnStreamErrorEvent` describe it, and `BlazingAgentsUIMessage` types it as the `ba-error` data part.

### Removed

- `spendingLimitStopEventSchema`, `SpendingLimitStopEvent`, `turnInterruptedEventSchema` and `TurnInterruptedEvent`, with the `data-model-spending-limit` and `data-turn-interrupted` events they described. A spending stop now arrives as `data-ba-error` with code `model_spending_limit_exceeded`, and its numbers move to `details`:

```ts
// Before
onData: (chunk) => {
  if (chunk.type === "data-model-spending-limit") {
    showSpendingStop(chunk.data);
  }
  if (chunk.type === "data-turn-interrupted") {
    reloadMessages();
  }
};

// After
onData: (chunk) => {
  if (chunk.type !== "data-ba-error") {
    return;
  }
  if (chunk.data.code === "model_spending_limit_exceeded") {
    showSpendingStop(spendingLimitStopDetailsSchema.parse(chunk.data.details));
  }
  if (chunk.data.code === "turn_interrupted") {
    reloadMessages();
  }
};
```

## 0.33.0

### Removed

- `mcpConnections.connect()`, with its `McpConnectionOauthConnectResponse` type and the `mcpConnectionOauthConnectResponseSchema` export from `@blazingagents/sdk/contracts`. The API serves that route only to a dashboard session and refuses an API key, so the method always failed. Finish OAuth sign-in for an `oauth_authorization_code` connection from the dashboard. To replace a connection's URL or credentials from code, call `reconnect()`:

```ts
// Before (always refused)
await client.mcpConnections.connect({ mcpConnectionId });

// After
await client.mcpConnections.reconnect({
  mcpConnectionId,
  authType: "bearer",
  url: "https://mcp.example.com/mcp",
  bearerToken,
});
```

## 0.32.0

### Added

- `chatConnections.listDeliveries()` lists one page of a Chat Connection's deliveries in every status, newest first. Pass `nextCursor` as `cursor` to fetch older records.
- `chatConnections.repairDelivery()` sends a stuck reply or approval card again without running a turn. Pass the delivery's current `attempt` as `expectedAttempt`, and set `previousSenderStopped` and `acceptDuplicateRisk` to `true`. The message can appear twice, so check `status` in the result.

### Fixed

- Every method encodes the IDs it puts into a request path. Before, an ID with `/`, `?`, `#` or `..` could leave its path segment and reach a different endpoint.
- `agent(...).skills.putFile()` sends its content as `application/octet-stream`, as the API contract requires.

## 0.31.0

### Removed

- `forUser(...).agents.getSpendingLimit()` and `forUser(...).agents.updateSpendingLimit()`, deprecated in 0.30.0. The API always refused them for user-scoped callers. `UserAgentsResource` no longer has them. Call them on the tenant client:

```ts
// Before
await client.forUser(userId).agents.getSpendingLimit({ agentId });

// After
await client.agents.getSpendingLimit({ agentId });
```

## 0.30.0

### Added

- `forUser(...).usage.getForAgent()` reads one Agent's usage for the scoped user. The API already allowed it.

### Deprecated

- `forUser(...).agents.getSpendingLimit()` and `forUser(...).agents.updateSpendingLimit()`. The API always refuses them for user-scoped callers with `forbidden` (403), so they never worked there. They are removed from user-scoped clients in a later release. Call them on the tenant client:

```ts
// Before
await client.forUser(userId).agents.getSpendingLimit({ agentId });

// After
await client.agents.getSpendingLimit({ agentId });
```

## 0.29.0

### Removed

- `AgentToolDefinition.category`, `AGENT_TOOL_CATEGORIES`, and `AgentToolCategoryId`, deprecated in 0.28.0. Group tools by their first tag and `AGENT_TOOL_GROUPS`:

```ts
// Before
AGENT_TOOL_CATEGORIES.map((category) => ({
  ...category,
  tools: AGENT_TOOLS.filter((tool) => tool.category === category.id),
}));

// After
AGENT_TOOL_GROUPS.map((group) => ({
  ...group,
  tools: AGENT_TOOLS.filter((tool) => tool.tags[0] === group.tag),
}));
```

## 0.28.1

### Fixed

- `tool.tags.includes("file_read")` typechecks. `AgentToolTags` is now `readonly [AgentToolGroupTag, ...AgentToolFileAccessTag[]]`, and `AGENT_TOOLS` has that declared type instead of one literal tuple per tool.

## 0.28.0

### Added

- Every `AGENT_TOOLS` entry has `tags`. Its first tag is the tool's group (`files`, `planning`, `memory`, or `web`). A file operation tool also has one file access tag: `file_read`, `file_write`, or `execute`. An Agent whose file tools are all `file_read` cannot change Workspace files.
- `AGENT_TOOL_GROUPS` names and describes each group tag. `AGENT_TOOL_TAGS` lists every tag.

### Deprecated

- `AgentToolDefinition.category`, `AGENT_TOOL_CATEGORIES`, and `AgentToolCategoryId`. They are removed in a later release.

Group tools by their group tag instead of their category:

```ts
// Before
AGENT_TOOL_CATEGORIES.map((category) => ({
  ...category,
  tools: AGENT_TOOLS.filter((tool) => tool.category === category.id),
}));

// After
AGENT_TOOL_GROUPS.map((group) => ({
  ...group,
  tools: AGENT_TOOLS.filter((tool) => tool.tags[0] === group.tag),
}));
```
