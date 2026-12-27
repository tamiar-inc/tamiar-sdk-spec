# Tamiar SDK spec

Version 0.1.0 (draft). The contract between Tamiar SDKs and the Tamiar SDK API:

- This README: concepts and SDK behavior. The key words MUST, SHOULD, and MAY are as in [RFC 2119](https://www.rfc-editor.org/rfc/rfc2119) and [RFC 8174](https://www.rfc-editor.org/rfc/rfc8174).
- [openapi.yaml](openapi.yaml): endpoints and payloads.

## Concepts

| Term            | Meaning                                                               |
| --------------- | --------------------------------------------------------------------- |
| Unit            | What is randomized, e.g. a user; identified by a [unit ID](#units)    |
| Experiment      | Compares variants; identified by a key                                |
| Variant         | One experience in an experiment, e.g. `control`; identified by a key  |
| Exposure        | The unit has been shown its variant; see [Exposures](#exposures)      |
| Publishable key | `tamiar-pk-...`, public; used by SDKs in apps, web pages, and servers |

Keys of experiments and variants match `^[A-Za-z0-9_-]{1,64}$`.

## Units

A unit ID is a string of 1–256 bytes in UTF-8 and MUST be valid Unicode (no lone surrogates). The API assigns by its exact bytes, so SDKs MUST NOT trim, change case, or apply Unicode normalization. An SDK given an invalid unit ID returns no variant and logs no events.

## Assignment

The API assigns units to variants; SDKs get a unit's variants with [`POST /v1/assignments`](openapi.yaml) and never assign themselves.

- A unit keeps its variant while the experiment runs; widening an experiment only adds units.
- An SDK persists the latest response per unit and uses it offline; with none it returns no variant.

## Exposures

- An SDK MUST log an exposure event when the app reads a unit's variant through the SDK, not when it fetches assignments.
- An SDK MUST NOT log an exposure when the unit gets no variant.
- An SDK SHOULD log one exposure per unit, experiment, and variant per process; the API deduplicates events by `id`.

## Events

[`POST /v1/events`](openapi.yaml) takes 1–500 exposure or track events.

- SDKs queue events, send them in batches, and persist the queue where the platform allows, so events survive restarts and offline periods.
- `id` is a new RFC 9562 UUID per event (version 4 or 7). Retries MUST preserve `id`, `timestamp`, and `type`. The API deduplicates within a project and event type by ID and timestamp (at stored microsecond precision).
- `timestamp` is the device time when the event happened; the API also records when it received the event. The API rejects timestamps more than 30 days before or 1 hour after receipt.
- An event's `unitId` cannot contain U+0000. SDKs SHOULD check this before queueing.
- An optional track `value` is a JSON number. A nonzero `value` can have at most 40 significant digits (trailing mantissa zeros do not count), and its absolute value must be between `1e-308` and `1e308`, inclusive. Values beyond these limits are rejected.
- A track event has at most 50 properties. Their names and string values MUST be valid Unicode (no lone surrogates) without U+0000; values are strings, booleans, or finite numbers. The API rejects a request whose JSON has invalid Unicode as a whole, so SDKs check this before queueing.
- The reserved track event names are `signup`, `login`, `purchase`, `payment`, and `refund`. `payment` and `refund` MUST include a `value` greater than zero; the other reserved names have no additional validation rules. The API MUST reject a `payment` or `refund` that violates this rule with `event.invalid_reserved`.
- Events the API rejects are listed in the `202` response and MUST NOT be retried.

## Clients

Every SDK has the same operations, named after its platform's conventions:

| Operation                                  | Behavior                                                                                                                                         |
| ------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| `refresh(unitId)`                          | Fetches the unit's assignments and keeps them, also across restarts where the platform allows. Retryable failures are retried, 3 attempts in all |
| `variant(unitId, experiment)`              | The kept variant, or none; logs the [exposure](#exposures)                                                                                       |
| `track(unitId, name, value?, properties?)` | Queues a track event. Invalid input is dropped and reported                                                                                      |
| `flush()`                                  | Sends the queue now                                                                                                                              |
| `close()`                                  | Stops background sends and flushes                                                                                                               |

- Apps keep the assignments of 100 units, servers 10,000; the least recently refreshed go first.
- The queue is sent when it holds 100 events, every 10 s, and when an app goes to the background, up to 500 events per request. Beyond 10,000 queued events the oldest are dropped.
- A retryable failure keeps the events queued and pauses sends until the retry; only explicit `flush()` and `close()` send during the pause. Other failures drop the batch, except `413`: the request body is too large, so the SDK halves the batch and sends again, and drops only a single event that is too large.
- Every failed send (also a retryable one), rejected events with their `index`, `code`, and `message`, invalid input (also an invalid unit ID passed to `refresh`), and stored data that cannot be read go to an error handler. An error handler that throws does not stop the SDK.

## HTTP

- Base URL `https://sdk.tamiar.com`; SDKs MUST let it be overridden.
- `Authorization: Bearer <publishable key>` and `X-Tamiar-SDK: <package>/<version>` on every request.
- JSON in UTF-8 with camelCase fields. SDKs MUST ignore unknown fields so the API can add them.
- A `2xx` response that does not match [openapi.yaml](openapi.yaml), e.g. a missing field or an assignment whose keys break the key pattern, counts as a network error, like a proxy answering in place of the API.
- A request that takes over 30 s counts as a network error.
- Errors are `{ code, message, params?, fields? }`. Codes are stable; SDKs fall back on the HTTP status for unknown codes.
- Network errors, `408`, `429`, and `5xx` are retried with exponential backoff and full jitter, starting at 1 s and capped at 60 s. A `Retry-After` in whole seconds makes the wait at least that long, up to 24 h; other values are ignored. Other `4xx` responses are not retried.
- Waits use a monotonic clock, so changing the device time does not move retries.
- `/v1` only gains optional fields and endpoints. Breaking changes need `/v2`, and the API keeps `/v1` while released SDKs use it.

## Development

Requires [Bun](https://bun.sh).

```sh
bun install
bun run lint   # lint openapi.yaml
bun run fmt    # oxfmt
```
