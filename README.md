# Johanes Peter Vincentius

Lead Software Engineer at [Smilie](https://smilie.io).

[Website](https://www.johanespeter.com) · [LinkedIn](https://www.linkedin.com/in/johanes-vincentius-714b311a4) · [CV](https://www.johanespeter.com/cv) · [Instagram](https://www.instagram.com/johanespeterv)

## Building

- **[Smilie](https://smilie.io)**: storefront and ERP for corporate gifting in one Turborepo. Quotes, supplier POs, SPX courier booking and Xero invoicing, split into layered modules with enforced import rules. Next.js, tRPC, Prisma, Postgres.
- **Smilie MCP**: staff build merchandise quotes, edit the catalogue and draft print proofs from their own AI agent.
- **[Knots](https://knots.work)**: chat, whiteboards and tickets for teams and their coding agents. Assign a ticket to an agent and its PR links back to the ticket. Next.js, Convex, MCP.
- **Iris**: send a bug screenshot on WhatsApp, a coding agent reproduces and fixes it, and Iris checks the fix before replying in the same chat.

## Open source

43 contributions across 32 projects.

| Project | Contribution | Status |
| --- | --- | --- |
| <img src="assets/icons/knip.png" width="20" height="20" alt="">&nbsp; [Knip #2714](https://github.com/webpro-nl/knip/pull/2714) | On Next.js 13.4 to 15.5, Knip ignored Turbopack settings under `experimental.turbo`, so a loader like `@svgr/webpack` showed as an unused dependency and an alias target like react-pdf's `empty-module.ts` as an unused file. Knip now reads those loaders and aliases the way Next.js does. | ✅ Fix merged |
| <img src="assets/icons/rspack.png" width="20" height="20" alt="">&nbsp; [Rspack #17078](https://github.com/web-infra-dev/rspack/issues/17078) + [#17079](https://github.com/web-infra-dev/rspack/pull/17079) | Closing a watcher before its first build started still ran that build, wrote the bundle and called the build callback after the close callback. Closing it before the first build now skips that build. | ✅ Reported & fix merged |
| <img src="assets/icons/mantine.png" width="20" height="20" alt="">&nbsp; [Mantine #9525](https://github.com/mantinedev/mantine/pull/9525) | `useFetch(url, { signal })` ignored the caller's `AbortSignal`, so aborting it didn't cancel the request and the canceled response still showed up in `data`. Aborting the caller's signal now cancels the request, and the hook's own `abort()` still works. | ✅ Fix merged |
| <img src="assets/icons/eslint.png" width="20" height="20" alt="">&nbsp; [ESLint #21689](https://github.com/eslint/eslint/issues/21689) + [#21694](https://github.com/eslint/eslint/pull/21694) | With `no-unneeded-ternary`, `eslint --fix` turned `x ? true : false` into `x` and deleted any comments on the `true` and `false` branches. A ternary with a comment inside is now still reported but left as written, so the comment stays. | ✅ Reported & fix merged |
| <img src="assets/icons/turborepo.png" width="20" height="20" alt="">&nbsp; [Turborepo #15573](https://github.com/vercel/turborepo/pull/15573) | Turborepo's ESLint rule `no-undeclared-env-vars` flagged code that only sets or deletes a variable, like `process.env.TZ = "UTC"`, as an undeclared dependency, so projects switched the rule off on those lines. Writes and deletes now pass, and reads are still checked. | ✅ Fix merged |
| <img src="assets/icons/konva.png" width="20" height="20" alt="">&nbsp; [Konva #2101](https://github.com/konvajs/konva/pull/2101) | Tweening a node's `position` or `size`, as in `rect.to({ position: { x: 100, y: 50 } })`, left it where it was at its old size. The tween now moves and resizes the node. | ✅ Fix merged |
| <img src="assets/icons/lima.png" width="20" height="20" alt="">&nbsp; [Lima #6007](https://github.com/lima-vm/lima/issues/6007) | `limactl list --json` failed with "token too long" once one instance's provisioning script made its JSON longer than 64 KiB, so no instance was listed. A contributor fixed it after the report, and the list now prints every instance. | ✅ Reported · [Fixed upstream](https://github.com/lima-vm/lima/pull/6008) |
| <img src="assets/icons/autoprefixer.png" width="20" height="20" alt="">&nbsp; [Autoprefixer #1581](https://github.com/postcss/autoprefixer/pull/1581) | With several background layers such as `background-clip: text, border-box`, Autoprefixer added no `-webkit-background-clip`, so older Chrome painted the gradient over the whole box instead of the text. It now adds the prefix whenever one of the layers is `text`. | ✅ Fix merged |
| <img src="assets/icons/sentry.png" width="20" height="20" alt="">&nbsp; [Sentry JS #27406](https://github.com/getsentry/sentry-javascript/issues/27406) | In a Cloudflare Durable Object wrapped by Sentry, `setAlarm()` saved a hidden Sentry entry, so `storage.list()` returned it next to the app's own data. The maintainer fixed it after the report, and lists now show only the app's entries. | ✅ Reported · [Fixed upstream](https://github.com/getsentry/sentry-javascript/pull/27420) |
| <img src="assets/icons/chai.png" width="20" height="20" alt="">&nbsp; [Chai #1909](https://github.com/chaijs/chai/issues/1909) | `.include` skipped symbol keys in the expected object, so `expect({}).to.include({ [sym]: 1 })` passed. The maintainer fixed it after the report, and `.include` now checks symbol keys too. | ✅ Reported · [Fixed upstream](https://github.com/chaijs/chai/pull/1910) |
| <img src="assets/icons/knip.png" width="20" height="20" alt="">&nbsp; [Knip #2608](https://github.com/webpro-nl/knip/pull/2608) | Knip ignored a `root` set on a Lefthook group, so tools its jobs ran from a subfolder showed as unlisted or unused. Jobs in a group now run from the group's `root` unless they set their own. | ✅ Fix merged |
| <img src="assets/icons/convex.png" width="20" height="20" alt="">&nbsp; [Convex #676](https://github.com/convex/convex-backend/pull/676) | `npx convex data` printed no rows and failed once `--limit` reached 8,192 on a big table, or 32,000 on any table. It now reads big limits in pages and returns every row asked for. | ✅ Fix merged |
| <img src="assets/icons/marked.png" width="20" height="20" alt="">&nbsp; [Marked #4384](https://github.com/markedjs/marked/pull/4384) | Changing link text in `walkTokens` worked on regular links but left autolinks like `<help@example.com>` showing the address, and the docs never said why. The docs now show how to change the text of both kinds of link. | ✅ Fix merged |
| <img src="assets/icons/puppeteer.png" width="20" height="20" alt="">&nbsp; [Puppeteer #15974](https://github.com/puppeteer/puppeteer/issues/15974) + [#15975](https://github.com/puppeteer/puppeteer/pull/15975) | After downloading Firefox for macOS or Windows without unpacking it, `getInstalledBrowsers()` threw for the whole browser cache. It now skips downloaded installers and lists the installed browsers. | ✅ Reported & fix merged |
| <img src="assets/icons/convex.png" width="20" height="20" alt="">&nbsp; [convex-helpers #1106](https://github.com/convex/convex-helpers/pull/1106) | `validate(v.commitTs(), "yesterday")` returned `true`, so any string passed as a commit timestamp. Commit timestamps now accept only a `bigint` or a pending placeholder. | ✅ Fix merged |
| <img src="assets/icons/tanstack.png" width="20" height="20" alt="">&nbsp; [TanStack Virtual #1444](https://github.com/TanStack/virtual/issues/1444) + [#1445](https://github.com/TanStack/virtual/pull/1445) | In a layout with columns, `scrollToIndex` on the last item in a shorter column scrolled past it and left it out of view. It now stops where that item is visible. | ✅ Reported & fix merged |
| <img src="assets/icons/lucide.png" width="20" height="20" alt="">&nbsp; [Lucide #5421](https://github.com/lucide-icons/lucide/pull/5421) | `createIcons` hid an icon from screen readers when its label was passed through `attrs`. Icons labelled that way are now announced, and decorative icons stay hidden. | ✅ Fix merged |
| <img src="assets/icons/react-day-picker.png" width="20" height="20" alt="">&nbsp; [React DayPicker #3046](https://github.com/gpbl/react-day-picker/pull/3046) | In a broadcast calendar, Home and End jumped to the start and end of the month. They now move to the first and last visible days of the current week. | ✅ Fix merged |
| <img src="assets/icons/knip.png" width="20" height="20" alt="">&nbsp; [Knip #2593](https://github.com/webpro-nl/knip/pull/2593) | Knip flagged Capacitor packages and plugins as unused when the Android or iOS project was in a custom folder. It now checks the folders set in `android.path` and `ios.path`. | ✅ Fix merged |
| <img src="assets/icons/t3code.png" width="20" height="20" alt="">&nbsp; [T3 Code #54659](https://github.com/pingdotgg/t3code/pull/54659) | Running `t3 project remove .` in a folder whose name ended in a space could remove the wrong project. The CLI now keeps trailing spaces when matching folder names. | ✅ Fix merged |
| <img src="assets/icons/react-hook-form-core.png" width="20" height="20" alt="">&nbsp; [React Hook Form #14118](https://github.com/react-hook-form/react-hook-form/pull/14118) | After a reset with `keepValues`, the form still submitted a coupon code even after calling `unregister()`. Calling `unregister()` now removes all fields from the submission. | ✅ Fix merged |
| <img src="assets/icons/react-hook-form.png" width="20" height="20" alt="">&nbsp; [React Hook Form resolvers #915](https://github.com/react-hook-form/resolvers/pull/915) | Yup rejected a blank field like `contacts.0.email`, but the browser still marked it as valid. With native validation on, the browser now shows Yup’s error on that field. | ✅ Fix merged |
| <img src="assets/icons/sentry.png" width="20" height="20" alt="">&nbsp; [Sentry #133004](https://github.com/getsentry/sentry/issues/133004) + [#133006](https://github.com/getsentry/sentry/pull/133006) | When an error message started with a blank line, the issue title showed only the error type. Sentry now includes the first line with text. | ✅ Reported & fix merged |
| <img src="assets/icons/tortoise.png" width="20" height="20" alt="">&nbsp; [Tortoise ORM #2440](https://github.com/tortoise/tortoise-orm/pull/2440) | `Model.last()` ignored the model's `Meta.ordering` and returned the row with the highest primary key. It now returns the last row in the model's own order. | ✅ Fix merged |
| <img src="assets/icons/convex.png" width="20" height="20" alt="">&nbsp; [convex-helpers #1097](https://github.com/convex/convex-helpers/pull/1097) | `stream()` crashed on an index over a nested field such as `schedule.due` when a row had no `schedule`. Those rows now come back in the same order as Convex's own indexed query. | ✅ Fix merged |
| <img src="assets/icons/pflag.png" width="20" height="20" alt="">&nbsp; [pflag #562](https://github.com/spf13/pflag/issues/562) | A change on main made a count flag like `-v` take the next word as its value, so `tool -v lsf notes.txt` failed. The maintainer reverted it after the report. | ✅ Reported · [Fixed upstream](https://github.com/spf13/pflag/pull/564) |
| <img src="assets/icons/js-yaml.png" width="20" height="20" alt="">&nbsp; [js-yaml #815](https://github.com/nodeca/js-yaml/issues/815) | Since js-yaml 5, `dump()` with sorted keys could write an alias before its anchor, so js-yaml couldn't load its own output. The maintainer fixed it after the report. | ✅ Reported · [Fixed upstream](https://github.com/nodeca/js-yaml/commit/01abfe7809762de78060bae74d9de84352280fb8) |
| <img src="assets/icons/inquirer.png" width="20" height="20" alt="">&nbsp; [Inquirer.js #2475](https://github.com/SBoudrias/Inquirer.js/pull/2475) | With an editable default, erasing it and pressing Enter still submitted the default and skipped the required check. An erased default now submits empty. | ✅ Fix merged |
| <img src="assets/icons/nvm.png" width="20" height="20" alt="">&nbsp; [nvm #4020](https://github.com/nvm-sh/nvm/pull/4020) | `nvm unalias` printed "Deleted alias" and exited 0 even when the delete failed, so scripts carried on with the old alias. It now reports the failure and exits 1. | ✅ Fix merged |
| <img src="assets/icons/react-hook-form.png" width="20" height="20" alt="">&nbsp; [React Hook Form resolvers #910](https://github.com/react-hook-form/resolvers/pull/910) | With native validation on, nested fields such as `address.city` never showed their error in the browser. They now get their messages like top-level fields. | ✅ Fix merged |
| <img src="assets/icons/openclaw.png" width="20" height="20" alt="">&nbsp; [wacli #605](https://github.com/openclaw/wacli/pull/605) | wacli, a WhatsApp command-line client, could list pinned chats below newer ones. Pinned chats now stay at the top. | ✅ Fix merged |
| <img src="assets/icons/mongoose.png" width="20" height="20" alt="">&nbsp; [Mongoose #16792](https://github.com/Automattic/mongoose/pull/16792) | A custom `checkRequired()` for UUID paths was ignored, so `required` kept using the built-in check. UUID paths now use the override, like String, Number and ObjectId. | ✅ Fix merged |
| <img src="assets/icons/konva.png" width="20" height="20" alt="">&nbsp; [Konva #2094](https://github.com/konvajs/konva/pull/2094) | Selecting an image that was still loading left the Transformer as a 0×0 handle at its corner. It now follows the image's size once it loads. | ✅ Fix merged |
| <img src="assets/icons/blocknote.png" width="20" height="20" alt="">&nbsp; [BlockNote #3472](https://github.com/TypeCellOS/BlockNote/pull/3472) | Paragraphs starting with text like `>10%` or `2024.` came back from Markdown as quotes or numbered lists. Export now escapes those markers, so the paragraph reads back the same. | ✅ Fix merged |
| <img src="assets/icons/playwright.svg" width="20" height="20" alt="">&nbsp; [Playwright #44506](https://github.com/microsoft/playwright/issues/44506) | Since 1.61, a page closing while `exposeBinding()` ran could crash the whole Node process. Maintainers fixed it after the report. | ✅ Reported · [Fixed upstream](https://github.com/microsoft/playwright/pull/44539) |
| <img src="assets/icons/sentry.png" width="20" height="20" alt="">&nbsp; [Sentry JS #27128](https://github.com/getsentry/sentry-javascript/issues/27128) | With Sentry's MCP feedback tool on, an aborted `fetch` in a tool surfaced as a "Cannot set property message" crash instead of the abort error. Maintainers fixed it after the report. | ✅ Reported · [Fixed upstream](https://github.com/getsentry/sentry-javascript/pull/27132) |
| <img src="assets/icons/xlsxwriter.png" width="20" height="20" alt="">&nbsp; [XlsxWriter #1237](https://github.com/jmcnamara/XlsxWriter/issues/1237) | On a sheet named like `O'Brien Sales`, `define_name()` skipped the name, so formulas using it showed `#NAME?`. The maintainer fixed it on main after the report. | ✅ Reported · [Fixed upstream](https://github.com/jmcnamara/XlsxWriter/commit/088dc36e7577266ad5523a8fe6860919f170cdb3) |
| <img src="assets/icons/blocknote.png" width="20" height="20" alt="">&nbsp; [BlockNote #3463](https://github.com/TypeCellOS/BlockNote/pull/3463) | Importing Markdown such as `_order_id` dropped the underscores and turned part of the name italic. Underscores inside words now stay as written. | ✅ Fix merged |
| <img src="assets/icons/knip.png" width="20" height="20" alt="">&nbsp; [Knip #2501](https://github.com/webpro-nl/knip/pull/2501) | Knip reported Mocha tests in subfolders as unused files when the Mocha config set `recursive`. It now reads `recursive`, `extension` and `ignore` from that config. | ✅ Fix merged |
| <img src="assets/icons/tailwind-merge.svg" width="20" height="20" alt="">&nbsp; [tailwind-merge #785](https://github.com/dcastil/tailwind-merge/pull/785) | `twMerge` kept `inline-*` and `block-*` classes next to a later `size-*` or `sr-only`, though those set the same width and height. They now override them. | ✅ Fix merged |
| <img src="assets/icons/convex.png" width="20" height="20" alt="">&nbsp; [convex-helpers #1093](https://github.com/convex/convex-helpers/pull/1093) | `ts-api-spec` and `open-api-spec` wrote broken specs when a string literal held a quote, backslash or newline. Literals are now escaped. | ✅ Fix merged |
| <img src="assets/icons/t3code.png" width="20" height="20" alt="">&nbsp; [T3 Code #47365](https://github.com/pingdotgg/t3code/issues/47365) + [#47366](https://github.com/pingdotgg/t3code/pull/47366) | A file downloaded in T3 Code's desktop browser could go missing from Downloads. Cleanup now waits until the copy to Downloads finishes. | ✅ Reported & fix merged |
| <img src="assets/icons/t3code.png" width="20" height="20" alt="">&nbsp; [T3 Code #46745](https://github.com/pingdotgg/t3code/pull/46745) | Settling a delegated task you had open landed on an empty new thread. It now opens the next thread in the sidebar, like settling any other thread. | ✅ Fix merged |

<details>
<summary>Experience</summary>

| Role | Company | Period |
| --- | --- | --- |
| Lead Software Engineer | [Smilie](https://smilie.io) | Sep 2025 – Present |
| Senior Software Engineer | [TableLink](https://table.link) | Feb – Sep 2025 |
| Software Engineer | [Farmio](https://farmio.io) | Nov 2023 – Nov 2024 |
| Database Administrator · Developer Intern · Teaching Assistant | [BINUS University](https://binus.ac.id) | Aug 2020 – Feb 2024 |

- TableLink · Shared design system, code reviews and releases for 12 engineers.
- Farmio · Turned WhatsApp messages into food orders with GPT-3.5.
- BINUS · Database administration for practical classes serving about 20,000 students per semester.

</details>

<details>
<summary>Other projects and tools</summary>

[Pomodoro Planter](https://pomoplanter.com) grows a garden as you focus. The [portfolio](https://www.johanespeter.com) uses Three.js and React Three Fiber for its interactive scenes.

- **Frontend:** TypeScript, React, Next.js, Tailwind CSS, shadcn/ui
- **Backend & data:** Node.js, PostgreSQL, Prisma, tRPC, Convex
- **Product & delivery:** Git, Vercel, Playwright
- **3D & interaction:** Three.js, React Three Fiber
- **Desktop:** Electron

</details>
