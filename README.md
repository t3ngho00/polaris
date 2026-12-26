# Polaris

Polaris is a browser-based IDE for editing multi-file projects, getting AI coding assistance, and previewing changes in the same workspace. It combines CodeMirror, a live project store, and a WebContainer runtime.

[Try the offline editor demo](#editor-demo) · [Run the full app locally](#run-locally) · [Explore the editor source](https://github.com/t3ngho00/polaris/tree/main/src/features)

## Editor demo

![Polaris’s CodeMirror editor showing a sample HTML file alongside its live preview](polaris-editor-demo.jpg)

Download [`polaris-editor-demo.html`](polaris-editor-demo.html) using GitHub’s **Download raw file** button and open it in a browser. Edit the heading in `index.html` or switch to `styles.css` to see the preview change. The offline demo runs the Polaris editor with two sample files and an HTML/CSS preview. The full workspace setup below adds cloud storage, sign-in, AI assistance, and the WebContainer terminal.

## What to try

1. **Open a workspace.** Create a project or import a GitHub repository, then browse its folders and open a source file.
2. **Make a change.** Edit in CodeMirror, ask the assistant a question, or apply a quick edit to a selection. File changes are saved in the project workspace.
3. **Preview the project.** For a WebContainer-compatible project, use the integrated terminal and preview pane to inspect the result.
4. **Take your work with you.** Export the project to GitHub when the integration is configured.

### How the workspace works

The diagram shows the roles of the editor, project store, AI assistant, and browser preview.

```mermaid
flowchart LR
    U["Developer"] --> E["CodeMirror editor"]
    U --> A["AI assistant"]
    E <--> C["Convex files and project state"]
    A --> I["Inngest background jobs"]
    I --> M["Configured AI provider"]
    I --> C
    C --> W["WebContainer terminal and preview"]
```

## Stack

| Area | Tools |
| --- | --- |
| Application | Next.js 16 App Router, React 19, TypeScript |
| UI and editor | Tailwind CSS 4, shadcn/ui, Radix UI, CodeMirror 6 |
| Project state and background work | Convex, Inngest |
| AI | Vercel AI SDK, Anthropic or Google |
| Preview and terminal | WebContainer API, xterm.js |
| Identity and monitoring | Clerk, Sentry |

## Run locally

Use Node.js 20.9 or newer and npm.

```bash
git clone https://github.com/t3ngho00/polaris.git
cd polaris
npm ci
```

Create `.env.local` and configure the services enabled in your environment.

| Service | Variables |
| --- | --- |
| Clerk | `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY`, `CLERK_SECRET_KEY` |
| Convex | `NEXT_PUBLIC_CONVEX_URL`, `CONVEX_DEPLOYMENT`, `POLARIS_CONVEX_INTERNAL_KEY` |
| AI provider | `ANTHROPIC_API_KEY` or `GOOGLE_GENERATIVE_AI_API_KEY` |
| Optional services | `FIRECRAWL_API_KEY`, `SENTRY_DSN` |

Run the services in separate terminals after configuring Convex. Its development command generates the client in `convex/_generated`.

```bash
npx convex dev
npx inngest-cli@latest dev
npm run dev
```

Open [localhost:3000](http://localhost:3000). Use `npm run lint` for ESLint and `npm run build` to check a production build.

## Code map

| Path | Responsibility |
| --- | --- |
| [`src/app`](https://github.com/t3ngho00/polaris/tree/main/src/app) | Routes and API handlers |
| [`src/features`](https://github.com/t3ngho00/polaris/tree/main/src/features) | Editor, projects, conversations, and previews |
| [`src/inngest`](https://github.com/t3ngho00/polaris/tree/main/src/inngest) | Background jobs |
| [`convex`](https://github.com/t3ngho00/polaris/tree/main/convex) | Schema, queries, and mutations |
