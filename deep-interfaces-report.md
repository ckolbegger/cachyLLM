# Deep Interfaces: A Comprehensive Report

This report defines the concept of deep interfaces as introduced by John Ousterhout, traces its evolution, and provides actionable guidance for design, implementation, and testing. The content is structured to serve as source material for an AI coding assistant to later generate a SKILL.md file with progressive disclosure, automating deep interface design and implementation.

---

## 1. Core Concept and History

### 1.1 Defining the Deep Interface

A **deep interface** is the public surface of a **deep module**: a module whose interface is dramatically simpler than its implementation. The interface hides substantial complexity and provides a small set of powerful, general-purpose operations that feel intuitive to its consumers. Conversely, a **shallow interface** exposes many small methods, requires the caller to orchestrate details, and offers little abstraction over the underlying implementation.

The value of depth lies in reducing cognitive load: the user thinks in terms of _what_ needs to happen, not _how_ the system makes it happen. The implementor, meanwhile, can evolve the internals without forcing users to change their code.

### 1.2 Historical Evolution

- **2014 – Initial Identification:** John Ousterhout, a professor at Stanford and creator of the Tcl language, introduced the terms "deep module" and "shallow module" in a talk titled "A Philosophy of Software Design" (later expanded into a book). He observed that many systems suffer from "classitis" – breaking programs into too many tiny classes with trivial methods, leading to interfaces that are complicated but do very little.
- **2018 – Book Publication:** *A Philosophy of Software Design* by Ousterhout solidified the concept. He formalized the **cost of an interface**: it includes the time to learn the interface, the mental effort to compose calls, the surface area for bugs, and the effort required to change the implementation later. A deep interface minimizes that cost.
- **Adoption in Modern Stacks:** The philosophy influenced API design across libraries, frameworks, and microservices:
  - **React Hooks:** `useState` and `useEffect` provide a simple, declarative interface that hides complex state lifecycle, subscriptions, and batching.
  - **Stripe's API:** Resources like `PaymentIntent` encapsulate the entire payment flow behind a handful of endpoints, while internally orchestrating risk, banking, and compliance.
  - **Rust's Iterator trait:** A single `next()` method hides a vast array of adapters, lazy evaluation, and zero-cost abstractions.
  - **Cloud SDKs (AWS S3 SDK):** `Upload(file, bucket)` methods hide multipart uploads, retry logic, encryption, and integrity checks.

The industry shift from microservices with orchestration-heavy APIs toward "intent-based" or "declarative" interfaces is a direct manifestation of the deep interface principle: define what you want, not how to achieve it.

---

## 2. Designing Deep Interfaces

This section provides concrete do's and don'ts, scoping guidelines, and examples. This material is ideal for the **Design** portion of a SKILL.md.

### 2.1 The Golden Rule of Deep Interface Design

> **Design the interface for the user's problem, not for the implementor's convenience.**

Ask: "If I were the only user of this module, what is the smallest set of operations I would need to solve my actual tasks?" Then hide everything else.

### 2.2 Do's and Don'ts with TypeScript Examples

#### 2.2.1 Do: Provide coarse-grained, intent-based operations

A deep interface gives the caller a clear, goal-oriented operation that internally orchestrates many steps.

**Example (TypeScript): A cache that fetches, stores, and refreshes automatically.**

```typescript
// Deep interface: one function hides all caching complexity.
interface DeepCache {
  get<T>(key: string, loader: () => Promise<T>, ttlMs?: number): Promise<T>;
}

// Implementation details hidden: in-memory store, expiration sweeper, deduplication of in-flight requests.
```

The caller simply says what data they need and provides a fallback loader; the cache handles freshness, deduplication, and storage.

#### 2.2.2 Don't: Expose a "shallow" set of tiny primitives that force the caller to orchestrate

A shallow interface requires the caller to manage coordination, check preconditions, and perform multiple steps for a single logical operation.

**Example (TypeScript): The same caching task using a shallow interface.**

```typescript
// Shallow interface: many low-level methods the caller must chain.
interface ShallowCache {
  get(key: string): Promise<string | undefined>;
  set(key: string, value: string, ttlMs: number): Promise<void>;
  has(key: string): Promise<boolean>;
  delete(key: string): Promise<void>;
  acquireLock(key: string): Promise<boolean>;
  releaseLock(key: string): Promise<void>;
}
```

A user who wants a "get-or-load" must write:

```typescript
let value = await cache.get(key);
if (value === undefined) {
  const locked = await cache.acquireLock(key);
  if (locked) {
    value = await fetchFromSource();
    await cache.set(key, value, 5000);
    await cache.releaseLock(key);
  } else {
    // retry logic…
  }
}
```

This pushes implementation concerns (locking, race conditions) onto every consumer, violating the deep interface principle.

#### 2.2.3 Do: Use sensible defaults and optional configuration

Deep interfaces hide decisions that most users don't need to control, while allowing power users to tune when necessary.

```typescript
interface FileReader {
  read(path: string, options?: { encoding?: string; maxRetries?: number }): Promise<string>;
}

// Default: UTF-8, 3 retries. The caller only specifies what deviates.
```

