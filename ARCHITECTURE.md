# SATURN v1.0 Architecture

## Product

SATURN is a production-grade, general-purpose desktop AI agent. It accepts voice or text, routes requests between local and cloud AI, plans and executes computer tasks through controlled tools, verifies outcomes, recovers from failures, and communicates naturally.

## Core principles

- Agentic: plan and execute tasks, not only answer questions.
- Adaptive: observe results and re-plan when needed.
- Safe: AI never receives unrestricted OS access.
- Modular: major capabilities are replaceable.
- Hybrid: local and cloud AI coexist.
- Portable: no machine-specific paths or assumptions.
- Efficient vision: screen vision is activated only when needed.
- Local-first memory for v1.
- Extensible through a permission-aware plugin system.
- Verify actions before reporting success when verification is feasible.

## High-level architecture

```text
                         SATURN
                            |
             +--------------+--------------+
             |                             |
        SATURN CORE                  CONTROL CENTER
       background runtime                  UI
             |                             |
             +--------------+--------------+
                            |
                  Local authenticated API
                            |
        +-------------------+-------------------+
        |                   |                   |
      AI SYSTEM          AGENT SYSTEM        MEMORY
        |                   |                   |
   +----+----+       TASK ORCHESTRATOR       SQLite
   |         |               |              retrieval
 Local     Cloud             |
   |         |           TOOL SYSTEM
   +----+----+               |
        |          +---------+---------+
        |          |         |         |
        |       Windows   Browser    Files   Plugins
        |          |         |         |
        +----------+---------+---------+
                            |
                       VERIFICATION
                            |
                       Result / Error
                            |
                       Text / Voice
```

## Core runtime

SATURN Core remains active independently of the UI. It owns AI routing, conversations, task orchestration, tools, memory, permissions, notifications, logging, plugins, recovery, and verification.

The Control Center is a separate UI process. Closing it must not stop the Core.

## API

Core and Control Center communicate through a local authenticated API. For v1 the service is localhost-only. The interface is intentionally decoupled so future clients can include mobile or other desktop interfaces.

## Input

- Voice: microphone -> wake-word detection -> speech-to-text -> Core.
- Text: Control Center chat.
- Keyboard: global shortcut and text input.

## AI system

SATURN uses an AI provider abstraction. The rest of the system must not depend on a specific model vendor.

- Local AI: initially Ollama.
- Cloud AI: provider-independent adapter.
- Router: selects local/cloud based on complexity, privacy, availability, connectivity, latency, cost, and task type.

If cloud AI is unavailable, SATURN intelligently degrades to local capabilities and explains unavailable cloud-dependent features.

## Agent

SATURN uses hybrid planning + replanning:

```text
Request -> understand -> high-level plan -> execute step -> observe -> verify
                                                     |                |
                                                     +---- re-plan ---+
```

The Task Orchestrator manages task dependencies, priority, cancellation, retries, timeouts, and parallel independent work.

## Tools

AI must not directly execute arbitrary Python or shell commands. It emits structured tool calls. The tool pipeline is:

```text
AI -> structured tool call -> permission engine -> executor -> action -> verification -> result
```

Initial tool families include Windows, browser, files, developer tooling, and communication. Tools must be portable and avoid hard-coded user-specific paths.

## Vision

SATURN does not continuously monitor the screen. When visual understanding is necessary, it captures the required screen state, uses a vision model, performs the action, verifies the result, and releases vision resources.

## Memory

Conceptual layers:

- Short-term: current task and conversation context.
- Long-term: user-approved useful preferences, projects, and facts.
- Knowledge: documents and larger information sources.

For v1, persistent memory is local. SQLite is the base store; retrieval can be added behind a stable memory interface. Large-file storage is intentionally deferred.

## Security

Permissions are risk-based:

- Low: automatic execution when safe.
- Medium: context-dependent confirmation.
- High: explicit confirmation.
- Critical: strong confirmation every time.

Critical actions cannot be silently authorized by a broad prior permission. Examples include destructive file operations and security-sensitive system changes.

Secrets such as passwords, API keys, and tokens belong in a dedicated encrypted secrets vault and are not normal model memory.

## Plugins

Plugins expose tools and metadata through a versioned interface. Plugins have permissions, dependencies, configuration, lifecycle state, and auditability.

SATURN may generate a candidate plugin, but generated plugins must pass security checks and sandbox testing and require user approval before installation.

## Learning

SATURN stores structured operational experience such as successful actions, failures, recovery strategies, and user corrections. v1 does not autonomously modify model weights. Future model training is a deliberate development process using curated experience data.

## Verification and recovery

Tool actions should report outcomes. SATURN verifies results when feasible rather than assuming success. Failures trigger analysis and safe recovery attempts; if no safe recovery is available, SATURN asks the user.

## Personality

SATURN is intelligent, sarcastic, funny, and competent. Personality must never override safety, accuracy, permissions, or explicit user instructions.

## Notifications

Notifications are context-aware:

- Low priority: task queue.
- Needs attention: Windows notification.
- Important: notification plus voice.
- Dangerous: explicit confirmation UI.

SATURN should avoid notification spam.

## Environment detection

SATURN must support other users' machines. It should detect OS, CPU, GPU, RAM, storage, audio devices, browsers, applications, user directories, permissions, network state, and local AI availability. No machine-specific paths are permitted in production code.

## Distribution and updates

Development environments may require Python, Git, and developer dependencies. End users should eventually receive a packaged Windows application with first-run environment detection and configuration.

Updates use controlled automatic checking/downloading, release notes, prioritized security fixes, and rollback where practical.

## v1 milestones

1. Foundation: repository, configuration, logging, Core process.
2. Core <-> Control Center local API.
3. AI abstraction, local model, and router.
4. Agent planning, tools, verification, and recovery.
5. First Windows/file/browser tools.
6. Voice pipeline.
7. Security, permissions, and secrets vault.
8. Memory.
9. Plugin system.
10. Packaging and distribution.

## Engineering rule

This document is the architecture source of truth. Component implementations may evolve, but interfaces and security boundaries must be reviewed before changing them.
