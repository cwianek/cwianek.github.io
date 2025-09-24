---
layout: post
title: "How to implement your own Observable (mini Rx) in TypeScript"
categories: [javascript, rxjs, architecture]
tags: [rxjs, observable, reactive, typescript, angular]
excerpt: "Educational, minimalist Observable implementation in TypeScript: Observer, Subscription, teardown, map operator, fromEvent, interval."
---

Sometimes to really understand **RxJS / Observables**, it helps to build a micro implementation yourself. Below are the key concepts and a simple “mini Rx” code sample – not production ready, but great for learning.

<!--more-->

## Foundation: Push vs Pull

- Pull (iterators, functions): the consumer asks for the next value.
- Push (Promise, Observable): the source pushes values whenever it wants.
- Observable = many (0..n) next events + either complete or error.

## Interfaces (simplified)

```ts
export interface Observer<T> {
  next(value: T): void;
  error(err: any): void;
  complete(): void;
}

export type TeardownLogic = () => void;

export class Subscription {
  private closed = false;
  constructor(private teardown?: TeardownLogic) {}
  unsubscribe() {
    if (!this.closed) {
      this.closed = true;
      try { this.teardown && this.teardown(); } catch {}
    }
  }
}
```

## Observable class

```ts
export class Observable<T> {
  constructor(private _subscribe: (observer: Observer<T>) => TeardownLogic | void) {}

  subscribe(next?: (v: T) => void, error?: (e: any) => void, complete?: () => void): Subscription {
    const safeObserver: Observer<T> = {
      next: next || (() => {}),
      error: error || (() => {}),
      complete: complete || (() => {})
    };

    let teardown: TeardownLogic | void;
    try {
      teardown = this._subscribe(safeObserver);
    } catch (e) {
      safeObserver.error(e);
      return new Subscription();
    }
    return new Subscription(typeof teardown === 'function' ? teardown : undefined);
  }

  // Straightforward map operator
  map<R>(project: (value: T) => R): Observable<R> {
    return new Observable<R>(observer => {
      const sub = this.subscribe(
        v => {
          let mapped: R;
          try { mapped = project(v); } catch (e) { observer.error(e); return; }
          observer.next(mapped);
        },
        e => observer.error(e),
        () => observer.complete()
      );
      return () => sub.unsubscribe();
    });
  }

  // Simple pipe (illustrative, not feature complete)
  pipe<R>(...ops: Array<(src: Observable<any>) => Observable<any>>): Observable<R> {
    return ops.reduce((acc, op) => op(acc), this) as Observable<R>;
  }

  // Static helpers
  static of<T>(...values: T[]): Observable<T> {
    return new Observable<T>(observer => {
      for (const v of values) observer.next(v);
      observer.complete();
    });
  }

  static fromEvent<T = any>(target: EventTarget, eventName: string): Observable<T> {
    return new Observable<T>(observer => {
      const handler = (ev: any) => observer.next(ev);
      target.addEventListener(eventName, handler);
      return () => target.removeEventListener(eventName, handler);
    });
  }

  static interval(ms: number): Observable<number> {
    return new Observable<number>(observer => {
      let i = 0;
      const id = setInterval(() => observer.next(i++), ms);
      return () => clearInterval(id);
    });
  }
}
```

## Usage

```ts
// 1. Finite values
Observable.of(1, 2, 3)
  .map(x => x * 10)
  .subscribe(v => console.log('of =>', v), undefined, () => console.log('complete of'));

// 2. DOM events
const clicks$ = Observable.fromEvent<MouseEvent>(document, 'click')
  .map(ev => ({ x: ev.clientX, y: ev.clientY }));

const clickSub = clicks$.subscribe(pos => console.log('click at', pos));
// later: clickSub.unsubscribe();

// 3. Interval + transformations
const ticker$ = Observable.interval(500).map(i => i * 2);
const tickSub = ticker$.subscribe(v => console.log('tick', v));
setTimeout(() => tickSub.unsubscribe(), 2500); // unsubscribe after 2.5s
```

## Simple operator as a function (for pipe)

```ts
function filter<T>(pred: (v: T) => boolean) {
  return (src: Observable<T>): Observable<T> => new Observable<T>(observer => {
    const sub = src.subscribe(
      v => { if (pred(v)) observer.next(v); },
      e => observer.error(e),
      () => observer.complete()
    );
    return () => sub.unsubscribe();
  });
}

// Pipe example
Observable.interval(300)
  .pipe(
    s => s.map(x => x + 1),
    filter(x => x % 2 === 0)
  )
  .subscribe(v => console.log('even', v));
```

## What we skipped here

- Backpressure, multicasting, schedulers.
- Many safety guards (reentrancy, unsubscribing mid-next).
- Full RxJS API (hundreds of operators, test scheduler, marble testing).
- Higher‑order operator typing depth.

Still enough to understand:
- Why `subscribe` returns a `Subscription`.
- How `teardown` executes on `unsubscribe()`.
- That an operator is: create a new Observable, subscribe to the source, proxy/transform next/error/complete, provide cleanup.

## Minimal mental diagram

```
(source) --next--> [ operator ] --next--> (final observer)
                    | teardown |--> unsubscribe chain
```

## Comparison to RxJS

| Aspect | Mini | RxJS |
|--------|------|------|
| Operator support | Few | Huge ecosystem |
| Multicasting | Manual | Subject / share / connectable |
| Schedulers | None | Advanced |
| Time testing | Manual | Marble scheduler |
| Production stability | No | Yes |

Mini version = education, RxJS = production.

## Extensions to try yourself

1. Add `take(n)`.
2. Add `debounceTime(ms)` (setTimeout + reset).
3. Implement `Subject` (Observable + internal list of observers + `next`).
4. Implement a simple `merge` for two Observables.
5. Add a basic scheduler using `queueMicrotask`.

## Summary

Building a micro Observable teaches the essence of reactivity: composing sources, transforming streams, deterministic event propagation. Once you grasp this, the RxJS API becomes predictable—most operators are variations of “create new Observable, subscribe to source, transform signals, cleanup resources.”