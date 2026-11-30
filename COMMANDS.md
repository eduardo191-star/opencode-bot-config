# Comandos del bot

Este archivo se genera desde `opencode-actions.yml`, con el mismo código que
responde cuando escribes `/` en un comentario. Si cambias la configuración,
vuelve a generarlo:

```bash
npm install -g @eduardo191labs/opencode-actions@latest
opencode-actions --mode commands --config-file opencode-actions.yml
```

El workflow [`.github/workflows/commands.yml`](.github/workflows/commands.yml)
lo regenera y lo commitea solo cuando `opencode-actions.yml` cambia, así que no
hace falta hacerlo a mano.

> GitHub no permite que una app de terceros añada entradas al menú `/` de los
> comentarios: ese autocompletado es exclusivo de los comandos de GitHub. Esta
> página es la forma de consultar los comandos del bot sin salir del repositorio.

---

### Commands

Write `/bot <command>` in a comment, or mention the bot. Examples:

```
/bot fix the null check in loader.ts
/bot review @free-pi/deepseek-v4.1-flash#high
/bot implement   # on an issue: branch, PR, commits
```

**Change the code**

- `/bot implement` — Implement an issue from scratch and open a PR.
- `/bot fix` — Fix the reported problem and push a commit.
- `/bot continue` — Another pass on the working branch: fix what the last run left, amend the PR.
- `/bot test` — Write or run tests for the change.
- `/bot docs` — Update documentation for the change.
- `/bot rebase` — Bring the branch up to date with its base and settle any conflict.

**Read and describe**

- `/bot review` — Review the pull request (or a diff) and post findings.
- `/bot explain` — Explain what a file, diff or error means.
- `/bot describe` — Rewrite the PR description from the actual diff.
- `/bot sync` — Rewrite the PR body and title from the current diff.
- `/bot triage` — Classify an issue: labels, severity and a plan.
- `/bot answer` — Answer an issue question with repository context.

**Pull requests**

- `/bot merge` — Merge the pull request, resolving conflicts first if needed (respects the merge permission).

**Issue bookkeeping**

- `/bot label` — Add or remove labels: `label +bug -docs`.
- `/bot assign` — Assign users: `assign @user1 @user2`.
- `/bot close` — Close an issue or pull request.
- `/bot reopen` — Reopen an issue or pull request.
- `/bot stop` — Cancel the current run.

**This menu**

- `/bot help` — Show this command list.

Choose a model for one request by naming it in the message:

```
@free-pi/deepseek-v4.1-flash#high     # a model and a reasoning level
--reasoning low                       # only the level
--model free-pi/deepseek-v4.1-flash   # only the model
```

Configured: `free-pi/deepseek-v4.1-flash#max`.
