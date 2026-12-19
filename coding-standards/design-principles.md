# Design Principles

These are the design principles **that MUST be followed** whenever writing or modifying code, in any language.
They are about **structure**: how responsibilities are split, what each module knows, and how modules depend on each other. Language-specific style rules live in the language standards (e.g. `python-coding-standards.md`, `node-coding-standards.md`) and apply on top of this document.

**Always use when:**
- you are writing new code, in any language
- you are refactoring or restructuring existing code
- you are reviewing code

**NEVER use:**
- as a reason to restructure code you were not asked to touch. Apply these principles to the code you write or modify. If you spot a violation elsewhere, mention it, do not fix it unasked.

Examples below are in Python or TypeScript, but the principles are language-agnostic.

---

## 1. Single Responsibility

- [ ] Every class, module and function has **one reason to change**. If you need "and" to describe what it does, split it.
- [ ] Entry points (`main`, handlers, controllers, jobs) **only orchestrate**: they call collaborators in order and decide what happens on failure. They do not contain business logic, payload building, parsing or I/O details.
- [ ] Each collaborator owns one concern, e.g. *running the work*, *reporting status*, *talking to the queue*, *storing data*.

The following is BAD: one function fetches, processes, notifies and acknowledges.
```python
def handle(message):
    order = json.loads(message.data)
    if not order.get("id"):
        requests.post(f"{STATUS_URL}/orders/failed", json={"reason": "invalid"}, headers={"x-api-key": API_KEY})
        message.ack()
        return
    total = sum(i["price"] * i["qty"] for i in order["items"])
    db.collection("orders").document(order["id"]).set({**order, "total": total})
    requests.post(f"{STATUS_URL}/orders/{order['id']}/completed", headers={"x-api-key": API_KEY})
    message.ack()
```

GOOD: the entry point orchestrates, each collaborator owns one concern.
```python
class OrderHandler:

    def handle(self, message):

        try:
            result = self.processor.process(self.inbox.read(message))
            self.reporter.report(result)
            self.inbox.settle(message, result)

        except Exception as e:
            self.reporter.report_exception(e)
            self.inbox.settle_exception(message, e)
```

Note: the entry point owns what belongs to the *message* (ack/nack, status reporting). What belongs to the *work* (its events, its subprocess) is owned by the collaborator doing the work, not by the entry point (see §2 and §7).

**RED flags:**
- An entry module with many top-level functions, or a "main" function longer than a screen.
- A class or module named `Manager`, `Helper`, `Utils`, `Service` that does many unrelated things.
- The same function both computes something **and** reports/persists/sends it.

---

## 2. Information Hiding

A module exposes **what** it does, never **how** it does it. Callers must not need to know about URLs, credentials, file paths, bucket names, message envelopes, CLI flags, table layouts or internal data structures of another module.

- [ ] A component **loads its own configuration and credentials**. They are not read by the caller and passed down.
- [ ] Storage layout (paths, keys, collections, bucket names) is known **only** by the store that owns it.
- [ ] Wire formats (JSON envelopes, headers, message attributes) are parsed **only** by the adapter that receives them. The rest of the code receives domain objects.
- [ ] Never reach into another object's internals (`obj._client`, `obj.secrets["x"]`, `obj.config.db.url`). Ask the object for what you need through a method.
- [ ] Never configure a collaborator by **setting its fields from outside** after construction. Whatever it legitimately receives goes through the constructor or the method that uses it (see the injection rule below).
- [ ] A component's **internal resources** (streams, clients, subprocesses, threads) are created, started and closed **by the component itself**. A caller never creates, passes in or closes something only the callee uses: that is the callee's inner workings.
- [ ] Inject through the constructor **only what the caller legitimately owns or shares** (e.g. a queue the caller also uses). Never inject a resource just because the callee needs it.
- [ ] **Test seams**: a component may take an **optional parameter with a production default** for a collaborator it otherwise creates itself (e.g. `EventStream(task_id, ape=None)`, building its own client when `None`), so tests can pass a fake. Production callers never pass it.

BAD: the caller knows the bucket, the path layout and the file format.
```python
bucket = os.environ["PROJECT_ID"] + "-data"
blob = storage.Client().bucket(bucket).blob(f"orders/{order_id}/spec.json")
order = Order(**json.loads(blob.download_as_text()))
```

