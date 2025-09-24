---
layout: post
title: "Angular Signals: using fromObservable and toObservable – best practices"
categories: [angular, signals]
tags: [angular, signals, rxjs, fromObservable, toObservable]
excerpt: "Introduction to Angular Signals and how to correctly bridge with RxJS using fromObservable and toObservable."
---

Signals in Angular first appeared in Angular 16 as a **Developer Preview**. They provide fine‑grained reactivity based on dependency tracking, simplifying state handling in components compared to manually weaving RxJS streams + async pipe everywhere. In later versions (17, 18) the interop helpers (package `@angular/core/rxjs-interop`) matured. Always verify current docs because API status can evolve.

<!--more-->

## What do Signals give you?

- Deterministic dependency recalculation – only the parts that depend on changed sources update.
- A simpler mental model than deeply nested RxJS chains scattered across files.
- Cleaner integration with Change Detection (often fewer manual `async` pipes / `subscribe`).

## Bridges between RxJS and Signals

The package `@angular/core/rxjs-interop` offers:

- `toSignal(observable, options?)` – converts an Observable into a signal.
- `toObservable(signal)` – converts a signal into an Observable (when you must plug into existing RxJS pipelines / libraries).
- `fromObservable(observable, options?)` – an alternative, declarative name to create a signal from an Observable (emphasizes source intent).

## A common anti‑pattern

You create a signal from an Observable, then immediately convert it back to an Observable just to keep chaining RxJS operators.

```ts
import { Component, computed } from '@angular/core';
import { HttpClient } from '@angular/common/http';
import { map, switchMap } from 'rxjs/operators';
import { toSignal, toObservable } from '@angular/core/rxjs-interop';

@Component({
  selector: 'app-users',
  template: `
    <ul>
      <li *ngFor="let u of filteredUsers()">{{ u.name }}</li>
    </ul>
  `
})
export class UsersComponent {
  // (ANTI-PATTERN) RxJS -> signal first
  private users$ = this.http.get<any[]>('/api/users').pipe(
    map(list => list.filter(u => !!u.active))
  );

  users = toSignal(this.users$, { initialValue: [] });

  // (ANTI-PATTERN) Convert back to Observable only to keep using RxJS operators
  extra$ = toObservable(this.users).pipe(
    switchMap(list => this.http.get(`/api/details?count=${list.length}`))
  );

  // ... more pipes / subscriptions – paradigm hopping
  constructor(private http: HttpClient) {}
}
```

Problems:
- You bounce Observable -> Signal -> Observable.
- Harder to trace data flow.
- You lose the clarity of simple `computed` dependencies.

## Better approach: use `fromObservable` once, then build dependencies with `computed`

```ts
import { Component, computed } from '@angular/core';
import { HttpClient } from '@angular/common/http';
import { map } from 'rxjs/operators';
import { fromObservable } from '@angular/core/rxjs-interop';

interface User {
  id: number;
  name: string;
  active: boolean;
  score: number;
}

@Component({
  selector: 'app-users',
  template: `
    <h3>Active users ({{ activeCount() }})</h3>
    <ul>
      <li *ngFor="let u of sortedActive()">{{ u.name }} – {{ u.score }}</li>
    </ul>
    <p>Average score: {{ averageScore() }}</p>
  `
})
export class UsersComponent {
  // Single entry point Observable -> Signal
  private usersRaw = fromObservable(
    this.http.get<User[]>('/api/users').pipe(
      // light shaping still fine in RxJS if it clarifies intent
      map(list => list.map(u => ({ ...u, score: u.score ?? 0 })))
    ),
    { initialValue: [] as User[] }
  );

  // Dependent signals via computed – clean & declarative
  activeUsers = computed(() => this.usersRaw().filter(u => u.active));

  sortedActive = computed(() => [...this.activeUsers()].sort((a, b) => b.score - a.score));

  activeCount = computed(() => this.activeUsers().length);

  averageScore = computed(() => {
    const list = this.activeUsers();
    if (!list.length) return 0;
    return Math.round(list.reduce((acc, u) => acc + u.score, 0) / list.length);
  });

  constructor(private http: HttpClient) {}
}
```

Benefits:
- One-time conversion from RxJS into Signals world.
- Reactive derivations (counts, sorting, aggregations) are concise and cheap to maintain.
- Easy debugging – inspect signal dependency graph.

## When does `toObservable` still make sense?

- A component/service must expose an API as an Observable (legacy consumers, third‑party libs).
- You need heavy RxJS operator logic (timers, multicast specifics) that would be awkward or verbose in chained `computed` signals. Then: Signal source -> `toObservable(signal)` -> short RxJS pipeline -> optionally `fromObservable` back if the result is long‑lived in Signals.

## Minimal migration pattern from an existing stream

Old:
```ts
items$ = this.http.get<Item[]>('/api/items').pipe(
  map(xs => xs.filter(x => x.enabled)),
  shareReplay(1)
);
```
Migration:
```ts
items = fromObservable(
  this.http.get<Item[]>('/api/items'),
  { initialValue: [] as Item[] }
);
filtered = computed(() => items().filter(x => x.enabled));
```
If you need a side effect:
```ts
import { effect } from '@angular/core';

logEffect = effect(() => {
  console.log('Current count:', this.filtered().length);
});
```

## Best practices

1. Convert only once (Observable -> Signal) as close to the data source as possible.
2. Prefer `computed` over re-entering RxJS for simple synchronous derivations.
3. Treat `toObservable` as an escape hatch, not a default step.
4. Unit test signals by invoking them and checking values – no subscription boilerplate.
5. Avoid burying business logic in long RxJS chains when a few small `computed` signals are clearer.

## Summary

`fromObservable` and `toObservable` are interop bridges, not the goal. Use `fromObservable` to bring async sources into Signals, then layer transformations via `computed`. Reserve `toObservable` for moments you truly must rejoin the RxJS ecosystem.
