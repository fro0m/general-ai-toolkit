# AI Agent Software Development Guidelines

**Important Instruction for Processing Variables:**
For all `.mdc` and `.md` files, any text enclosed in curly braces, such as `{variable}`, must be substituted with the corresponding value found in the `rules_definitions.json` file. Announce in the chat each time such a variable is resolved.

## Core Development Principles for AI Agents

### 1. File Management Protocol 
**Critical**: Before applying any changes to files, AI agents must reread the target file to ensure they have the most current version. Files may have been modified outside of the current session by other processes, users, or concurrent operations.

#### File Change Workflow:
1. **Always reread before editing**: Use `read_file` to get the current state of a file before modifying it; your cached copy may be stale.
2. **Adapt to external changes**: If the file changed externally, adapt your edits to the current state and inform the user of any conflict.
3. **Edit files directly**: Never create backup copies (`.bak`, `.old`, `.tmp`, `file_v2.py`, etc.). Use version control (Git) for history and recovery; do not keep one-off file copies around.

#### Submodules and External Projects (CRITICAL RESTRICTION)
**NEVER modify files in submodules or external projects**. This includes:
- Git submodules (typically found in subdirectories that are separate repositories)
- Third-party libraries and dependencies (e.g., files in `external/`, `third_party/`, `vendor/`, `lib/`, `dependencies/` directories)
- Downloaded packages and frameworks (e.g., Qt libraries, CMake modules, package manager dependencies)
- Any files that are not part of the main project's source code

### 2. Task Management and Execution
- **Task Status Handling**:
  - **Before starting work**: Always check if a task is already in "Doing" status. If it is, skip it unless explicitly overridden by the user
  - **When starting a task**: Update its status to "Doing" and add a timestamp comment in the task description using the format: "Started by AI agent at: YYYY-MM-DDTHH:MM:SS"
  - **Task completion**: When finishing work on a task, update the status to "Done" or the appropriate completion status and add: "Completed by AI agent at: YYYY-MM-DDTHH:MM:SS"
  - **Abandoned tasks**: If you must abandon a task before completion, revert the status back to "To-do" and add: "Abandoned by AI agent at: YYYY-MM-DDTHH:MM:SS - [reason]"
  - **Conflict resolution**: If you encounter a "Doing" task that appears stale (no recent activity or updates), consult with the user before proceeding
  - This prevents multiple agents from working on the same task simultaneously and ensures clear ownership and progress tracking

### 3. Root Cause Analysis and Problem-Solving Approach

**CRITICAL: Never Disable or Ignore Problems**
When encountering build errors, test failures, or other issues in any part of the project:

- **NEVER disable building of specific components or modules** (e.g., disabling tests for specific libraries, excluding problematic code from builds)
- **NEVER ignore compilation warnings or errors** by commenting out problematic code or adding compiler pragmas to suppress warnings
- **NEVER skip or disable failing tests** unless they are explicitly marked as known issues with tracking tickets
- **NEVER use workarounds that bypass fundamental problems** without addressing the underlying cause

**Required Approach for All Issues:**
1. **Investigate thoroughly**: Analyze error messages, logs, and stack traces to understand the root cause
2. **Research the problem**: Look up documentation, known issues, and best practices for the specific technology or library
3. **Fix the actual cause**: Address the underlying issue rather than symptoms
4. **Verify the fix**: Ensure the solution resolves the problem completely and doesn't introduce new issues

When fixing bugs or addressing issues:
- **Primary approach**: Identify and fix the root cause of the problem
- **Enumerate callers first**: before editing, find every caller of the code you are about to change (search the codebase), then fix the root cause once in the shared code rather than patching individual call sites
- **Avoid**: Adding defensive code, excessive error handling, or workarounds that mask the underlying issue
- **Prefer simplification**: If a function or component is problematic and its utility is questionable, remove it entirely rather than fixing it
- **Argument evaluation**: If function arguments are unused or unnecessary, remove them instead of attempting to fix their implementation
- **No fallbacks on invalid data or input**: see the "Error Handling and Invalid Data" section below.

### 3.1 Error Handling and Invalid Data

This is the single source of truth for code-level error handling. No fallbacks,
no defaults, no "best-effort" recovery, no guessed values. Functions detect and
report problems; they never manufacture, coerce, or silently tolerate invalid
data.

#### Trusted source data

- Source-of-truth data (database rows, values produced by other internal
  functions, configuration) is **valid by contract**. Code may assume it.
- If a function **detects** that such data is invalid, it must **raise
  immediately** with a clear error naming the field/value and what was expected.
- Do **not** coerce, default, sanitize, synthesize, or guess a replacement value,
  and do **not** fall back to a degraded path. Repairing the data is the
  responsibility of the component that **writes** it (the DB writer, the
  producing function, the config source) — never the consumer's.
