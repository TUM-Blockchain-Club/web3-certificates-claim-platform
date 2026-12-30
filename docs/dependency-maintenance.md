# Dependency maintenance

Keep Next.js and eslint-config-next on the same patched release; React and React DOM share an exact version. Use pnpm and the committed pnpm-lock.yaml. The npm lockfile is superseded by this lockfile.

Install with `pnpm install --frozen-lockfile --ignore-scripts`, then run the available build, lint, typecheck and test scripts. Audit with `pnpm audit`. Verify builds with synthetic configuration; keep database, email and blockchain mutations out of dependency checks.

Security overrides in pnpm-workspace.yaml pin patched indirect dependencies where parent packages still select an affected version. Review overrides when upgrading their parents; do not replace incompatible major versions merely to clear an audit.

TypeScript 7 has no JavaScript compiler API, which typescript-eslint and the Next.js build still need. `@typescript/native` is therefore TypeScript 7 and provides `tsc` (`pnpm typecheck`), while `typescript` is Microsoft's TypeScript 6 API package. Replace both with a single `typescript` once typescript-eslint accepts TypeScript 7 as its `typescript` peer. ESLint 10 works through the compatibility layer in eslint-config-next; the peer warnings from eslint-plugin-react, eslint-plugin-import and eslint-plugin-jsx-a11y are expected until those plugins widen their ranges.
