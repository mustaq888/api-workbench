# API Workbench

Developer learning project demonstrating REST semantics and JSON inspection using a simulated API.

[Developer portfolio](https://github.com/mustaq888) · [Source repository](https://github.com/mustaq888/api-workbench)

## Project documentation

A dark, split-pane developer tool for practicing REST methods and inspecting JSON. Includes a deterministic in-browser task API, request templates, status codes, response sizes and timings, and request history.

## Run
Serve the root using `python3 -m http.server 8000` and open localhost:8000.

## Test
`node --test mock.test.mjs`

## Endpoints
- GET /tasks and /tasks/:id
- POST /tasks with JSON {title, done}
- PUT /tasks/:id with JSON {title, done}
- DELETE /tasks/:id

The endpoint is simulated locally, not a production server; timings are local execution times. No authentication or external network requests are made. Reset restores the initial fixtures. Deploy as a static project on Vercel.

## Deployed demonstration

[Vercel demo](https://api-workbench-iota.vercel.app)

Vercel production build status: READY (checked December 14, 2026). Deployment readiness is not a full functional or database verification.

Automated Node tests: 5 passing on December 14, 2026 (repository test module).
