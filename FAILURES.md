# Failure modes, fixes, and results

Honest engineering notes for this project. Nothing here is invented for polish.

## What can go wrong

- **Local persona mode left on in a shared setting.** The ribbon persona switch trusts a header and is only meant for `local_synthetic` mode. Impact: anyone could act as any role. Mitigation: the service only honours the header in local mode; switch to Entra mode before anyone else uses it (`docs/SECURITY.md`).
- **Reading a simulated approval as a real one.** Seeded decisions are stamped `local_simulation`. Impact: a demo case could be mistaken for a Microsoft Approvals outcome. Mitigation: the stamp is stored on the record and shown in the UI.
- **Graph calls failing part way.** Impact: a case could look finished when the mailbox, calendar or file step never happened. Mitigation: a Graph failure never marks a case resolved, and scheduling only stores an event id that Graph actually returned (case NS-2419 shows the failed path).
- **Sessions and data on one node.** Sessions are held in memory and the case store is SQLite. Impact: a restart signs everyone out, and there is no replication or customer managed key. Mitigation: none yet; this is a single machine demo.
- **Assuming the Power Platform pieces exist.** Power Automate flows, Copilot Studio and Dataverse are written specifications only. Impact: a green CI run could be read as proof they ran. Mitigation: `docs/TESTING.md` states that CI does not authenticate to Power Platform.

## What went wrong

Nothing recorded yet beyond the gaps above. The Power Platform side has not been deployed to a tenant, so its real failure modes are still unknown.

## Results

- 2 November 2026, local run: `ruff check` clean, 39 pytest passed, 3 vitest passed and `npm run build` completed (from `docs/TESTING.md`).
- Live Graph calls, cloud flow runs and Copilot Studio conversations have not been executed, so they are not marked as passed.
