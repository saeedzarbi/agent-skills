# Contributing

New skills and improvements to existing ones are welcome.

## Adding a skill

1. Create a folder under `skills/<kebab-case-name>/`.
2. Add a `SKILL.md` file with YAML frontmatter:
   ```yaml
   ---
   name: <kebab-case-name>
   description: Concise description of what the skill audits or does and when an agent should trigger it.
   ---
   ```
3. Keep instructions evidence-based:
   - Require `path:line` or concrete command/HTTP evidence for every finding.
   - Separate confirmed issues from items that need profiling or external verification.
   - Default to read-only audits before proposing edits.
   - Produce a prioritized (`P0` / `P1` / `P2`) report.
4. Update the table in `README.md` and open a pull request.
