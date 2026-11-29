# KOWX712's Skills Collection

## Index

- [Git Rebase](#git-rebase)

## Installation

```bash
npx skills add KOWX712/skills
```

---

## Git Rebase

This skill provides a human-like workflow for rebasing a branch and resolving merge conflicts. Rather than blindly discarding upstream changes in favor of local ones, it instructs the agent to first inspect what upstream added, removed, or refactored to understand *why* a conflict occurred, then adapt local changes onto the new upstream base and verify the project still builds before continuing.

- View skill: [Git Rebase](./skills/git-rebase/SKILL.md)
- Installation: 
  ```bash
  npx skills add KOWX712/skills@git-rebase
  ```

---

## License

- [MIT](./LICENSE)
