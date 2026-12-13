<div align="center">

# Johanes Peter Vincentius

<p>
  <strong>Lead Software Engineer at <a href="https://smilie.io">Smilie</a> · Creator of <a href="https://knots.work">Knots</a></strong>
</p>

<p>
  <a href="https://www.johanespeter.com">Website</a> ·
  <a href="https://www.linkedin.com/in/johanes-vincentius-714b311a4">LinkedIn</a> ·
  <a href="https://www.instagram.com/johanespeterv">Instagram</a> ·
  <a href="https://www.johanespeter.com/cv">CV</a>
</p>

</div>

---

I build the software that runs a corporate gifting business and the AI tools my team uses to ship it.

## Engineering at Smilie

I decide what to build with the people who sell, source and deliver gifts. I own the architecture and lead the engineering team from design through release.

A single order can mean pricing custom merchandise, getting artwork approved, splitting purchases across suppliers and delivering gifts to hundreds of addresses. We built the storefront and the tools that carry that order through to courier booking and reconciliation in Xero.

By September 2026, Smilie had **230+ company accounts** and **9,000+ delivery order records**. The platform recorded **4,500+ voucher activations** from January through September that year.

A client’s logo has to stay exact. I built a workflow that places the original artwork on a product mockup at the agreed print size. An AI agent checks the draft and flags issues for staff to review before publication.

## How I put coding agents to work

I built the first version of [Knots](https://knots.work), a workspace for teams and AI agents, in a week. Today teams can turn a chat into a ticket, sketch together on a whiteboard and edit a working prototype live through MCP.

I designed my agents around a simple rule. Bring the result back to the person who asked, wherever they asked.

- **WhatsApp · Iris Central** turns a conversation and screenshots into a brief for a coding agent. Iris checks that the agent reproduced the bug and verified the fix before replying in the original chat.
- **Knots · PeterBot** starts an agent in an isolated copy of the project when someone assigns it a ticket. The agent follows the project’s release rules and posts a link to the verified result. Reassigning the ticket revokes the bot’s access.
- **GitHub · Upstream Central** routes reviews, failed checks and merge conflicts back to the session that produced the patch. Weeks later, the agent can still pick up with the original reproduction and tests.

Upstream Central even maintains part of this page. Here’s [the fix I contributed to React Hook Form](https://github.com/react-hook-form/react-hook-form/pull/14118) and [the commit that added it below](https://github.com/JohanesPeterV/JohanesPeterV/commit/38a4b48b55e752e74dfa696f6743c5f0baa46329) after it merged.

---

## 💼 Experience

- At **TableLink**, I brought our Next.js and Vite apps onto one design system and supported **12 engineers** through reviews and releases.
- At **Farmio**, I used GPT-3.5 to turn WhatsApp messages into food orders.
- At **BINUS**, I maintained the practicum database for **about 20,000 students per semester**.

| Role | Company | Period |
| --- | --- | --- |
| Lead Software Engineer | [Smilie](https://smilie.io) | Sep 2025 – Present |
| Senior Software Engineer | [TableLink](https://table.link) | Feb – Sep 2025 |
| Software Engineer | [Farmio](https://farmio.io) | Nov 2023 – Nov 2024 |
| Database Administrator · Developer Intern · Teaching Assistant | [BINUS University](https://binus.ac.id) | Aug 2020 – Feb 2024 |

---

## 🌍 Open Source Highlights

23 contributions across 19 projects, including nvm, T3 Code, Playwright, Mongoose, Sentry
and Inquirer.js. Newest first.

| Project | Contribution | Status |
| --- | --- | --- |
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

---

## 🛠️ Tech Stack

- **Frontend:** TypeScript, React, Next.js, Tailwind CSS, shadcn/ui
- **Backend & data:** Node.js, PostgreSQL, Prisma, tRPC, Convex
- **Product & delivery:** Git, Vercel, Playwright
- **3D & interaction:** Three.js, React Three Fiber
- **Desktop:** Electron

---

## 🌱 Other projects

- **[Pomodoro Planter](https://pomoplanter.com)** turns focus sessions into a growing garden, with saved progress and timers that stay in sync across devices.
- **[Portfolio](https://www.johanespeter.com)** shows my work through interactive 3D scenes I built with Three.js and React Three Fiber.

---

<div align="center">

Have something in mind? Say hello on [LinkedIn](https://www.linkedin.com/in/johanes-vincentius-714b311a4).

</div>