#### 2.2.4 Don't: Leak implementation details through the interface

Avoid exposing exceptions, states, or data structures that are purely internal.

**Shallow leak:**

```typescript
interface PaymentService {
  processPayment(amount: number): Promise<void>;
  // Leaks internal queue name
  getDeadLetterQueueName(): string;
  // Forces caller to understand transaction ID format
  reconcileTransaction(txId: InternalTransactionId): void;
}
```

Instead, a deep interface would offer a single `processPayment` that handles all reconciliation internally and raises a single, high-level `PaymentFailedError` if needed.

#### 2.2.5 Do: Design for the common case; make the uncommon case possible

The interface should be optimized for the 90% usage, with escape hatches that don't complicate the primary path.

```typescript
// 90% case: just give me a parsed, validated config.
interface ConfigLoader {
  load<T>(schema: ZodSchema<T>): Promise<T>;
}
// Escape hatch: advanced user can pass custom fetcher.
interface ConfigLoader {
  load<T>(schema: ZodSchema<T>, source?: ConfigSource): Promise<T>;
}
```

#### 2.2.6 Don't: Make the interface abstract and generic beyond usefulness

Generics are powerful but can create shallow interfaces if they force the caller to specify type details that are not meaningful.

**Shallow generic abuse:**

```typescript
interface Repository<T, ID, Query, Result, Scope> {
  findById(id: ID): Result;
  search(query: Query, scope: Scope): Result[];
}
```

Most callers only need `getById` and `searchByExample`. Extra type parameters add cognitive load without value.

### 2.3 Setting Scope: What Belongs in a Deep Interface?

Deciding the boundary of a deep interface is the hardest part of design. Use these heuristics:

1. **Identify the core abstraction.** What "thing" does the module represent? The interface should expose only operations that are intrinsic to that abstraction's essence.  
   *Example:* A `TemperatureSensor` abstraction exists to provide the current temperature. It should not expose calibration data, connection retry policies, or hardware serial numbers.

2. **Group co-occurrent behaviors.** If two operations are almost always called together in a sequence, combine them into one.  
   *Example:* `open()`, `read()`, `close()` → `readFile()`.

3. **Apply the "what vs. how" test.** For each candidate method, ask: "Does this tell the module *what* to achieve or *how* to achieve it?" Only *what* methods belong on the interface; *how* methods are implementation details.

4. **Limit the interface to one layer of abstraction.** If you find yourself mixing high-level business verbs and low-level infrastructure commands, split them. A deep interface should be coherent.  
   *Example:* A `PaymentGateway` interface should not contain both `chargeCustomer()` and `retryHttpRequest()`.

5. **Separate orthogonal concerns.** Functionality that can vary independently or be used in completely different contexts likely belongs in a separate deep interface.  
   *Example:* Logging, metrics, and audit trails are separate deep interfaces (`Logger`, `MetricsRecorder`, `AuditTrail`), not methods bolted onto a `ShoppingCart`.

**Decision flowchart for scoping:**

```
Is this function an essential operation of the module's abstraction?
├── No → Exclude (maybe a separate module)
└── Yes → Does it require the caller to understand internal mechanisms?
    ├── Yes → Redesign to hide those mechanisms
    └── No → Keep (deep interface candidate)
```

---

## 3. Implementing Deep Interfaces

The implementation of a deep interface must preserve its simplicity while handling all the hidden complexity. This section is ideal for the **Implementation** part of a SKILL.md.

### 3.1 Separation of Concerns During Implementation

Because the interface is simple but the implementation is complex, there's a risk that the implementing class becomes a monolithic "god object." To avoid that, apply these internal separation patterns:

1. **Facade + Strategy/Policy:** The deep interface acts as a facade that delegates to internal, pluggable strategies. The facade never contains logic; it only coordinates.

   ```typescript
   class DeepCacheImpl implements DeepCache {
     constructor(
       private store: CacheStore,
       private lockManager: LockManager,
       private metrics: Metrics
     ) {}
     async get<T>(key: string, loader: () => Promise<T>, ttl?: number): Promise<T> {
       // Coordination only
     }
   }
   ```

   Each internal component (`CacheStore`, `LockManager`) has its own deep interface, but they are invisible to the outer consumers.

2. **Internal Modules Are Not the User's Problem:** Keep all internal classes, interfaces, and utilities strictly within the module's encapsulation boundary (e.g., not exported from a package). Use package-level visibility (if available) or `internal` directory conventions.

3. **Avoid Leaking Implementation Through Configuration:** If the implementation has multiple strategies, the deep interface should not force the user to choose one through a complex options object. Instead, the implementation selects the best strategy automatically based on simple, high-level hints.

   ```typescript
   // Deep: user specifies intent, not strategy.
   interface FileUploader {
     upload(file: File, options?: { priority?: 'speed' | 'cost' }): Promise<URL>;
   }
   ```

   Internally, the uploader switches between multipart upload, direct put, or chunked transfer without exposing those terms.

