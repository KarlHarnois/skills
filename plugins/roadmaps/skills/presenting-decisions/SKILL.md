---
name: presenting-decisions
description: Render each rmap decision that waits on the owner as a card the owner can scan and answer in one line, then record the owner's answer. Use this skill when the user asks which decisions wait on them, with phrasings like "any decisions?", "what do I need to decide?", "show me the decisions" or "/presenting-decisions". Also use it when the user asks to see one decision by its id, and when the user answers a card with a decision id and an option id.
---

# Presenting decisions

**A card is the rendering of one decision for the owner.** The owner decides from the part above the card's first rule, and checks from the part below it.

Invocation arguments, if any (a roadmap name or a decision id): $ARGUMENTS

## Terms

- The **owner** is the user. The owner settles every decision this skill renders.
- A **waiting decision** is a decision whose status is `proposed` and whose `asked` field holds a time.
- An **item name** is an item's id followed by its title in quotes, such as `rm-1836 "Keep the controller running after a merge fails for one build"`.

## Find the decisions

1. If the arguments hold a decision id, render the card of that decision only, and skip to step 4.
2. Run `rmap decision list --status proposed`. If the arguments hold a roadmap name, add `--roadmap <name>`.
3. Keep each decision whose `ASKED` column holds a time. If no decision remains, reply `No decisions wait on you.` and stop.
4. Run `rmap decision show <id>` for each kept decision.
5. Read the title of each item in the decision's `raised by` and `blocks` fields. Run `rmap item show <item id>` for each item.
6. If a step fails, report the command and its error message to the user. Then render the cards of the other decisions.

## Render one card

**Render the card in this exact shape.** Replace each `<...>` with what the table below the template gives.

```text
### <decision id> · <question>

**Raised by:** <item name> · **Blocks:** <blocked item names, or "nothing"> · **Asked:** <asked time>

**In one line:** <the situation>

| | Option | Effect | Cost |
|---|---|---|---|
| **★** | **`<option id>`** <option title> | <effect> | <cost> |
| | `<option id>` <option title> | <effect> | <cost> |

**Recommend `<option id>`:** <the reason>

**Answer with:** `<decision id> <recommended option id>`

---

**Details**

- **<topic>:** <fact>
```

| Placeholder | Content |
| --- | --- |
| question | The decision's title, restated as one question. Name each item in it by its title. |
| asked time | The `asked` time in the user's local time zone, as `HH:MM`. If the time is not today, prefix the date as `MM-DD`. |
| the situation | One sentence of at most 25 words from the decision's context: what happened and what is at stake. |
| option rows | One row per option, in the order `rmap decision show` lists them. Star the recommended option's row, and bold its option id. |
| effect | What happens when the owner accepts the option, in at most 12 words. |
| cost | What the owner gives up by accepting the option, in at most 12 words. |
| the reason | The recommendation's reason, in one sentence of at most 25 words. |
| Details | One bullet per fact from the context, the findings and the settled choices that apply. Each bullet starts with a bold topic. |

**Name every item by its item name.** NEVER write a bare item id in a card: the owner cannot scan a bare id.

**Write no fact that `rmap decision show` and `rmap item show` do not support.** If the context leaves the effect or the cost of an option unstated, write `not stated` in that cell.

**If the decision holds no recommendation, write `**No recommendation.**` in place of the recommendation line.** Then write the answer line with the first option's id.

**Separate two cards with a blank line and a horizontal rule.**

## Record an answer

**An answer is a reply from the owner that names one decision id and one of its option ids.**

1. If the reply names no option id that the decision holds, ask the owner which option the owner chooses. Record nothing.
2. Run this command:

   ```sh
   rmap decision accept <decision id> --option <option id> --justification '<the owner's reason>' --consequences '<what the option does>'
   ```

   - The justification is the owner's reason from the reply. If the reply gives no reason, write `Owner chose <option id> from the decision card.`
   - The consequences are the option's effect from the card.
3. If the owner rejects every option, run `rmap decision reject <decision id> --reason '<the owner's reason>'`.
4. If the command fails, report its error message to the owner and record nothing else.
5. Reply with one line that names the decision, the option recorded and the item it raised.

NEVER accept or reject a decision without an answer from the owner in the current turn.
