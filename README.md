# Bruce Anwyl

### Hands-on Software Architect

I design and build software for complex business problems, with a particular interest in reliable transactional systems, integration, reusable components and thoughtful user interfaces.

I work across the stack, from architecture and data modelling to APIs, front-end applications and automated verification. I enjoy making difficult business rules explicit, testable and maintainable.

**PHP / Laravel · C# / .NET · React / Next.js / TypeScript · Flutter / Dart · SQL · Docker**

Available for software architecture, senior development and contract work. Fully remote preferred; open to travel.

---

## Selected projects

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/bruceanwyl/short-stays-showcase"><img src="https://raw.githubusercontent.com/bruceanwyl/short-stays-showcase/b0fc3a38dec60c7022808efca436c01f0fe38d8c/docs/screenshots/inventory.png" alt="Short Stays shared physical inventory calendar" width="100%"></a>
<h3><a href="https://github.com/bruceanwyl/short-stays-showcase">Short Stays</a></h3>
<b>Accommodation reservation and inventory engine</b><br>
Laravel · MariaDB · Next.js · React · shadcn/ui
<p>Shared inventory, transactional booking holds, effective-dated rates, versioned cancellation policies and property-scoped access. A synthetic two-hotel demo based on my previous accommodation architecture.</p>
<p><a href="https://github.com/bruceanwyl/short-stays-showcase/blob/b0fc3a38dec60c7022808efca436c01f0fe38d8c/backend/tests/Integration/ConcurrencyTest.php#L46-L93">Last-slot contention test</a> · <a href="https://github.com/bruceanwyl/short-stays-showcase/blob/b0fc3a38dec60c7022808efca436c01f0fe38d8c/backend/tests/Feature/PropertyAccessTest.php#L10-L39">Property isolation test</a></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/bruceanwyl/barcode_painter"><img src="https://raw.githubusercontent.com/bruceanwyl/barcode_painter/fe6f528bd984e408f1dfa1d28cb8e7d921fd6883/docs/screenshots/workbench.png" alt="Barcode Painter interactive desktop workbench" width="100%"></a>
<h3><a href="https://github.com/bruceanwyl/barcode_painter">Barcode Painter</a></h3>
<b>Object-oriented barcode rendering library</b><br>
Flutter · Dart
<p>Seven linear barcode formats, configurable canvas and rendering, and an interactive responsive workbench for desktop and mobile. Includes regression tests and independent decoding verification.</p>
<p><a href="https://github.com/bruceanwyl/barcode_painter/blob/master/docs/screenshots/workbench-mobile.png">Mobile workbench</a> · <a href="https://github.com/bruceanwyl/barcode_painter/blob/master/docs/verification.md">Verification</a></p>
</td>
</tr>
</table>

### [Worker Framework](https://github.com/bruceanwyl/worker-framework-demo)

**Configurable, recoverable background processing** · .NET 10 / C# / Docker

A modern reconstruction of my earlier configurable worker architecture. Two implementations of the same interface run independently through a shared pipeline, with atomic claims, persistent retry state, duplicate prevention, quarantine and restart recovery. The dashboard shows actual state transitions and durable job history.

**Evidence:** a ten-file demonstration produced four distinct JSON outputs, two duplicate claims and four quarantined inputs. The combined worker and state-machine solution passes 28 tests.

[Architecture](https://github.com/bruceanwyl/worker-framework-demo#architecture) · [Operations report](https://github.com/bruceanwyl/worker-framework-demo/blob/main/docs/demo-snapshot.html) · [Verification](https://github.com/bruceanwyl/worker-framework-demo/blob/main/docs/verification.md)

### [Finite State Machine](https://github.com/bruceanwyl/worker-framework-demo/tree/main/src/FiniteStateMachine)

**Reusable asynchronous event-driven component** · .NET 10 / C#

A dependency-free generic state machine with ordered asynchronous event processing, entry actions, cancellation and deterministic transitions. The same assembly underpins the Worker Framework and two independently runnable examples: a turnstile and a simulated connection watchdog.

```mermaid
flowchart LR
  T[Turnstile] --> F[Finite State Machine]
  C[Connection watchdog] --> F
  W[Worker Framework] --> F
```

[Example diagrams and traces](https://github.com/bruceanwyl/worker-framework-demo/tree/main/examples/StateMachineExamples) · [Independent tests (including 2,000 concurrent events)](https://github.com/bruceanwyl/worker-framework-demo/tree/main/tests/FiniteStateMachine.Tests) · [Original historical project](https://github.com/bruceanwyl/FiniteStateMachine)

---

## Selected open-source contributions

- **Moztopia Notifications:** [category-specific delivery preferences and Android channels](https://github.com/moztopia/moztopia-notifications/commit/7770b72b64bb544a407bf4571a712b5f943333c8); [MariaDB / MySQL index-name compatibility fix and regression test](https://github.com/moztopia/moztopia-notifications/pull/17) (merged).
- **barcode.flutter:** [colour and layout improvements](https://github.com/bigship/barcode.flutter/pull/16) (upstream contribution, not merged).
- **[intl_phone_number_input](https://github.com/bruceanwyl/intl_phone_number_input):** Adapted an existing Flutter phone-number control for a client mobile app, exposing its [country selector](https://github.com/bruceanwyl/intl_phone_number_input/commit/8e4b1716eaab973dd9b220e9bdd2e5ba06e80ce9) and [country model and provider](https://github.com/bruceanwyl/intl_phone_number_input/commit/e645236065f87dbf1b6a5c65795bb1e7a79bf83e) for custom integration and [preserving the supplied initial phone number](https://github.com/bruceanwyl/intl_phone_number_input/commit/5b2d3a529356d9c952696fd8c63e218aff473b2b). Changes retained in my fork; not submitted upstream.

## How I work

I favour clearly defined domain models, modular interfaces, explicit business rules and reproducible tests. I use AI-assisted development as part of my workflow, with architectural direction, review and validation remaining essential. The modern reservation and worker showcases reconstruct earlier designs using synthetic data; their documentation and tests show the implementation and its limitations.