4. **Error Handling:** Map all internal exceptions to a small set of high-level, meaningful errors. Never expose stack traces, vendor-specific error codes, or HTTP statuses directly (unless the interface's purpose is low-level networking, in which case the abstraction is different).

### 3.2 Possible Separation of Concerns Issues

- **Issue 1: Implementation bleeding through the interface.** A deep interface that exposes a listener or callback for internal events (e.g., `onItemEvicted`) may force the user to understand internal caching algorithms. *Mitigation:* Only expose such hooks if the event is a core part of the abstraction (e.g., a cache with TTL might legitimately expose `onExpiry`, but think twice).
- **Issue 2: Testing impedance mismatch.** A deep interface with a huge hidden implementation can be hard to test because the internal pathways are invisible. This is by design, but requires a testing approach that treats the module as a whole (see Section 3.3).
- **Issue 3: Internal coupling via shared mutable state.** When coordinating multiple internal components, avoid allowing them to share mutable state that isn't synchronized through the facade. Use message passing or immutable data structures internally.
- **Issue 4: The deep interface becomes a bottleneck for extensibility.** If the internal complexity is entirely sealed, users who need a slightly different behavior cannot hook in. Solve this with *internal* extension points that are *not part of the public interface*, but can be injected via a separate "internal plugin API" used during assembly only (constructor injection).

### 3.3 Best Practices for Testing Deep Interfaces

Testing a deep module requires a shift from unit-testing every internal class to **specification testing** via the public interface.

1. **Test the contract, not the implementation.** Write tests that invoke the deep interface in realistic scenarios and assert high-level outcomes. Avoid mocking internal dependencies unless they are non-deterministic (e.g., time, network).
2. **Design tests around user stories.** Each test should represent a user's goal: "Given a cache that is empty, when I request a value, it loads and stores it." Achieve this through the single deep method.
3. **Use integration/functional tests as the primary verification.** Because the interface hides so much, unit tests of internal classes offer low confidence. Instead, run the module in a test harness with controlled external dependencies (real filesystem, embedded database, in-memory network).
4. **Simulate failure modes through the facade's boundaries.** Inject faults by making the loader throw, the store fail, or the lock hang. The interface's promise must hold under all conditions – e.g., a `get()` must never leave a stale lock.
5. **Test the hidden complexity via property-based testing.** Provide random sequences of operations on the interface and assert invariants (e.g., cache size never exceeds a limit, returned data is always consistent with the loader's latest value).
6. **Avoid testing internal classes directly.** If you find yourself needing to test an internal strategy in isolation, refactor it into a separate deep module with its own public interface, and then test that module via its interface. This ensures that all complexity remains covered by interface-level tests.
7. **Benchmark for performance regressions.** A deep interface's implementation may become slower over time. Establish a suite of benchmarks that run the interface's main operations, and fail if performance degrades beyond a threshold. This ensures the "depth" doesn't come at the cost of hidden bottlenecks.

---

## 4. Source Material for AI-Assisted Design and Implementation

The following distilled guidelines are structured to let an AI coding assistant build a progressive, step-by-step SKILL.md for automating deep interface design and implementation.

### 4.1 Design Stage Instructions

When given a user request for a new module, the assistant should:

1. **Elicit the core user goal:** "What one thing must this module enable?"
2. **Propose a name and a single-operation interface** that fulfills that goal with maximum simplicity.
3. **Expand the interface only if needed:** add one method at a time, justifying each by a distinct user task.
4. **Apply the scoping questions:** Is this function essential to the abstraction? Does it require the user to understand internals? If yes, redesign.
5. **Validate depth:** For each method, list the internal complexity it hides (e.g., caching, retries, parsing, coordination). If the list is empty, the interface is shallow and should be rejected or merged with another.
6. **Produce a final TypeScript interface** with JSDoc comments that describe the *what* without ever mentioning *how*.

### 4.2 Implementation Stage Instructions

After design is approved, the assistant should:

1. **Create an internal module structure:** facade + independent internal collaborators, each with its own deep interface (not exported).
2. **Implement the facade** as a pure orchestrator.
3. **Implement internal collaborators** following the same deep module rules.
4. **Map all internal exceptions** to a minimal set of public errors.
5. **Generate tests** that:
   - Cover the primary success path.
   - Cover critical failure modes triggered via the public interface.
   - Use real (or realistic) implementations of external dependencies (files, HTTP, timers) with fault injection wrappers.
   - Never import internal modules directly.
6. **Provide a performance benchmark** skeleton for the main operation.

### 4.3 Progressive Disclosure in a SKILL.md

A future AI assistant can sequence these guidelines into a SKILL.md that:

- **Level 1:** Asks for a high-level problem description and generates a single-method deep interface candidate.
- **Level 2:** Upon approval, expands to optional configuration and error types, while applying do's/don'ts.
- **Level 3:** Generates the internal architecture, facade class, and stubs for internal modules.
- **Level 4:** Produces a full test suite and benchmark.

The report above provides all the conceptual and practical content needed to author those steps precisely.
