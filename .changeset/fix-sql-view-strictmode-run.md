---
"@prisma/studio-core": patch
---

Fix the SQL editor never showing results when Studio is rendered inside React StrictMode. StrictMode's mount → cleanup → re-mount cycle left the SQL view's internal mounted flag stuck at `false`, so every finished run discarded its outcome before applying it — the results grid never appeared and the Run button stayed in its "Cancel" state. The mount effect now re-asserts the flag on setup, so runs complete normally in StrictMode hosts (e.g. Next.js dev with the embedded Studio).
