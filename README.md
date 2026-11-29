# definition-of-done

A launch is done when the job works, the bar is written down, and someone signs it. This kit is a set of templates for that, not a process diagram.

Inspired by Meaghan Choi's UXCon Vienna 2026 talk, [Design Will Never Be the Same](https://www.youtube.com/watch?v=na1OyJ3E7Kc).

Where a machine can check the work, the item points at [design-review-checks](https://github.com/abamevans/design-review-checks). How the work was built should already follow [designer-agent-rules](https://github.com/abamevans/designer-agent-rules). Whether it should have been built is [should-we-build-this](https://github.com/abamevans/should-we-build-this).

## Templates

| File | Use it for |
|---|---|
| [scope-and-timeline.md](scope-and-timeline.md) | What is in, what is out, and the date you mean |
| [definition-of-done.md](definition-of-done.md) | The bar for each area, and which checks cover it |
| [triage.md](triage.md) | Blocker or fast-follow |
| [launch-checklist.md](launch-checklist.md) | The last pass before you ship |
| [sign-off.md](sign-off.md) | Who says it is done, and what they actually tried |

## A filled packet

[examples/camptourz-color-tokens](examples/camptourz-color-tokens/) is these forms filled for the public CampTourz color and border pass: `css/style.css` and `css/admin.css`, borders at 3:1 or better, blur kept on photos and maps, emerald held to availability and 360. The [design-review report](examples/camptourz-color-tokens/design-review-report.md) is the machine half of that gate.

The signature line in that packet is blank. Two text pairs on emerald are still under WCAG 2.2 AA. The signature stays a person's, and a blocker stays in the blocker list.

The four repos are one sequence. [should-we-build-this](https://github.com/abamevans/should-we-build-this) before a prototype. [designer-agent-rules](https://github.com/abamevans/designer-agent-rules) while you build. [design-review-checks](https://github.com/abamevans/design-review-checks) on the pull request. This repo before you call it shipped.

## License

MIT. Copyright (c) 2026 Adam Evans.
