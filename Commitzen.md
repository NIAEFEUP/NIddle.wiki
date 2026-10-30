## Commits with Commitizen

This project has **[Commitizen](https://github.com/commitizen/cz-cli)** set up. It's an interactive terminal helper for writing commit messages in the **[Conventional Commits](https://www.conventionalcommits.org/)** format:

```
<type>(<scope>): <description>
```

For example: `feat(events): add enrollment form` or `fix(docker): copy workspace node_modules`.

This format keeps the history readable and makes it easier to generate changelogs and see what changed between releases.

### How to use it

After `npm install`, use this instead of `git commit`:

```bash
git add .
npm run commit
```

The helper asks for:

1. The **type** of change: `feat`, `fix`, `docs`, `refactor`, `test`, `cho
2. The **scope** (optional): the part of the project affected, e.g. `api`, `web`, `docker`
3. A **short description** of the change
4. A **longer description** (optional)
5. Any **breaking changes**
6. Any **issues** it closes

When you're done, it creates the commit with the message already formatted.

### Is it mandatory?

No. `git commit` still works as usual. Commitizen is just there to help if you want it, but please try to follow the `type(scope): description` format even when writing commits by hand.