# pi-flex-review

`pi-flex-review` is a [Pi](https://pi.dev/) extension for independent code review by an agent,
following [Pi’s minimalist design philosophy](https://mariozechner.at/posts/2025-11-30-pi-coding-agent/).

Adapted from
[Earendil’s `pi-review`](https://github.com/earendil-works/pi-review),
it preserves the idea of independent reviews within the same Pi session,
replaces predefined review modes with free-form requests,
and lets you choose the reviewer’s conversation context.

## Install

```bash
pi install git:github.com/grothesque/pi-flex-review
```

## Starting a review

Give the reviewing agent any free-form request:

```text
/review last two commits
/review src/integrator.rs, focusing on numerical stability
/review --fresh changes since origin/main
/review --resume Are you satisfied?
```

The optional `--fresh` or `--resume` must come first.
The request defaults to “uncommitted changes” unless resuming a review.

## Choosing the reviewer’s context

- **No option:** use the `/tree` selector to choose the context to base the review on.
  Typically, a point before the work under review is chosen.
- **`--fresh`:** start without any prior conversation.
- **`--resume`:** continue the last review you left when returning to this conversation.
  The default request is to take another look after changes made in response to the review.

## Review methodology

The review instructions focus on **correctness, elegance, and consistency**,
without assuming any particular application domain.
They apply equally to code and other project material.

Custom review instructions in `REVIEW_GUIDELINES.md` are discovered like `AGENTS.md`
and included in the review request.
For example, to give extra emphasis to project guidance kept in `AGENTS.md`,
a project’s `REVIEW_GUIDELINES.md` could contain:

```markdown
As part of the requested review,
check adherence to the applicable guidance in `AGENTS.md`.
```

## Ending a review

Return to the original conversation with:

```text
/end-review
```

You can then return only, return + summarize, or return + summarize + assess the review.

## Asking the agent to reflect on recent work

After significant work,
the agent’s context contains its “experience”,
e.g. the difficulties it encountered and how it addressed them.

The purpose of `/review` is to assess changes without the bias introduced by this experience.
Yet this experience is also a valuable resource.
This is why the extension bundles `/reflect`,
a short prompt that invites the agent to suggest simplifications or improvements
“now that you have worked on this”.

```text
/reflect
```

An optional argument, such as “fixed”, replaces “worked on”.
This prompt was inspired by [Peter Steinberger’s description of his workflow](https://youtube.com/watch?v=YFjfBk8HI5o&t=5785).

## Conclusion

Implementation benefits from three complementary phases of thinking:

- Pre-work planning
- Post-work reflection
- Independent review

Planning works well in Pi out of the box, as ordinary conversation.
This extension provides simple and flexible support for the other two phases.