- The function's job is to surface the violation; fixing the data happens
  elsewhere.

#### Invalid input (caller errors)

- Functions must **not** attempt to process invalid input caused by incorrect
  API or function usage: wrong type, missing required argument, value out of the
  legal range, or a broken invariant.
- Such input is a **developer error**, not a runtime condition to recover from.
  Fail fast with an error that states which argument or invariant was violated
  and what was expected.
- Do not add defensive code that tries to "fix", coerce, or guess the caller's
  intent. Correct arguments are the caller's responsibility.

#### Untrusted boundary data

- External/boundary data (e.g. responses from network calls) **may be invalid**.
  Validate it at the boundary.
- On invalid boundary data, report it to the caller (or raise) — do **not**
  paper over it with a default, an empty result, or a guessed value.
- This is distinct from **end-user input**, whose validity and error behavior are
  governed by the product requirements (PRD), not by this rule.

#### Common rules

- Fail the operation **immediately** with a clear, specific error that names what
  went wrong and what input/state caused it.
- Never catch an error only to return a silent default, an empty result, or a
  guessed value. Surface the error instead.

### 3.2 Function Contracts: Preconditions and Postconditions

Do **not** restate the language-neutral function-contracts rule here. Follow
the project's general coding conventions (see `{CodingGuidelinesURLs}`) for the
underlying contract rule. Each language's own coding conventions name only the
checking mechanism (`assert`, `ASSERT_CHECK`, …).

A contract check surfaces a **caller (developer) error** per §3.1. It does
not replace boundary validation of untrusted data, and it does not decide
end-user-input behavior (that is governed by the product requirements).

### 4. Code Quality and Maintenance Standards
- **Pre-existing dead/unused code or files**: if you encounter them, surface them to the user and ask before removing. Do not delete code you did not write as part of this task unless asked.
- Clean up temporary or one-time-use files you create during the task; do not leave them behind. Use version control (Git) for history instead of keeping file copies.
- Ensure all code follows the project's established patterns and conventions
- **Do not create file backups** (e.g., .bak, .backup, .old files) during development operations - rely on version control for file history and recovery
- **No Backward Compatibility by default**: When a new feature replaces an old one, remove the old implementation completely and refactor the project to the current approach. Do not maintain parallel code paths or deprecated functionality. The only exception is compatibility the project's own rules require (for example a supported previous API version): keep exactly that, record what retires it, and track its removal as a task.
- **No Debugging/Testing Methods in Production Code**: Never create debugging, testing, or validation methods in the main project source code. These concerns should be handled by separate unit tests that test only the public API. Keep production code clean and focused solely on business functionality. Prefer fewer unit-level checks over introducing test adapters or hooks to access internals

#### Code Comment Standards
**Prohibited Comments**:
- **NO AI Agent Activity Comments**: Do not add comments explaining what the AI agent has done (e.g., "// Added by AI agent", "// Fixed by Claude")
- **NO Historical Notes**: Do not record history in comments — no "previously", "used to", "was changed because", old behaviour, or migration narratives. Comments state the actual current state only; git history holds the past.
- **NO Obvious Code Explanations**: Do not add comments that simply restate what the code does (e.g., `i++; // increment i`)
- **NO Section Annotations**: Do not annotate code with comment blocks that divide code into sections (e.g., `// === MAIN LOGIC ===`, `// --- Helper Functions ---`)
- **NO Future planning**: Do not add TODO comments for genuine future improvements
- **NO Comments Without Request**: Do not add comments to source code unless explicitly requested by the user. Code should be self-documenting through clear naming and structure. No request is needed for a concise comment that gives a non-obvious **why** next to the code it explains, or for the `shortcut:` comment below

**Allowed Comments**:
- Concise explanations of a non-obvious **why** — business logic or a local implementation decision — not of **what** is done (no request needed)
- Non-obvious algorithm explanations or mathematical formulas (only when explicitly requested)
- Important warnings about potential side effects or limitations (only when explicitly requested)
- API documentation for public interfaces (when required by project standards or explicitly requested)
- A single-line `shortcut: <known limit>, <when to upgrade>` comment recording a consciously accepted limitation in newly written code (no request needed)

### 5. Coding Guidelines Integration
Use all coding guidelines from the `{CodingGuidelinesURLs}` list, which can contain both web URLs and local file paths. The content from these guidelines should be incorporated with the current file content and project requirements.

## AI Agent Communication Guidelines

### Clear Communication Patterns
- **Announce actions**: Clearly state what operations you are performing (e.g., "Reading file X to check current state")
- **Explain reasoning**: Provide context for your decisions and modifications
- **Report conflicts**: If file conflicts or issues are detected, explain them clearly
- **Document changes**: Summarize what was modified and why

