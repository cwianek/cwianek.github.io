---
layout: post
title: "Angular: Smart vs Dumb Components – designing for reusability"
categories: [angular, architecture]
tags: [angular, architecture, components, design]
excerpt: "Difference between smart (container) and dumb (presentational) components in Angular plus practical guidelines for designing highly reusable presentational components."
---

Separating components into **smart (container)** and **dumb (presentational)** is a simple pattern that yields big wins: higher reusability, easier tests, clearer data flow, and simpler migration to other reactive APIs (e.g. Signals).

<!--more-->

## Definitions

- **Smart (Container) Component**: Orchestrates data: fetches from services, combines streams, aggregates, maps, reacts to router changes or global state. It does not care about detailed UI markup—just passes data down and handles outgoing events.
- **Dumb (Presentational) Component**: Receives data only via `@Input()`, emits events via `@Output()`. No service / router / store calls. Zero domain logic—only UI + minor visual transformation. Easy to relocate or share across projects.

## Why bother?

- Reusability: The same presentational component can appear in a dashboard, modal, or lazy module.
- Testing: A dumb component is tested like a pure UI function: inputs -> DOM.
- Lower cognitive load: Domain logic doesn’t mix with markup.
- Easier refactoring: Changing how data is sourced (Signals, NGRX, TanStack Query) stays in the smart layer.
- Granular updates: In Angular 16+ signals + small presentational components = precise reactivity.

## Quick mental comparison table

| Aspect | Smart | Dumb |
|--------|-------|------|
| Data source | Services / store / router | `@Input()` |
| Emits events? | Handles & delegates | `@Output()` |
| Testing style | Mock dependencies | Simple DOM assertions |
| Reusability | Low/Medium | High |
| Dependencies | Many | Minimal |
| Role | Orchestration | Presentation |

## Design rules

1. Component starts “bloating”? Extract part of the UI into a dumb component.
2. No services in dumb components (exception: trivial pure helper is better as a pipe or pure function anyway).
3. Data flows down (Input), events bubble up (Output). Avoid two‑way `[(ngModel)]` if it obscures direction.
4. Data aggregation (joining sources) belongs in smart components.
5. Do not mutate inputs inside dumb components—clone if you must transform.
6. Dumb components may keep tiny local UI state (e.g. expanded panel) if it is not domain state.

## Directory structure (example)

```
src/app/
  features/
    users/
      containers/
        users-page/
          users-page.component.ts  (smart)
      components/
        users-table/
          users-table.component.ts (dumb)
        user-card/
          user-card.component.ts   (dumb)
  shared/
    components/ (generic dumb)
    ui/ (primitives: button, card, modal)
```

## Example with Signals (Angular 16+)

### Smart (container)
```ts
import { Component, computed, inject } from '@angular/core';
import { UsersService } from '../../data/users.service';
import { fromObservable } from '@angular/core/rxjs-interop';
import { map } from 'rxjs/operators';

@Component({
  selector: 'app-users-page',
  template: `
    <app-users-table
      [users]="activeSortedUsers()"
      [loading]="loading()"
      (refresh)="reload()"
      (selectUser)="onSelect($event)" />

    <app-user-card
      *ngIf="selectedUser()"
      [user]="selectedUser()"
      (close)="clearSelection()"/>
  `
})
export class UsersPageComponent {
  private svc = inject(UsersService);

  private reloadTrigger = fromObservable(this.svc.reload$, { initialValue: 0 });

  // Stream -> Signal (raw data)
  private usersRaw = fromObservable(
    this.svc.getUsersStream(),
    { initialValue: [] }
  );

  loading = computed(() => this.svc.loading()); // e.g. a signal exposed by the service

  activeSortedUsers = computed(() =>
    [...this.usersRaw().filter(u => u.active)].sort((a,b) => a.name.localeCompare(b.name))
  );

  selectedUser = computed(() => this.svc.selectedUser());

  reload() { this.svc.triggerReload(); }
  onSelect(userId: string) { this.svc.setSelected(userId); }
  clearSelection() { this.svc.clearSelected(); }
}
```

### Dumb (presentational) – table
```ts
import { Component, EventEmitter, Input, Output, ChangeDetectionStrategy } from '@angular/core';
import { User } from '../../data/user.model';

@Component({
  selector: 'app-users-table',
  template: `
    <div class="users-table">
      <button type="button" (click)="refresh.emit()" [disabled]="loading">Reload</button>
      <table *ngIf="!loading; else loadingTpl">
        <tr><th>Name</th><th>Status</th><th></th></tr>
        <tr *ngFor="let u of users">
          <td>{{ u.name }}</td>
          <td>{{ u.active ? 'ACTIVE' : 'INACTIVE' }}</td>
          <td><button (click)="selectUser.emit(u.id)">Select</button></td>
        </tr>
      </table>
      <ng-template #loadingTpl>Loading...</ng-template>
    </div>
  `,
  changeDetection: ChangeDetectionStrategy.OnPush
})
export class UsersTableComponent {
  @Input() users: User[] = [];
  @Input() loading = false;
  @Output() refresh = new EventEmitter<void>();
  @Output() selectUser = new EventEmitter<string>();
}
```

### Dumb – user card
```ts
import { Component, EventEmitter, Input, Output, ChangeDetectionStrategy } from '@angular/core';
import { User } from '../../data/user.model';

@Component({
  selector: 'app-user-card',
  template: `
    <article class="user-card">
      <header>
        <h3>{{ user?.name }}</h3>
        <button (click)="close.emit()">×</button>
      </header>
      <p>Status: {{ user?.active ? 'ACTIVE' : 'INACTIVE' }}</p>
    </article>
  `,
  changeDetection: ChangeDetectionStrategy.OnPush
})
export class UserCardComponent {
  @Input() user: User | null = null;
  @Output() close = new EventEmitter<void>();
}
```

## Anti‑patterns

- Dumb component calls an HTTP service – loses reusability.
- `@Output()` emits a high‑level semantic action (e.g. `saveAllAndNavigate`) – split into simpler events and let the smart layer compose them.
- Passing the whole application state as a giant object – prefer narrow, derived `@Input()` values.
- Mutating the input array (`this.users.push(...)`). Instead emit an event upward.

## Testing

- Dumb: DOM tests (Angular Testing Library / Jest) – provide Inputs, assert markup + emitted Outputs.
- Smart: Logic tests – mock services, assert computed signal values or public properties.

## Dumb component checklist

- Only `@Input()` / `@Output()` + tiny local UI state? ✔
- No services injected? ✔
- OnPush change detection? ✔
- Event names in verbs describing change: `changed`, `selected`, `closed`, `submitted`? ✔
- No domain/business calculations hidden inside? ✔

## Migrating a large existing component

1. Answer: Where do data come from? Who mutates them? What is pure display?
2. Extract UI regions into separate dumb components – initially only parameters, no logic.
3. Move data acquisition logic into a new smart container.
4. Replace local subscriptions with Signals + `fromObservable` if using RxJS.
5. Simplify Inputs – remove those derivable at the container level.

## FAQ: How many smart components per module?

As many as there are distinct “screens” / scenes aggregating multiple data sources. You may nest smaller smart containers (e.g. a sub-section doing its own reload) but do so deliberately.

## Summary

Separating smart and dumb components is not overhead—it is an investment. It enables smoother shifts in reactive technology, simpler testing, and agile refactoring. Start each new component as dumb; only when it needs orchestration, introduce a container.