GOOD: the store hides all of it.
```python
order = OrderStore().get_order(order_id)
```

BAD: filtering another module's data instead of asking it for what you need.
```typescript
const all = await this.progressStore.listByUser(userId);
const completedIds = all.filter(p => p.status === "completed").map(p => p.moduleId);
```

GOOD: the store exposes intent.
```typescript
const completedIds = (await this.progressStore.findCompletedByUser(userId)).map(p => p.moduleId);
```

BAD: mutating a collaborator from outside.
```python
guard = ShutdownGuard()
guard.install()
...
guard.job_id = job_id        # the guard now depends on someone remembering to do this
guard.worker = worker
```

BAD: the Runner creates the Agent's event stream, passes it in and closes it. The Runner now knows the Agent streams events, and every exit path of the Runner must remember to close it.
```python
class Runner:

    def run(self, message):
        stream = EventStream(task_id)
        agent = Agent(stream)
        try:
            agent.run()
        finally:
            stream.close()
```

GOOD: the Agent creates the stream, uses it and ends it in its own `run()`. The Runner knows nothing about it.
```python
class Agent:

    def __init__(self, run_id, stream=None):      # `stream` is a test seam only
        self.stream = stream or EventStream(run_id)

    def run(self):
        with self.stream:
            ...

class Runner:

    def run(self, message):
        Agent(run_id).run()
```

**RED flags:**
- An object created by a caller only to be passed into another component, which the caller never uses itself.
- Secrets, tokens, URLs or paths passed as parameters between modules.
- The same environment variable read in more than one module.
- `obj.x = ...` on an object you did not create in the same scope, or access to `_private` members of another class.
- Raw dicts/JSON from an external system travelling deep into the code.

---

## 3. Intent-Revealing Interfaces (Facades)

- [ ] Wrap every external system (API, queue, database, CLI, cloud SDK) in a client/adapter whose methods are **named after intent**, not after the protocol.
- [ ] Callers never build request payloads, headers or command lines for another system.

BAD:
```python
client.post(f"/tasks/{task_id}", {"status": "ERRORED", "errorCode": "TIMEOUT", "message": msg})
```

GOOD:
```python
status_client.report_errored(task_id, error_codes.TIMEOUT, msg)
```

**RED flags:**
- Generic methods like `send(payload)`, `call(endpoint, body)`, `run(args)` used directly by business code.
- Shell commands or SQL strings built outside the adapter that owns them.

---

## 4. One Owner per Decision (Single Source of Truth)

- [ ] Every policy (retry or not, which status to report, which error is permanent) is decided **in exactly one place**.
- [ ] Derive decisions from **one canonical value** (e.g. an outcome/exit code, a status enum) rather than re-inspecting the situation in several places.
- [ ] Constants, enums and mappings are defined **once** and imported everywhere else.

BAD: the "should we retry?" rule is re-implemented in two places, and they drift.
```python
# in the handler
if isinstance(e, TimeoutError) or result.code == "TIMEOUT": message.ack()
# in the reporter
retryable = result.code in ("INFRA", "NETWORK") and not isinstance(e, TimeoutError)
```

GOOD: one mapping to an outcome, one policy on that outcome.
```python
RETRYABLE_OUTCOMES = {Outcome.INFRA_FAILURE, Outcome.INTERRUPTED}

def settle(self, message, outcome: Outcome):

    message.nack() if outcome in RETRYABLE_OUTCOMES else message.ack()
```

**RED flags:**
- The same `if / isinstance / switch` chain over outcomes appearing in more than one file.
- The same literal (status string, timeout, magic number) written in more than one place.
- Two flags that can contradict each other (e.g. `exit_code == OK` but `error_code == INFRA`), and different modules trusting different ones.

---

## 5. Errors: Typed, Translated at Boundaries, Handled in One Place

