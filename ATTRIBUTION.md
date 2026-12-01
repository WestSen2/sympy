# Attribution and Provenance

## K-Dense skill content

This standalone Kimi plugin is a conversion of the `sympy` skill from K-Dense Scientific Agent Skills.

- Upstream project: K-Dense-AI/scientific-agent-skills.
- Upstream skill path: `skills/sympy`.
- Exact source commit: `4c84072e38c381581b8217a314211d24cc20a4d3`.
- Commit-pinned source: https://github.com/K-Dense-AI/scientific-agent-skills/tree/4c84072e38c381581b8217a314211d24cc20a4d3/skills/sympy
- Skill content copyright: Copyright (c) 2025 K-Dense Inc.
- Skill content license: MIT.

The full, unmodified K-Dense MIT license text is included in `LICENSE`. It covers the converted skill documentation and associated skill content, not the underlying SymPy library.

## Underlying SymPy library

SymPy is separate software licensed under the BSD 3-Clause License (SPDX: `BSD-3-Clause`). Its license is distinct from the MIT license covering the K-Dense skill content. The upstream SymPy license is available at https://github.com/sympy/sympy/blob/master/LICENSE.

No SymPy source code, binary distribution, or vendored dependency is included in this plugin. Referring to, importing, or using an independently installed SymPy distribution does not relicense that distribution under MIT. Users remain responsible for complying with the SymPy BSD 3-Clause License when using or redistributing SymPy itself.

## Kimi port modifications

The standalone port makes these changes to the source skill at the exact commit above:

1. Adds the generated `kimi.plugin.json`, this attribution file, `README.md`, the K-Dense `LICENSE`, and a fully translated `locales/zh-CN.json`.
2. Removes the Claude-specific `allowed-tools` frontmatter entry. No hooks or `setup.sh` are added.
3. Changes the skill frontmatter license field to `MIT` so it identifies the K-Dense skill content rather than the underlying SymPy BSD-licensed library. The licenses remain separately documented here.
4. Replaces upstream package-installation commands with existing-environment checks, dependency distinctions, and a requirement to ask before changing packages.
5. Retains all seven upstream reference files and their relative links, including the parsing and code-execution warnings for `parse_expr`, string `sympify`, and `lambdify`.
6. Preserves the upstream mathematical guidance, assumptions, solver limitations, and review caveats. No scripts or assets existed in the selected source skill.

The upstream review results describe K-Dense's source validation environment. They are not represented as a fresh full-suite run of this standalone port.
