# app.exchangeof.ai

Static build of the Exchange of AI web app (`apps/web`), served on GitHub Pages at https://app.exchangeof.ai.

Source code, contracts and documentation: https://github.com/cagancaliskan/defi-tne. This repository only holds
the built site. Built from commit `66c097b` of the `submission-repo-links` branch (PR #8, main plus two commits)
with `pnpm --filter @tne/contracts build && pnpm --filter @tne/sdk gen && pnpm --filter @tne/web build`, the
same steps as that repository's Pages workflow. It reads and writes the contracts on Avalanche Fuji.