- [ ] Low-level code raises **specific, typed** exceptions (`OrderNotFoundError`, `MalformedMessageError`), never bare `Exception("...")` or error strings.
- [ ] At each **layer boundary**, translate foreign errors into the layer's own domain errors (e.g. a storage `ValueError` becomes `MalformedOrderError`). Keep the original as the cause and keep a useful message.
- [ ] **Do not handle errors where you cannot decide what to do.** Let them propagate. The top-level orchestrator is the single place that decides the consequences (report, retry, exit code).
- [ ] Never swallow an exception silently. If you catch it, you either translate and re-raise, or you fully handle it (and log it).
- [ ] **Cleanup and re-raise is allowed.** Catching to clean up your own resources and re-raising unchanged (`raise`, not `raise e`) is not handling the error. When the cleanup needs the outcome (e.g. ending a stream with the exit code), derive it with the shared mapping (`exit_code_from_exception`), never by re-implementing the decision. The top level still decides ack/nack, status and the exit code.
- [ ] Know which errors your language does **not** catch with a generic handler (e.g. Python `SystemExit`/`KeyboardInterrupt` are not `Exception`) and handle them deliberately.

BAD: every failure point reports and returns on its own.
```python
try:
    repo = clone(url)
except CloneError:
    reporter.report_errored(task_id, "CLONE_FAILED")
    return 30
try:
    run(repo)
except RunError:
    reporter.report_errored(task_id, "RUN_FAILED")
    return 20
```

GOOD: inner layers translate and raise, the top decides.
```python
# inner layer
try:
    repo = self.git.clone(url)
except BranchNotFoundError as e:
    raise WorkerException(error_codes.BRANCH_NOT_FOUND) from e

# top level (the only place deciding consequences)
except Exception as e:
    exit_code = exit_code_from_exception(e)
    self.reporter.report_exception(task_id, e)
```

**RED flags:**
- `except Exception: pass` or a catch that only logs and continues as if nothing happened.
- Reporting/acking/exiting from several layers for the same failure.
- Exceptions without a message, or translated without keeping the cause (`from e` / `{ cause }`).

---

## 6. Dependency Direction and Package Structure

- [ ] Organise packages **by concern** (`api/`, `storage/`, `queue/`, `model/`, `git/`), not by kind (`helpers/`, `classes/`).
- [ ] Dependencies point **inwards**: entry point → orchestration → domain/core → model. Adapters (API clients, stores, queue) depend on the model, never the other way round.
- [ ] `model/` (data classes, enums, error codes, domain exceptions) imports **nothing** from infrastructure.
- [ ] Nothing imports the entry module (`main`). Shared constants live in a config/model module.
- [ ] **No circular imports.** If two modules need each other, a third concept is missing: extract it.
- [ ] `util/` / `utils/` holds only generic, domain-free helpers. Domain policy (what to retry, what to report) does not belong there.
- [ ] Adapters do not depend on each other unless that is their job (e.g. the database store must not call the git client).

**RED flags:**
- `from app.main import SOMETHING` anywhere.
- A model/enum file importing a queue, HTTP or cloud client.
- An import placed inside a function "to avoid a circular import".

---

## 7. Ownership and Lifetime

Complements §2: who owns a resource, and when it must be released.

- [ ] Ask what a resource is **bound to**. The *run* (e.g. the Agent: its events, its subprocess) or the *message* (e.g. the Runner: ack/nack, task status). The component the resource is bound to owns it.
- [ ] The owner closes its resources on **every** exit path (normal return, early return, exception, `SystemExit`) in **one** place: a wrapper around the body, `try/finally` or a context manager. Never once per `return`.

BAD: closing repeated on each exit path, so one forgotten path leaks the resource.
```python
def run(self):
    if not self.prepare():
        self.stream.close()
        return
    try:
        self.execute()
    except Exception:
        self.stream.close()
        raise
    self.stream.close()
```

GOOD: one place, all paths.
```python
def run(self):
    with self.stream:
        if not self.prepare():
            return
        self.execute()
```

**RED flags:**
- More than one `close()` / `stop()` / `end()` for the same resource in one function.
- A resource released by a component other than the one that uses it.

---

## 8. Keep It Lean

- [ ] **Delete** dead code, unused modules, unused imports and unused constants. Do not leave them "just in case".
- [ ] Do not build abstractions, options or extension points that nothing uses yet (YAGNI). Introduce them when a second real use appears.
- [ ] Do not duplicate code to avoid touching an existing module: extend or extract.
- [ ] Docstrings / comments describe **current** behaviour. When you change behaviour, update every docstring and comment that mentions it, including in other modules.

**RED flags:**
- A module that nothing imports.
- Comments or docstrings referring to functions, flags or flows that no longer exist.
- Parameters that are always passed the same value.


