Planned improvements to the template. Nothing here is scheduled.

## Tooling and quality

- [ ] Confirm that type-aware linting runs on [tsrs](https://oxc.rs/blog/2026-11-17-faster-type-aware-linting-with-tsrs), the Rust port of TypeScript, instead of tsgolint. Vite+ 1.11 bundles it. Compare `vp check` time and peak memory before and after.
- [ ] Add ARIA snapshot tests once Vitest ships [vitest-dev/vitest#9668](https://github.com/vitest-dev/vitest/pull/9668).
- [ ] Add test coverage reporting.
- [ ] Detect unused code and dependencies. Candidate: [Knip](https://knip.dev/).
- [ ] Enforce import direction between layers. Candidate: [dependency-cruiser](https://github.com/sverweij/dependency-cruiser).
- [ ] Set bundle size budgets. Candidate: [size-limit](https://github.com/ai/size-limit).
- [ ] Evaluate the [Oxc React Compiler transform](https://oxc.rs/docs/guide/usage/transformer/react-compiler.html).
- [ ] Flag unnecessary effects. Candidate: [eslint-plugin-react-you-might-not-need-an-effect](https://github.com/nickjvandyke/eslint-plugin-react-you-might-not-need-an-effect).
- [ ] Normalize Tailwind class names in lint.

## Database

- [ ] Store `createdAt` and `updatedAt` with time zone, through a shared column factory.

## Security

- [ ] Keep request payloads and user data out of server logs.
- [ ] Add an environment variable that names the header holding the client IP, and pass it to Better Auth and anything else that reads the client IP. Today the header is fixed to `X-Forwarded-For`, which does not fit proxies that send the client IP in another header, such as `CF-Connecting-IP`.
- [ ] Check the response headers against [securityheaders.com](https://securityheaders.com/) and the [specification.website](https://specification.website/) checklist.

## Features

- [ ] Add a CDN caching route that works with the nonce-based CSP.
