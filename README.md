# SymPy Symbolic Mathematics

A standalone skill-only Kimi plugin for exact symbolic mathematics with SymPy. The plugin manifest is `kimi.plugin.json`; the reusable skill is in `skills/sympy/`.

## Contents

- `skills/sympy/SKILL.md`: triggers, workflows, safety rules, and common examples.
- `skills/sympy/references/`: all seven upstream reference files covering core symbolic computation, matrices, physics, advanced topics, code generation, and upstream review scope.
- `locales/zh-CN.json`: complete Simplified Chinese interface localization.
- `LICENSE`: the full MIT license for the K-Dense skill content.
- `ATTRIBUTION.md`: exact source commit, license separation, and port modifications.

The source skill contains no scripts or assets, so this plugin adds none. It has no hooks, dependency setup script, MCP server, or background process.

## Dependencies

Required for the documented core workflows:

- Python 3.9 or newer.
- SymPy 1.14.0.
- A compatible `mpmath>=1.1,<1.4`; mpmath 1.3.0 is the upstream tested version.

Optional dependencies are workflow-specific:

- NumPy, SciPy, and Matplotlib for numerical backends, numerical solving, arrays, and plotting. The upstream tested NumPy 2.5.3 and SciPy 1.18.1 stack requires Python 3.12 or newer.
- IPython and ipywidgets for notebook display and interactive widgets.
- `antlr4-python3-runtime==4.11.*` for the default LaTeX parser backend.
- Cython, NumPy, C/Fortran compilers, and platform build tools for relevant compiled `autowrap` or `ufuncify` wrappers. Emitting C/Fortran source does not require a compiler.

Use an existing compatible Python environment. This plugin does not install or change dependencies. If something is missing, report the missing package and the affected workflow, then ask before making environment changes. Local symbolic computation does not require network access.

## Install as a standalone skill

Copy the entire `skills/sympy/` directory, including `references/`, into one of these supported locations:

- Kimi user skills: `~/.kimi-code/skills/sympy/`.
- Portable user skills: `~/.agents/skills/sympy/`.
- Project skills: `.kimi-code/skills/sympy/` or `.agents/skills/sympy/`.

Do not copy only `SKILL.md`; the workflows load the bundled reference files. Invoke the skill manually with `/skill:sympy`, or ask for symbolic algebra, calculus, equation solving, matrices, physics, code generation, or LaTeX output in natural language.

Reference links are relative to `SKILL.md` and remain valid in each installation location. When the host provides `${KIMI_SKILL_DIR}`, it can be used to resolve the active skill root, for example `${KIMI_SKILL_DIR}/references/code-generation-printing.md`. Do not replace these paths with a hard-coded development workspace path.

## Input safety

`parse_expr`, string `sympify`, and `lambdify` can execute code. Use them only with trusted expressions and trusted symbol names. Regular expressions, `local_dict`, selected transformations, and `evaluate=False` are not security boundaries.

For untrusted input, require a separately designed allowlisted grammar that constructs approved SymPy objects without Python evaluation, together with input-size and execution-resource limits. If that boundary is not available, do not parse or evaluate the untrusted expression. See `skills/sympy/references/code-generation-printing.md` for the detailed guidance.

See `ATTRIBUTION.md` for the exact upstream commit and the distinction between the K-Dense MIT skill content and the separately licensed SymPy library.
