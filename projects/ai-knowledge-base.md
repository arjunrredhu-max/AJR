# Shared AI knowledge base

An experiment in making information available consistently across several AI-assisted workflows instead of rebuilding context every time.

**My contribution:** Defined a shared structure for study material, project notes, career opportunities and reusable instructions. Directed integration of a personal knowledge vault with AI tools, and tested retrieval and handoffs as projects changed.

**Approach:** Structured Markdown notes in Obsidian, clearly labelled source material, project checklists, and explicit distinction between completed work and work that still needs review.

**Learning:** Retrieval is only as reliable as the underlying information. Provenance, current status and careful handling of private material matter.

**Status:** Personal-use system. Vault data, private conversations and configuration are not published.

## Design at a glance

The key design choice is to share approved context rather than share an entire private workspace with every assistant.

```text
Scoped request + relevant source notes
                 |
          Select a workflow
                 |
      Research or draft a result
                 |
      Check evidence and status
                 |
         Return for review
```

A result should distinguish a verified finding, a draft that needs review, and a blocked task. An assistant's access to a workflow definition does not prove that its model or tools can run it.

## Validation and next steps

Recent AI-assisted setup work verified local workflow definitions and produced public-source research handoffs for review. The next milestone is demonstrating an end-to-end handoff between native editor agents without manual copying. That integration is not yet verified.

A repeatable acceptance checklist for that milestone:

- Use a small fictional task with no personal information.
- Give two independent, read-only checks to separate workers. Each should return a finding with its evidence.
- Have the lead consolidate the findings into one review document and read it back. Keep a single writer to avoid conflicting edits.
- Compare the result against the original task and a sequential run. Check whether the computer stays responsive.
- Record failures, missing permissions and unavailable providers explicitly; do not report an unfinished task as complete.

This checklist documents a proposed test, not a claim that it has already passed. The architecture description and checklist were prepared with AI assistance. No implementation files or private workspace content are included.
