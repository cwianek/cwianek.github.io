---
layout: post
title: "Reactive State in Angular with RxJS: the scan + operations pattern"
categories: [angular, rxjs, architecture]
tags: [angular, rxjs, state, scan, architecture, streams]
excerpt: "How to manage state reactively in Angular using an operations stream + scan pattern (Redux-like) with RxJS."
---

Reactive state management in Angular does not always require a heavyweight library. A powerful minimalist approach is to model state as a **reduced stream of operations**: push pure transformation functions into a subject, and fold them into the current state with `scan`. This post explains the pattern using a message/thread example, shows pitfalls, and modern refinements.

<!--more-->

## Core idea

1. Represent state as a single immutable (or effectively immutable) value (e.g. `Message[]`).
2. Represent every change as an *operation function*: `(prev: State) => State`.
3. Emit those operations into an `updates` stream.
4. Accumulate them with `scan` to produce the evolving state stream (`messages`).
5. Derive read‑only slices or filtered views with pure operators / selectors.

This mirrors the essence of Redux / Elm, but stays 100% RxJS.

## Original (classic) implementation

Simplified from the example you provided (legacy RxJS style):

```ts
@Injectable()
export class MessagesService {
  newMessages = new Subject<Message>();            // emits each new message once
  updates = new Subject<(msgs: Message[]) => Message[]>();

  // action streams
  create = new Subject<Message>();
  markThreadAsRead = new Subject<Thread>();

  // accumulated state
  messages: Observable<Message[]> = this.updates.pipe(
    scan((acc, op) => op(acc), [] as Message[]),
    shareReplay({ bufferSize: 1, refCount: true })
  );

  constructor() {
    // map each created message to an operation
    this.create.pipe(
      map(message => (msgs: Message[]) => [...msgs, message])
    ).subscribe(this.updates);

    // newMessages feeds create
    this.newMessages.subscribe(this.create);

    // mark all messages in a thread as read
    this.markThreadAsRead.pipe(
      map(thread => (msgs: Message[]) => msgs.map(m => (
        m.thread.id === thread.id ? { ...m, isRead: true } : m
      )))
    ).subscribe(this.updates);
  }

  addMessage(message: Message) { this.newMessages.next(message); }

  messagesForThreadUser(thread: Thread, user: User): Observable<Message> {
    return this.newMessages.pipe(
      filter(m => m.thread.id === thread.id && m.author.id !== user.id)
    );
  }
}
```

Key aspects:
- `updates` is the single point where mutations are described.
- `scan` materializes the canonical state sequence.
- Each action stream (`create`, `markThreadAsRead`) is converted into a pure *operation*.

## Why not push partial arrays directly?

Pushing raw mutated arrays encourages scattered mutation logic. By centralizing changes as pure functions:
- Ordering is explicit (FIFO in stream order).
- Time travel / replay is trivial (re-run the operations).
- Testing is easy: feed operations into `scan` manually.

## Designing operations

Keep operations pure. Return new arrays / objects (`{ ...m }`). Avoid in‑place mutation unless you control all consumers and performance is critical.

Bad (mutable):
```ts
map(thread => (msgs: Message[]) => {
  msgs.forEach(m => { if (m.thread.id === thread.id) m.isRead = true; });
  return msgs; // mutated in place
});
```
Better (immutable):
```ts
map(thread => (msgs: Message[]) => msgs.map(m =>
  m.thread.id === thread.id ? { ...m, isRead: true } : m
));
```

## Modern refinements (Angular 16+ / RxJS 7+)

1. Use `signalFromObservable` (or `fromObservable`) + computed signals if you want push -> template binding with minimal overhead.
2. Co-locate **action creators** for clarity.
3. Use `exhaustMap`, `switchMap`, etc. upstream when loading remote data before turning results into operations.

### With a BehaviorSubject for simpler imperative reads

If you occasionally need synchronous access (e.g. `getSnapshot()`), pair the stream with a `BehaviorSubject` sink:

```ts
private _messages$ = new BehaviorSubject<Message[]>([]);
messages$ = this._messages$.asObservable();

constructor() {
  this.updates.pipe(
    scan((acc, op) => op(acc), [] as Message[])
  ).subscribe(this._messages$);
}

getSnapshot(): Message[] { return this._messages$.value; }
```

### Integrating with Signals

```ts
import { fromObservable } from '@angular/core/rxjs-interop';
messagesSignal = fromObservable(this.messages$, { initialValue: [] });

totalUnread = computed(() => this.messagesSignal().filter(m => !m.isRead).length);
```

Signals become a *view layer lens* over the RxJS state engine.

## Adding new actions

Pattern for a new action (e.g. delete a message):
```ts
delete = new Subject<string>(); // message id

this.delete.pipe(
  map(id => (msgs: Message[]) => msgs.filter(m => m.id !== id))
).subscribe(this.updates);
```
No changes elsewhere—scales linearly.

## Error handling

Actions that involve HTTP:
```ts
loadThread = new Subject<string>();

this.loadThread.pipe(
  switchMap(threadId => this.api.fetchThread(threadId).pipe(
    map(messages => (state: Message[]) => mergeThread(state, threadId, messages)),
    catchError(err => of((state: Message[]) => state)) // noop op on error
  ))
).subscribe(this.updates);
```
Return a no‑op operation on error so the `scan` chain never breaks.

## Testing

```ts
it('accumulates messages', () => {
  const ops = [
    (s: Message[]) => [...s, { id: '1', text: 'A' } as Message],
    (s: Message[]) => [...s, { id: '2', text: 'B' } as Message]
  ];

  const result = ops.reduce((acc, op) => op(acc), [] as Message[]);
  expect(result.map(m => m.id)).toEqual(['1','2']);
});
```
Pure operations = trivial unit tests.

## Comparison with state libraries

| Aspect | scan + ops | NgRx | Signals only |
|--------|------------|------|--------------|
| Boilerplate | Low | Medium/High | Low |
| Tooling (DevTools) | Manual | Rich | Emerging |
| Time travel | Manual replay | Built-in | Manual |
| Ecosystem | Generic RxJS | Large | Growing |

Use this pattern when:
- You want minimal dependencies.
- State shape is modest / medium complexity.
- You value explicit transformation history.

Consider NgRx / NGXS / Akita when:
- You need structured devtools, entity adapters, effects layers.
- Team familiarity is high and consistency matters across large codebases.

## Common pitfalls

| Pitfall | Fix |
|---------|-----|
| Mutating existing objects | Return new copies (`{ ...obj }`). |
| Multiple unrelated update subjects | Single `updates` funnel; derive specializations via operators. |
| Leaking subscriptions | Centralize `.subscribe` in the service; expose cold observables outward. |
| Overusing subjects for reads | Expose `Observable` only; keep `Subject` private. |
| Mixing concerns (business logic in components) | Push logic into operation creators in services. |

## Migration checklist

1. Identify current imperative mutations.
2. Wrap each mutation as `(state) => newState`.
3. Introduce a single `updates` subject.
4. Replace direct writes with `updates.next(op)`.
5. Add `scan + shareReplay` to derive canonical state.
6. Add selectors (pure operators / signals) for UI.
7. Remove obsolete local caches.

## Summary

The operations + `scan` pattern gives you:
- Deterministic, replayable state evolution.
- Isolation of side effects before pure accumulation.
- Simple extension via new action streams.
- Easy interop with Signals or any other layer.

Start small: wrap one stateful service this way, extract pure operations, then layer derivations. You gain discipline and observability without committing to a full framework.