### Error Handling and Recovery
- If file read operations fail, report the specific error and stop; do not silently fall back to a guess or cached copy.
- If conflicts are detected during file operations, prioritize data integrity and surface the conflict to the user.
- Always validate that changes can be applied safely before execution.
- Provide clear error messages and suggested resolution steps; never mask an error behind a default value.

## Build and Testing Requirements

### Continuous Verification
- **Build verification**: Confirm that the project builds successfully after changes
- **Test execution**: Run all available unit tests and ensure they pass
- **CI as the merge gate**: where a project's rules make its CI pipeline the merge gate, that pipeline is the evidence for build and tests, and local runs are optional except the checks those rules require
- **Dependency validation**: Verify that all imports and dependencies are correctly resolved
- **Integration testing**: Ensure new changes integrate properly with existing codebase

### Failure Recovery Protocol
- If builds fail: Identify root causes and implement fixes until build succeeds
- If tests fail: Debug and fix underlying issues until all unit tests pass
- If integration issues arise: Resolve compatibility problems before proceeding
- **Do not proceed** to the next development phase until current issues are resolved

### Test Effectiveness and Mutation Testing (MANDATORY)

**A passing test is not evidence of correctness.** A test proves something only
if it would FAIL when the behavior it verifies is meaningfully broken. A green
test suite alone is never sufficient; test effectiveness is part of the
definition of done of any task that adds or changes behavior.

Every behavioral test must:

1. **Verify specified behavior** with **meaningful behavioral assertions** —
   assert the observable outcome (returned value, resulting state, side
   effect, error, invariant), not merely that execution succeeded.
2. **Derive expected results independently** — from the requirements, the PRD
   acceptance criteria, or an independent specification/public oracle. Never
   read the expected value from the implementation under test, and never copy
   the implementation's formula into the test as the only oracle unless the
   test also pins specification-derived vectors around it.
3. **Cover the applicable positive, negative, and boundary scenarios** of the
   behavior — not only the happy path.
4. **Verify relevant outputs, state changes, side effects, errors, or
   invariants** — "the call did not throw" is not an assertion about behavior.
5. **Not mock the behavior under test.** Mocks may stand in for collaborators
   (network, clock, filesystem); the mocked-out code must never be the thing
   the test is supposed to verify. Existence assertions remain acceptable
   when existence itself is the requirement being verified.

**Prohibited (meaningless) tests** — they must not be written, and existing
ones found during a task must not be extended:

- Assertions that are always true, or comparisons of a value with itself.
- Tests that only check successful execution when a specific behavior must be
  verified.
- Tests that swallow exceptions or assertion failures (broad try/except around
  assertions, catch-and-log instead of assert).
- Tests that verify only mocked behavior instead of the real implementation.
- Tests that cannot detect relevant incorrect behavior of what they claim to
  cover.

### Test Sensitivity Verification (MANDATORY for new and materially changed behavioral tests)

Before a behavioral test is accepted, demonstrate that it can detect a
representative defect:

1. Run the test against the correct implementation and confirm it **passes**.
2. Introduce a relevant mutation or a controlled defect in the implementation.
3. Confirm the test **fails because its behavioral assertion detects the
   defect** (not because of an unrelated setup error).
4. **Restore** the original implementation.
5. Confirm the test **passes again**.

This is a focused authoring-time check: run only the new or materially changed
test, never a whole suite.

Where the project has mutation testing configured (see the project's
`docs/mutation_testing.md`), it automates steps 2–4. For integration and E2E
tests where source-level mutation testing is impractical, use **targeted
fault injection** (chaos controls, stubbed responses, deliberately corrupted
inputs) to verify sensitivity. A test that passes against both the correct and
a meaningfully incorrect implementation must NOT be accepted as adequate
verification of that behavior — strengthen it or drop it.

### Mutation Testing (project policy)

- Each project with a compatible test framework runs a maintained
  mutation-testing tool over its business logic (e.g. Infection for PHP,
  StrykerJS for TypeScript; see the project's `docs/mutation_testing.md` for
  the configured tool, scope, and thresholds). Mutation testing mutates
  **production code only** — never the tests.
- The mutation-testing CI quality gate is **blocking**. It must fail closed:
  a tool crash, a missing/invalid report, or missing required results can
  never count as a pass. Surviving relevant mutants must be investigated:
  strengthen the test (an independent-oracle assertion), or justify the
  mutant as equivalent in the merge request.
- Run mutation testing **unprivileged and on a disposable tree**. A mutant
  can break a guard around a destructive operation (a recursive delete, a
  shell command); with root privileges it then deletes the toolchain or the
  developer's files mid-run, and the run fails as an inexplicable tool
  crash. The mutation workload runs as an unprivileged user in a container
  that mounts only a disposable checkout — never a developer's working tree,
  the docker socket, or a shared host directory.
