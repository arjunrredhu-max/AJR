# AJ Planner

A personal dashboard prototype that brings opportunities, deadlines, tasks and coursework into one place.

**My contribution:** Identified a fragmented workflow, defined requirements and navigation, directed the design and testing of the app, and iterated on the way information is organized and reviewed.

**Approach:** A local application with structured opportunity records, links, statuses and review workflows. I experimented with AI-assisted development and using a shared knowledge base as a reference across tools.

**Learning:** A feature is useful only when the information is accurate and easy to act on. Human review, traceable sources and keeping draft and submission states separate matter more than adding another automation.

**Status:** Personal-use prototype. No personal data or live integrations are included here.

## Agent monitoring: separating activity from configuration

As I began using multiple AI tools for research and development, I wanted one view of what was actually running instead of switching between separate apps. I directed an AI-assisted update to AJ Planner that adds an agent-monitoring page. Its scope is deliberately small: observe work and resource use, rather than granting agents broader permissions.

The monitoring design distinguishes three different things:

- **Recorded work:** actual tasks and delegated runs reported by the local orchestration tool, including their current status.
- **Available roles:** reusable instruction templates, which do not count as running agents.
- **Local resource use:** process-group CPU and resident memory sampled from the host operating system. These totals can double-count shared memory, so they are estimates, not cloud model usage or subscription quotas.

The implementation reads local status information without changing task state. Sampling is limited to when the page is visible; it avoids constant polling, and unavailable metrics are labelled rather than made up. AI assistants implemented the feature and tested the status reader, local resource sampler, role inventory, and renderer behavior for loading, refresh, and unavailable information. The signed local app update was installed with a rollback copy retained.

A useful next test is to start one supervised task, confirm the monitor shows the task as running, finish or cancel it, and confirm the state changes without any unrelated processes or application records being modified. This is a personal prototype; it does not provide universal monitoring of cloud agents or authorize them to act on my behalf.
