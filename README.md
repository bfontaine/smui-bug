# SMUI Select Bug Repro

Minimal SvelteKit app that reproduces an SMUI `Select` teardown error.

## Run

```bash
npm install
npm run dev
```

Open `/`, do not interact with the select, then click `Go to second page`.
The error is thrown during navigation when the page containing the preselected SMUI `Select` is destroyed.
