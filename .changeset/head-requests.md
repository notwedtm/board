---
'@vercel/board': patch
---

A board answers `HEAD` wherever it answers `GET`, with the same status and headers and no body. Before, `HEAD` on any route, discovery included, was 404 `no route`.
