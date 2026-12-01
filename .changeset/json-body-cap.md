---
'@vercel/board': patch
---

A board refuses a JSON request body over 8 MB with 413 `too_large`, by its `content-length` or once that much has arrived, instead of reading all of it into memory first. A board served by your own Node server had no limit before; `vb serve` already capped bodies at 8 MB.
