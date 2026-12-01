/boss 分析出目前市場上 較缺乏 但是有市場需求的系統 以及有趣的系統 有商業價值或是適合開源的項目都需要調查

根據需求規劃 開立出調查需求

Do your work as you normally would — write code, documentation, and files to the appropriate locations.

<handoff_requirement>
MANDATORY — this is NOT optional and NOT skippable.

Before you exit, you MUST write a handoff summary to `2026-04-20-003/output.md` in the current working directory. This file is how the next team in the pipeline receives your work. If this file is missing when you exit, the run is marked as failed and the next team cannot start — even if your main task succeeded.

The file must include:
- What you accomplished (files touched, changes made, results produced)
- Key decisions and their rationale
- Anything the next team needs to know (gotchas, context, assumptions, open questions)
- Paths or references the next team should consult

Rules:
- Write `2026-04-20-003/output.md` LAST, after all other work is complete.
- Even if your main task is blocked, incomplete, or errored out, still write `2026-04-20-003/output.md` describing the current state so the next team can react.
- Do not substitute another filename or location — it must be exactly `2026-04-20-003/output.md` under the current working directory.
</handoff_requirement>