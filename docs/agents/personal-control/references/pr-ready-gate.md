# Personal PR-ready gate

Run these after implementation and verification, before `gh pr create` or handing off the PR,
**in this order**:

1. **Local review loop** until one round reports no 🔴 for HEAD (section 1).
2. **Simulated flight** for a high-risk plan (section 2). Its record in the plan is a commit.
3. **Incremental review** of the commits since the last passing round: the flight record and any
   fix the flight caused (section 3). This is usually one short round.
4. **Create the PR.**

Review comes first because review findings change code and documents far more often than the
flight does, and a repeated review costs agent time while a repeated flight costs the owner's time.
A flight exercise is rerun only when a later change alters the behavior it covers. The final review
record never needs a commit, so the loop terminates.

PRs created by CI workflows (for example the `pr-lessons` rolling `lessons/pending` PR) are exempt:
a human reviews them at merge.

## 1. Local review loop (every PR)

1. Run the repository `code-review-request` skill against `origin/main...HEAD`, then handle the
   report with `code-review-response`.
2. If any finding is blocking (🔴), fix it, rerun the affected verification, and record that round
   (round number, reviewed commit, findings, treatment) in the plan's `### 本地评审记录` subsection,
   placed immediately before `## 个人模拟飞行` (when a plan applies), **in the same commit as the
   fix**. If the fix
   changes behavior covered by a completed flight exercise, re-fly that exercise against the fix commit
   (trigger `评审后复飞`) and commit the updated `## 个人模拟飞行` record separately: a record cannot
   name the commit that contains it. Then start a new round. Repeat until one round reports no 🔴
   for the current HEAD.
3. The final round (no 🔴) is recorded **only in the PR description**, never in a tracked file:
   committing it would change HEAD and invalidate the record. The PR description lists every round:
   round number, reviewed commit, findings, and the treatment of each. An unfixed non-blocking
   finding needs a reason. For a high-risk plan, the PR's 验证结果 also gives the simulated-flight
   conclusion and its verified commit.
4. When the round for the current HEAD has no 🔴, run this skill's
   `scripts/mark-review-passed.sh` from the repository worktree. It records HEAD as reviewed. Never
   run it before the review finishes or while a 🔴 remains.
5. Only then continue with the simulated flight (high-risk plans), the incremental review, and
   creating the PR, from the branch's own worktree and without `--head`. Any later commit
   invalidates the record: changes after review need an incremental round before creating the PR
   or pushing to it.

Claude Code enforces step 5 with this skill's `hooks/require-local-review.sh`, registered as a
user-level `PreToolUse` hook (see the package README). It applies only inside `<REPO_PATH>`, blocks
`gh pr create` unless the record matches the HEAD of the session's working directory, blocks
`--head` / `-H`, and blocks when `jq` is missing. When it allows a `gh pr create`, it appends the
current branch to `agentic-pr-branches` in the git directory, and it then blocks `git push` on a
listed branch unless the record matches HEAD. A PR created outside the hook (on the web, or before
the hook was installed) needs its branch appended to that list by hand. Codex has no hook; follow
the steps manually.

## 2. Simulated flight (high-risk plans)

For a plan classified high-risk against `docs/agents/high-risk.md`, run the simulated flight below,
record it under `## 个人模拟飞行`, and commit the record. Non-high-risk plans record
`不适用：<理由>` there.

The flight checks whether the owner knows how the **implemented** code behaves under faults. It
checks against current code and tests, not against the plan. Run it before summarizing the
implementation to the owner, and follow the planning gate's
[Concrete questions](planning-gate.md#concrete-questions) rules for every question.

1. Data flow: give one concrete trigger with real input values and the starting state that matters.
   Then ask the owner to trace that case through the implemented logic in four short numbered steps:
   ① 哪个环节先处理它（迁移、后台任务、接口、页面）; ② 它依据哪份事实做判断, 那份事实当时是什么状态;
   ③ 处理完后业务对象变成什么状态; ④ 用户或调用方最后看到或拿到什么.
   Keep every step at the logic level, as the planning gate's Concrete questions rules require.
   Use the trigger from §0 `必须人理解` that has the most risk. Do not ask the owner to describe the
   flow in general.
2. Pose one or two injected faults drawn from §0 `必须人理解` on top of the same case. Examples are a
   duplicate callback, a worker dying between writes, an old client calling a changed contract, or
   overlapping scheduler runs. Name the exact moment, such as "③ 订单已标为已支付、订阅还没开通时
   worker 被杀". Ask for the resulting business state and which rule or mechanism stops the problem.
   The data-flow steps ①–④ and a fault question's resulting state use `[简答]`. Only "which
   rule or mechanism stops it" may use `[单选]` with a reason. One fault question is one row and
   one question; it is ✅ only when the resulting state and the stopper are both right, and the covering
   test rule still applies. When the stopper uses `[单选]`, tag the row `[简答+单选]`; it counts as
   a `[简答]` row. Use the planning gate's
   [Question formats](planning-gate.md#question-formats) for tags and grading.
3. Check each answer against current code and tests. A pass requires both a correct final answer and
   a passing test that covers the behavior.
4. If the answer is wrong, explain actual behavior and re-ask with one variable changed in the same
   case, so the new question tests the same mechanism. Apply the planning gate's
   repeated-misconception rule when the same point misses twice. If code is wrong or coverage is
   absent, fix it and rerun full verification.
5. Record the owner's answer, actual behavior, covering test, result, and current commit under
   `## 个人模拟飞行`, in one round table:

   ```markdown
   核对 commit：`<sha>`，日期 YYYY-MM-DD，触发：首次 | 评审后复飞

   | 轮次 | 题 | owner 回答要点 | 实际行为 | 覆盖测试 | 结果 |
   |---|---|---|---|---|---|
   | 1 | [简答] 数据流 回调 PAY20261120001 首次到达 | … | … | — | ❌ |
   | 2 | [简答] 数据流′ 同单但订阅已过期 | … | … | `test_…` | ✅ |
   | 1 | [简答+单选] 故障 A 写完 orders.status 后 worker 被杀 | … | … | `test_…` | ✅ |

   结论：数据流 2 轮、故障 A 1 轮，全部通过。
   ```

   Use the same row, prime, and `结果` rules as the planning gate's `确认记录`. A recitation of
   Claude's explanation is recorded with `结果` `不计`, and its round still counts.

Do not create or hand off the PR until the data-flow exercise and injected faults pass. Code or
tests changed because of the flight go back through full verification and plan sync before the
incremental review.

If the owner chooses to carry an unmastered or untested risk, only the owner may write the explicit
sign-off in `## 个人模拟飞行`; reproduce that sign-off verbatim under the PR description's
`残余风险`. Never draft or suggest sign-off wording on the owner's behalf.

## 3. Incremental review (after the flight, and before every push to an open PR)

Review only the commits since the last passing round, with the same steps 1–4 of section 1: a
reviewer against `<last passing commit>..HEAD`, fixes and new rounds until no 🔴, records in the
PR description, then `scripts/mark-review-passed.sh`. Commits that change only documents or the
flight record get no exemption; their round is cheap. After the PR exists, every push needs this
record for HEAD.