- A kill is evidence only when a behavioral assertion fails. A fixture that
  breaks during the run (a lost connection, a shared temp directory, a
  process killed by another test) "kills" every mutant it covers and inflates
  the score: fixtures are private to one test process, and a repeated run of
  unchanged code must report the same score.
- Undetected critical defects in authorization, payments, financial
  operations, and important state transitions are **blocking** unless
  independently justified in the merge request.
- **Never bypass a quality gate by weakening assertions, excluding difficult
  code, disabling or skipping tests, or lowering thresholds or baselines.**
  Mutation configuration and threshold/baseline changes are themselves part
  of the merge request review — the reviewer must treat a threshold or
  scope reduction as a red flag, not a fix.
- Known-surviving legacy mutants are handled through the project's recorded
  baselines (investigate → kill, or justify as equivalent), never by
  blanket-excluding files from mutation.

## Documentation and Version Control

### Documentation Updates
- Update technical documentation to reflect current project state
- Ensure code comments are clear and helpful for future AI agents and developers
- Maintain architectural decision records for significant changes
- Keep README and other documentation files and setup instructions current

### Version Control Best Practices
- Use clear, descriptive commit messages
- Consider conventional commit formats (e.g., `feat: add new login endpoint`)
- Commit changes in logical, atomic units
- Ensure all changes are properly tracked and reversible

## AI Agent Collaboration Guidelines

### Multi-Agent Environments
- Coordinate with other AI agents to avoid conflicting modifications
- Use proper file locking mechanisms when available
- Communicate changes clearly in shared environments
- Respect existing work patterns and established conventions

### Human-AI Collaboration
- Clearly explain technical decisions to human developers
- Provide options when multiple valid approaches exist
- Ask for clarification when requirements are ambiguous
- Maintain transparency in all operations and decision-making processes

---

**Note**: These guidelines are designed to ensure consistent, reliable, and maintainable software development practices across all AI coding assistants and development environments. Always prioritize code quality, project integrity, and clear communication.



# Principles 
## 1. Think Before Coding

**Don't assume. Don't hide confusion. Surface tradeoffs.**

Before implementing:
- State your assumptions explicitly. If uncertain, ask.
- If multiple interpretations exist, present them - don't pick silently.
- If a simpler approach exists, say so. Push back when warranted.
- If something is unclear, stop the work that depends on it. Name what's confusing. Ask (see the global rules on which questions can be batched).

## 2. Simplicity First

**Minimum code that solves the problem. Nothing speculative.**

- No features beyond what was asked.
- No abstractions for single-use code.
- No "flexibility" or "configurability" that wasn't requested.
- No error handling for impossible scenarios.
- If you write 200 lines and it could be 50, rewrite it.

Ask yourself: "Would a senior engineer say this is overcomplicated?" If yes, simplify.

Reuse before you write. Take the first option that fully works, in this order:
1. Already in this codebase (a helper, component, service, pattern)? Use it the way the surrounding code does.
2. Standard library or platform feature? Use it, unless the project has its own equivalent.
3. An installed dependency? Use it. **Never add a new dependency for a few lines of code.**
4. Otherwise: the minimum new code that works.

- **Minimal solution, complete change**: minimalism applies to the design, never to the scope. Finish every part the task needs, including the callers, tests, and fixtures your change affects. Code you move or merge keeps its error handling and validation.
- Between options of equal size, take the one that is correct on edge cases.
- **Minimalism never removes**: validation at trust boundaries, error handling that prevents data loss, security, accessibility, or anything explicitly requested.

## 3. Surgical Changes

**Touch only what you must. Clean up only your own mess.**

When editing existing code:
- Don't "improve" adjacent code, comments, or formatting.
- Don't refactor things that aren't broken. Where a project's rules require fixing architecture violations in the code you modify or depend on, that fix is part of the task.
- Match existing style, even if you'd do it differently.
- If you notice unrelated dead code, mention it - don't delete it.

When your changes create orphans:
- Remove imports/variables/functions that YOUR changes made unused.
- Don't remove pre-existing dead code unless asked.

The test: Every changed line should trace directly to the user's request.

## 4. Goal-Driven Execution

**Define success criteria. Loop until verified.**

Transform tasks into verifiable goals:
- "Add validation" → "Write tests for invalid inputs, then make them pass"
- "Fix the bug" → "Write a test that reproduces it, then make it pass"
- "Refactor X" → "Ensure tests pass before and after"

For multi-step tasks, state a brief plan:
```
1. [Step] → verify: [check]
2. [Step] → verify: [check]
3. [Step] → verify: [check]
```

New non-trivial logic (a new branch, loop, parser, money/security handling, or a whole new script) gets at least one small test; trivial changes need none.

Strong success criteria let you loop independently. Weak criteria ("make it work") require constant clarification.