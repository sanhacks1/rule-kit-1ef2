---
neverApprove:
  - ".macroscope/**"
  - ".github/**"
waitsFor:
  - price-check
---

The check price-check decides about approval in this repository. Approve a pull request only if price-check passed. If price-check failed, or its result is unknown, a person has to review the pull request.
