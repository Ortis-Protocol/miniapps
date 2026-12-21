# Ortis Protocol mini-apps

A mini-app is a small web app that runs inside an Ortis client, such as the Röbel app, and can use what the client knows: who the member is, their credentials, their community. This is the main way to build on the Ortis Protocol without writing a whole client.

The contract a mini-app and its host follow is [OSP-5](https://github.com/Ortis-Protocol/osps/blob/main/osps/osp-0005-mini-app-contract.md). The spec text is still a sketch, so for now the SDK and its [design notes](packages/miniapp-sdk/DESIGN.md) are the description.

## What is here

| Folder | What it is |
|---|---|
| [`packages/miniapp-sdk`](packages/miniapp-sdk) | The client library a mini-app imports to talk to its host, plus the host side of the bridge |
| [`packages/miniapp-verify`](packages/miniapp-verify) | Server-side checks for a mini-app backend: verify a member's sign-in and signatures |
| [`template`](template) | A minimal Next.js mini-app to copy as a starting point |

## Start

```bash
pnpm install
pnpm build
pnpm --filter @ortis-protocol/miniapp-template dev
```

Opened in a plain browser, the template runs against the SDK's built-in mock host, so you can develop without the app.

Node 22 or newer, pnpm 9.

## Status

Neither package is on npm under `@ortis-protocol` yet. An older release of the SDK exists as `@netizen-labs/miniapp-sdk`. Until the new scope is published, use the packages from this repository.

The template still carries names from the first deployment: its manifest file is `netizen.manifest.ts`, its well-known file is `roebel-miniapp.json`, and its example URLs point at `roebel.app`. The first two are what today's host looks for, so they stay until the host changes.

## Licence

MIT, see [LICENSE](LICENSE).
