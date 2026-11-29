# CLAUDE.md

## Deploy na Vercel (regra permanente)

Os deploys automáticos da Vercel pelo GitHub estão desligados com `"git": { "deploymentEnabled": false }` no `vercel.json` da raiz. Commits, pushes, PRs e merges seguem o fluxo normal, mas não geram build na Vercel.

- Não remover nem alterar `git.deploymentEnabled` no `vercel.json`.
- Não disparar build remoto na Vercel: nada de `vercel deploy` sem `--prebuilt`, "Redeploy" no painel, Deploy Hooks, nem GitHub Actions que façam build ou deploy na Vercel.
- O build é feito localmente no MacBook M3 do usuário (`vercel build`) e publicado exclusivamente com `vercel deploy --prebuilt`.
- Só publicar com autorização explícita do usuário, a cada deploy. Antes de pedir, informar o projeto, o ambiente (preview ou produção) e o commit.

Projeto na Vercel: `insight-logistics` (logistics.insightapex.co, equipe `schutzermusics-projects`), com Root Directory na raiz.

Fluxo, na raiz do repositório:

```bash
vercel link --yes --project insight-logistics --scope schutzermusics-projects
vercel pull --yes --environment=production
vercel build --prod
# somente após autorização do usuário:
vercel deploy --prebuilt --prod
```

Para preview: `vercel pull --yes --environment=preview`, `vercel build` e `vercel deploy --prebuilt`, sem `--prod`.

O build roda no macOS (Apple Silicon) e a Vercel executa em Linux: dependências nativas podem precisar de ajuste. Na dúvida, publicar primeiro como preview e testar.
