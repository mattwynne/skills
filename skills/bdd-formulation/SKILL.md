---
name: bdd-formulation
description: Use when writing or reviewing Gherkin scenarios, especially after discovering examples or edge cases that reveal a business rule
---

# BDD Formulation

Formulation is the craft of writing Gherkin that serves as
living documentation. Good scenarios are concrete examples
of business rules, not test scripts.

## Core Habit

When examples reveal a rule, make the rule visible in the
feature file: group related scenarios under a `Rule:` keyword
that states the rule they illustrate.

```gherkin
Rule: Changing delivery address replaces the previous delivery address

  Scenario: Customer updates the delivery address before dispatch
    Given an order for "Ada Lovelace" with delivery address "10 High Street"
    When the customer changes the delivery address to "42 Station Road"
    Then the order should have exactly one delivery address: "42 Station Road"
```

## BRIEF Check

From Seb Rose, scenarios should be:

- **B**usiness language: terms stakeholders understand.
- **R**eal data: vivid, concrete examples.
- **I**ntention revealing: say what matters, not how the UI works.
- **E**ssential: every line serves the rule.
- **F**ocused: one rule per scenario, short enough to read.

## Declarative Steps

Steps should say *what* the business does, in its own
words, not *how* someone drives the UI or the code.

**Declarative** (good): steps express business intent.

```gherkin
Given an order "A123" has been dispatched
When I archive dispatched orders
Then order "A123" should be archived
```

**Imperative** (bad): steps spell out mechanics.

```gherkin
Given I run "orders create A123"
And I run "orders dispatch A123"
When I run "orders archive --dispatched"
Then I run "orders list" and the output does not contain "A123"
```

Signs of imperative steps:

| Smell | What it looks like | Why it's bad |
|-------|--------------------|-------------|
| **Shell commands in steps** | `When I run "orders create ..."` | Steps are coupled to the CLI, not the domain |
| **Output parsing** | `Then the output contains "..."` | Tests the rendering, not the behaviour |
| **Multi-step mechanics** | Many steps to set up one domain state | The business rule is buried in noise |
| **UI/CLI navigation** | "I type", "I press", "I see" | Not domain language |
| **No domain nouns** | Generic words like "output", "command", "result" | The domain's language is absent |

The test, from the Cucumber docs: **would this wording need
to change if the implementation changed?** If yes, rewrite
the step with the domain's words. If the project keeps a
lexicon, use its terms (see the `ubiquitous-language`
skill).

## Guidelines

- Use `Rule:` for a business/domain rule, not an implementation mechanism.
- Keep scenario names as concrete examples of the rule, not restatements of it.
- If a scenario discovers a new rule, add or split out a new `Rule:` section.
- If a scenario appears to illustrate multiple rules, split it.
- Prefer several small `Rule:` groups over one long pile of loosely related scenarios.
- Carry one consistent narrative through a feature where possible.
- Put cross-cutting assertions, such as output or logging, on existing scenarios rather than in separate rules.

## Review Questions

- What rule does this scenario prove?
- Does the Example name add information beyond the Rule?
- Is every line essential?
- Is the data concrete and business-readable?
- Would any step's wording change if the implementation changed?
- Would a feature with no `Rule:` sections be clearer if its rules were extracted?

## Sources

- Cucumber docs, "Writing Better Gherkin" (cucumber.io/docs/bdd/better-gherkin/).
- "Declarative vs Imperative Gherkin Scenarios" (itsadeliverything.com).
