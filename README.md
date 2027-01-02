# Awesome Blood

[Site](https://awesome-blood.olragon.com)

> A curated list of projects for and in [Blood](https://blood-lang.org), the language from [Anomaly](https://github.com/anomalyco).

Each entry links its name to the website (or the repo), then <img src="assets/globe.svg" width="12" height="12" alt="Website"> the website and <img src="assets/github.svg" width="12" height="12" alt="GitHub"> the repo.

## Contents

- [Language](#language)
- [Learn](#learn)
- [Editor support](#editor-support)
- [Packages](#packages)
- [Command-line tools](#command-line-tools)
- [Build and packaging](#build-and-packaging)
- [Web](#web)
- [Apps by Anomaly](#apps-by-anomaly)
- [Benchmarks and tracking](#benchmarks-and-tracking)
- [Community: browsers](#community-browsers)
- [Community: libraries and frameworks](#community-libraries-and-frameworks)
- [Community: developer tools](#community-developer-tools)
- [Community: data and databases](#community-data-and-databases)
- [Community: agents and AI](#community-agents-and-ai)
- [Community: desktop apps](#community-desktop-apps)
- [Community: media](#community-media)
- [Community: games and graphics](#community-games-and-graphics)
- [Related](#related)
- [Other lists and news](#other-lists-and-news)

## Language

- [blood](https://blood-lang.org) <a href="https://blood-lang.org"><img src="assets/globe.svg" width="16" height="16" alt="Website"></a> <a href="https://github.com/anomalyco/blood"><img src="assets/github.svg" width="16" height="16" alt="GitHub"></a> - A stupidly fast language for building anything. Compiles to native code and WebAssembly; ownership checked at compile time with no GC and no lifetime parameters; functions list the services they use, so tests can swap them; property tests, model checking and structured concurrency built in. Early pre-alpha.

## Learn

- [Guide](https://github.com/anomalyco/blood/tree/HEAD/docs/guide) <a href="https://github.com/anomalyco/blood/tree/HEAD/docs/guide"><img src="assets/github.svg" width="16" height="16" alt="GitHub"></a> - The language guide, also in the terminal as `blood guide`.
- [Examples](https://github.com/anomalyco/blood/tree/HEAD/examples) <a href="https://github.com/anomalyco/blood/tree/HEAD/examples"><img src="assets/github.svg" width="16" height="16" alt="GitHub"></a> - Starter programs from hello world to a CLI, plus C interop, EasyRacer and a streaming LLM gateway.
- [Agent skill](https://github.com/anomalyco/blood/tree/HEAD/skills/blood) <a href="https://github.com/anomalyco/blood/tree/HEAD/skills/blood"><img src="assets/github.svg" width="16" height="16" alt="GitHub"></a> - The skill a coding agent reads to set up and write Blood.
- [blood-samples](https://github.com/closetheloop-dev/blood-samples) <a href="https://github.com/closetheloop-dev/blood-samples"><img src="assets/github.svg" width="16" height="16" alt="GitHub"></a> - Six small programs, each written in TypeScript, Blood and Rust with matching names, for reading Blood next to a language you know.

## Editor support

- [tree-sitter-blood](https://github.com/anomalyco/tree-sitter-blood) <a href="https://github.com/anomalyco/tree-sitter-blood"><img src="assets/github.svg" width="16" height="16" alt="GitHub"></a> - Tree-sitter grammar (generated parser mirror).
- [blood-textmate](https://github.com/anomalyco/blood-textmate) <a href="https://github.com/anomalyco/blood-textmate"><img src="assets/github.svg" width="16" height="16" alt="GitHub"></a> - TextMate grammar (`source.blood`).
- [VS Code](https://github.com/anomalyco/blood/tree/HEAD/editors/textmate) <a href="https://github.com/anomalyco/blood/tree/HEAD/editors/textmate"><img src="assets/github.svg" width="16" height="16" alt="GitHub"></a> - Syntax highlighting and bracket and comment rules.
- [Neovim](https://github.com/anomalyco/blood/tree/HEAD/editors/nvim) <a href="https://github.com/anomalyco/blood/tree/HEAD/editors/nvim"><img src="assets/github.svg" width="16" height="16" alt="GitHub"></a> - Filetype, indent and comment settings, Tree-sitter highlighting and the `blood lsp` language server.
- [Zed](https://github.com/anomalyco/blood/tree/HEAD/editors/zed) <a href="https://github.com/anomalyco/blood/tree/HEAD/editors/zed"><img src="assets/github.svg" width="16" height="16" alt="GitHub"></a> - Zed extension.
- [Sublime Text](https://github.com/anomalyco/blood/tree/HEAD/editors/sublime) <a href="https://github.com/anomalyco/blood/tree/HEAD/editors/sublime"><img src="assets/github.svg" width="16" height="16" alt="GitHub"></a> - Syntax highlighting.

## Packages

A few of the 90-odd libraries that ship in the Blood repo, next to the compiler.

- [ui](https://github.com/anomalyco/blood/tree/HEAD/pkg/ui) <a href="https://github.com/anomalyco/blood/tree/HEAD/pkg/ui"><img src="assets/github.svg" width="16" height="16" alt="GitHub"></a> - Native windows drawn on the GPU, with controls, layout, text and animation; `ui.web` for the browser.
- [sql](https://github.com/anomalyco/blood/tree/HEAD/pkg/sql) <a href="https://github.com/anomalyco/blood/tree/HEAD/pkg/sql"><img src="assets/github.svg" width="16" height="16" alt="GitHub"></a> - Maps query results to structs, over `bsqlite` (SQLite written in Blood) or the PostgreSQL client `pg`.
- [http](https://github.com/anomalyco/blood/tree/HEAD/pkg/http) <a href="https://github.com/anomalyco/blood/tree/HEAD/pkg/http"><img src="assets/github.svg" width="16" height="16" alt="GitHub"></a> - HTTP client and server with WebSockets. Its TLS is unaudited pre-alpha.
- [mcp](https://github.com/anomalyco/blood/tree/HEAD/pkg/mcp) <a href="https://github.com/anomalyco/blood/tree/HEAD/pkg/mcp"><img src="assets/github.svg" width="16" height="16" alt="GitHub"></a> - Model Context Protocol server core over `jsonrpc`, with a stdio transport.
- [verify](https://github.com/anomalyco/blood/tree/HEAD/pkg/verify) <a href="https://github.com/anomalyco/blood/tree/HEAD/pkg/verify"><img src="assets/github.svg" width="16" height="16" alt="GitHub"></a> - Model checking: test a condition in every reachable state of a finite model.
- [tui](https://github.com/anomalyco/blood/tree/HEAD/pkg/tui) <a href="https://github.com/anomalyco/blood/tree/HEAD/pkg/tui"><img src="assets/github.svg" width="16" height="16" alt="GitHub"></a> - Terminal UI toolkit on `terminal`, with no C sources.

## Command-line tools

Rewrites of everyday Unix tools, in the Blood repo under `apps/`.

- [bgrep](https://github.com/anomalyco/blood/tree/HEAD/apps/bgrep) <a href="https://github.com/anomalyco/blood/tree/HEAD/apps/bgrep"><img src="assets/github.svg" width="16" height="16" alt="GitHub"></a> - Search files with ripgrep's flags and output, `.gitignore` aware.
- [bfd](https://github.com/anomalyco/blood/tree/HEAD/apps/bfd) <a href="https://github.com/anomalyco/blood/tree/HEAD/apps/bfd"><img src="assets/github.svg" width="16" height="16" alt="GitHub"></a> - A fast, `fd`-compatible file finder.
- [bjq](https://github.com/anomalyco/blood/tree/HEAD/apps/bjq) <a href="https://github.com/anomalyco/blood/tree/HEAD/apps/bjq"><img src="assets/github.svg" width="16" height="16" alt="GitHub"></a> - Run jq filters over JSON.
- [bbat](https://github.com/anomalyco/blood/tree/HEAD/apps/bbat) <a href="https://github.com/anomalyco/blood/tree/HEAD/apps/bbat"><img src="assets/github.svg" width="16" height="16" alt="GitHub"></a> - `cat` with syntax highlighting for 24 languages, git marks and a pager, behind `bat`'s command line.
- [bdu](https://github.com/anomalyco/blood/tree/HEAD/apps/bdu) <a href="https://github.com/anomalyco/blood/tree/HEAD/apps/bdu"><img src="assets/github.svg" width="16" height="16" alt="GitHub"></a> - Interactive and scriptable disk usage analyzer.
- [bterm](https://github.com/anomalyco/blood/tree/HEAD/apps/bterm) <a href="https://github.com/anomalyco/blood/tree/HEAD/apps/bterm"><img src="assets/github.svg" width="16" height="16" alt="GitHub"></a> - A terminal emulator in native `ui` windows.
- [blood-tools](https://github.com/anomalyco/blood/tree/HEAD/apps/blood-tools) <a href="https://github.com/anomalyco/blood/tree/HEAD/apps/blood-tools"><img src="assets/github.svg" width="16" height="16" alt="GitHub"></a> - Installs shims or aliases so `rg`, `fd`, `du`, `jq` and `awk` run the Blood versions.

## Build and packaging

- [thorn](https://github.com/anomalyco/thorn) <a href="https://github.com/anomalyco/thorn"><img src="assets/github.svg" width="16" height="16" alt="GitHub"></a> - Package manager and build system with JavaScript recipes, written in Blood.
- [thorn-packages](https://github.com/anomalyco/thorn-packages) <a href="https://github.com/anomalyco/thorn-packages"><img src="assets/github.svg" width="16" height="16" alt="GitHub"></a> - The default package registry for thorn.
- [casket](https://github.com/anomalyco/casket) <a href="https://github.com/anomalyco/casket"><img src="assets/github.svg" width="16" height="16" alt="GitHub"></a> - Native build isolation for Linux and macOS, no daemon.
- [bpack](https://github.com/anomalyco/bpack) <a href="https://github.com/anomalyco/bpack"><img src="assets/github.svg" width="16" height="16" alt="GitHub"></a> - Build Linux OCI images from Dockerfiles without Docker, BuildKit or a daemon.

## Web

- [blood-web](https://github.com/anomalyco/blood-web) <a href="https://github.com/anomalyco/blood-web"><img src="assets/github.svg" width="16" height="16" alt="GitHub"></a> - Unified web framework: SSG, SSR, streaming, islands, live and SPA.

## Apps by Anomaly

- [switchblade](https://anoma.ly/switchblade/) <a href="https://anoma.ly/switchblade/"><img src="assets/globe.svg" width="16" height="16" alt="Website"></a> <a href="https://github.com/anomalyco/switchblade"><img src="assets/github.svg" width="16" height="16" alt="GitHub"></a> - Native keyboard launcher for macOS, Windows and Linux.
- [bloodshot](https://github.com/anomalyco/bloodshot) <a href="https://github.com/anomalyco/bloodshot"><img src="assets/github.svg" width="16" height="16" alt="GitHub"></a> - A code-first film studio.
- [blood-discord-bot](https://github.com/anomalyco/blood-discord-bot) <a href="https://github.com/anomalyco/blood-discord-bot"><img src="assets/github.svg" width="16" height="16" alt="GitHub"></a> - Zero-dependency Discord REST API v10 MCP server.

## Benchmarks and tracking

- [blood-benchmarks](https://github.com/anomalyco/blood-benchmarks) <a href="https://github.com/anomalyco/blood-benchmarks"><img src="assets/github.svg" width="16" height="16" alt="GitHub"></a> - Reproducible, zero-unsafe benchmarks against Rust, C, C++, Go and Zig.
- [blood-watch](https://blood-watch.kit-langton.workers.dev) <a href="https://blood-watch.kit-langton.workers.dev"><img src="assets/globe.svg" width="16" height="16" alt="Website"></a> <a href="https://github.com/anomalyco/blood-watch"><img src="assets/github.svg" width="16" height="16" alt="GitHub"></a> - Tracks public Blood repositories on GitHub. Written in Blood.
- [blood-vs-odin](https://github.com/MartinMikusat/2026-12-28-blood-vs-odin) <a href="https://github.com/MartinMikusat/2026-12-28-blood-vs-odin"><img src="assets/github.svg" width="16" height="16" alt="GitHub"></a> - Reproducible Blood vs Odin slicing-engine benchmark.

## Community: browsers

Two browsers with engines of their own, both written in Blood.

- [Blood Browser](https://bloodbrowser.context.dev) <a href="https://bloodbrowser.context.dev"><img src="assets/globe.svg" width="16" height="16" alt="Website"></a> <a href="https://github.com/context-dot-dev/blood-browser"><img src="assets/github.svg" width="16" height="16" alt="GitHub"></a> - A whole headless browser in one 26 MB file, for scraping and automation: HTML, text, screenshots, crawling, MCP, and your Playwright, Puppeteer or Selenium scripts. No Chromium inside. Linux, macOS, Windows, or `npx`.
- [Hemoglobin](https://www.hemoglobin.io) <a href="https://www.hemoglobin.io"><img src="assets/globe.svg" width="16" height="16" alt="Website"></a> <a href="https://github.com/G-man3207/Hemoglobin"><img src="assets/github.svg" width="16" height="16" alt="GitHub"></a> - A desktop browser you can share with your coding agent: it joins the tab you have open, once you say yes. Its own HTML, CSS, layout, JavaScript, video and network code in one 38 MB program, built-in ad blocking. Linux, macOS, Windows.

## Community: libraries and frameworks

- [pulse](https://simonepelosi.github.io/pulse/) <a href="https://simonepelosi.github.io/pulse/"><img src="assets/globe.svg" width="16" height="16" alt="Website"></a> <a href="https://github.com/simonepelosi/pulse"><img src="assets/github.svg" width="16" height="16" alt="GitHub"></a> - A minimal, low-overhead HTTP web framework, with opt-in OpenAPI 3.1 and Swagger UI.
- [plasma-ui](https://github.com/zomlit/plasma-ui) <a href="https://github.com/zomlit/plasma-ui"><img src="assets/github.svg" width="16" height="16" alt="GitHub"></a> - Desktop component library on `ui` and `ui.kit`.
- [blood-raft](https://github.com/mr-karan/blood-raft) <a href="https://github.com/mr-karan/blood-raft"><img src="assets/github.svg" width="16" height="16" alt="GitHub"></a> - Experimental sans-I/O Raft consensus library, wire-compatible with hashicorp/raft v3, verified with `verify`.
- [Fanglet](https://github.com/NavidGhoreyshi/Fanglet) <a href="https://github.com/NavidGhoreyshi/Fanglet"><img src="assets/github.svg" width="16" height="16" alt="GitHub"></a> - Write Chromium MV3 popup extensions in Blood, compiled to WASM.
- [blood-lang-deepgram](https://github.com/blackgirlbytes/blood-lang-deepgram) <a href="https://github.com/blackgirlbytes/blood-lang-deepgram"><img src="assets/github.svg" width="16" height="16" alt="GitHub"></a> - Unofficial Deepgram SDK.
- [blevm](https://github.com/Oighty/blevm) <a href="https://github.com/Oighty/blevm"><img src="assets/github.svg" width="16" height="16" alt="GitHub"></a> - Ethereum Virtual Machine, after alloy-rs/evm2.
- [blood-solid](https://github.com/jamesward/blood-solid) <a href="https://github.com/jamesward/blood-solid"><img src="assets/github.svg" width="16" height="16" alt="GitHub"></a> - Solid modelling for 3D printing: write a shape as code, get an STL or 3MF file.
- [bloodletter](https://github.com/jamesward/bloodletter) <a href="https://github.com/jamesward/bloodletter"><img src="assets/github.svg" width="16" height="16" alt="GitHub"></a> - A slicer for 3D printing that turns a mesh or STL file into G-code, as a library or WebAssembly.
- [blood-open-responses](https://github.com/jamesward/blood-open-responses) <a href="https://github.com/jamesward/blood-open-responses"><img src="assets/github.svg" width="16" height="16" alt="GitHub"></a> - Client and server for the Open Responses API over HTTP, event streams and WebSockets.
- [mcpx](https://github.com/jamesward/blood-mcp) <a href="https://github.com/jamesward/blood-mcp"><img src="assets/github.svg" width="16" height="16" alt="GitHub"></a> - Adds Streamable HTTP, sessions, authorization, a client and the Tasks, Skills and MCP Apps extensions to the MCP core that ships with Blood.
- [blood-githttp](https://github.com/jamesward/blood-githttp) <a href="https://github.com/jamesward/blood-githttp"><img src="assets/github.svg" width="16" height="16" alt="GitHub"></a> - Read-only client for remote git repositories over smart HTTP, without running `git`.
- [blood-fetch](https://github.com/jamesward/blood-fetch) <a href="https://github.com/jamesward/blood-fetch"><img src="assets/github.svg" width="16" height="16" alt="GitHub"></a> - Fetches URLs that someone else chose, with SSRF checks, redirect handling and limits on size and time.
- [blood-html](https://github.com/jamesward/blood-html) <a href="https://github.com/jamesward/blood-html"><img src="assets/github.svg" width="16" height="16" alt="GitHub"></a> - Reads and writes HTML, with templates and stylesheets checked against the HTML spec at compile time.
- [bloodstain](https://github.com/jamesward/bloodstain) <a href="https://github.com/jamesward/bloodstain"><img src="assets/github.svg" width="16" height="16" alt="GitHub"></a> - Turns Blood source into syntax-coloured HTML, with no JavaScript.
- [blood-jwt](https://github.com/jamesward/blood-jwt) <a href="https://github.com/jamesward/blood-jwt"><img src="assets/github.svg" width="16" height="16" alt="GitHub"></a> - Adds RSA and ECDSA signatures, JWKs and rotating remote key sets to the JWT package that ships with Blood.
- [blood-feed](https://github.com/jamesward/blood-feed) <a href="https://github.com/jamesward/blood-feed"><img src="assets/github.svg" width="16" height="16" alt="GitHub"></a> - Reads RSS and Atom feeds into items with plain-text fields.
- [blood-testcontainers](https://github.com/jamesward/blood-testcontainers) <a href="https://github.com/jamesward/blood-testcontainers"><img src="assets/github.svg" width="16" height="16" alt="GitHub"></a> - Starts Docker containers from `blood test`, waits until they are ready and removes them afterwards.
- [blood-in-blood](https://github.com/jamesward/blood-in-blood) <a href="https://github.com/jamesward/blood-in-blood"><img src="assets/github.svg" width="16" height="16" alt="GitHub"></a> - Runs untrusted Blood source with no access to files or the network, using the front end and interpreter of the Blood compiler. Not security reviewed.
- [Blood Oath](https://blood-oath.dev) <a href="https://blood-oath.dev"><img src="assets/globe.svg" width="16" height="16" alt="Website"></a> <a href="https://github.com/baronunread/blood-oath"><img src="assets/github.svg" width="16" height="16" alt="GitHub"></a> - Accounts and sign-in for Blood apps: passwords, GitHub, passkeys, two-factor and sessions. Not for real users yet.
- [Blust](https://blust.dev) <a href="https://blust.dev"><img src="assets/globe.svg" width="16" height="16" alt="Website"></a> <a href="https://github.com/amragaey/blust"><img src="assets/github.svg" width="16" height="16" alt="GitHub"></a> - A small web framework for HTTP and JSON APIs; CORS, auth, sessions and TLS plug in as add-ons.
- [zrowui](https://ui.zrow.dev) <a href="https://ui.zrow.dev"><img src="assets/globe.svg" width="16" height="16" alt="Website"></a> <a href="https://github.com/StringNick/zrowui"><img src="assets/github.svg" width="16" height="16" alt="GitHub"></a> - UI engine drawn on the GPU: one tree of views for macOS, Windows, Linux, iOS, Android and the web.
- [Blood Native](https://github.com/erkamyaman/blood-native) <a href="https://github.com/erkamyaman/blood-native"><img src="assets/github.svg" width="16" height="16" alt="GitHub"></a> - Write iOS and Android apps in Blood, rendered through Expo or the experimental Plasma hosts.
- [bloodterm](https://cleto.dev/bloodterm/) <a href="https://cleto.dev/bloodterm/"><img src="assets/globe.svg" width="16" height="16" alt="Website"></a> <a href="https://github.com/luiscleto/bloodterm"><img src="assets/github.svg" width="16" height="16" alt="GitHub"></a> - Touch-first web terminal component with its core written in Blood.
- [btorrent](https://github.com/nexxeln/btorrent) <a href="https://github.com/nexxeln/btorrent"><img src="assets/github.svg" width="16" height="16" alt="GitHub"></a> - BitTorrent library that follows libtorrent, with a C interface and a Python module. Early release.
- [V8 in Blood](https://github.com/yvescomputer/v8-blood) <a href="https://github.com/yvescomputer/v8-blood"><img src="assets/github.svg" width="16" height="16" alt="GitHub"></a> - A JavaScript engine that rewrites V8 in Blood, with an interpreter, an optimizing compiler and regexps. An experiment, not for untrusted code.
- [BloodKit](https://github.com/luizsdev/BloodKit) <a href="https://github.com/luizsdev/BloodKit"><img src="assets/github.svg" width="16" height="16" alt="GitHub"></a> - 46 native Blood modules for images, audio, text, tables and geometry, callable from Swift, JavaScript, Python or C.
- [blood-currency](https://leonibeldev.github.io/blood-currency/) <a href="https://leonibeldev.github.io/blood-currency/"><img src="assets/globe.svg" width="16" height="16" alt="Website"></a> <a href="https://github.com/LeonibelDev/blood-currency"><img src="assets/github.svg" width="16" height="16" alt="GitHub"></a> - ISO 4217 currency data and country-to-currency lookup in pure Blood.

## Community: developer tools

- [firecrawl-blood](https://github.com/kllymx/firecrawl-blood) <a href="https://github.com/kllymx/firecrawl-blood"><img src="assets/github.svg" width="16" height="16" alt="GitHub"></a> - Firecrawl Local rebuilt in Blood as `fcb`, an 8.8 MB binary: scrape, crawl, map, the Firecrawl API with `serve`, and an MCP server. A personal experiment, not an official release.
- [Coldblood](https://coldblood.dev) <a href="https://coldblood.dev"><img src="assets/globe.svg" width="16" height="16" alt="Website"></a> <a href="https://github.com/0motionguy/coldblood"><img src="assets/github.svg" width="16" height="16" alt="GitHub"></a> - Turns web pages, PDFs and Office files into Markdown and crawls websites; its engines are Blood, built to WebAssembly.
- [blood-bank](https://arxhr007.github.io/blood-bank/) <a href="https://arxhr007.github.io/blood-bank/"><img src="assets/globe.svg" width="16" height="16" alt="Website"></a> <a href="https://github.com/arxhr007/blood-bank"><img src="assets/github.svg" width="16" height="16" alt="GitHub"></a> - 500+ command-line tools (ls, head, awk...) rewritten in Blood, for Linux and Windows.
- [bnpm](https://kumarrishav.github.io/bnpm/) <a href="https://kumarrishav.github.io/bnpm/"><img src="assets/globe.svg" width="16" height="16" alt="Website"></a> <a href="https://github.com/kumarrishav/bnpm"><img src="assets/github.svg" width="16" height="16" alt="GitHub"></a> - Node.js package manager: global virtual store, pnpm-style isolation, compatible with npm, pnpm and Bun.
- [baws](https://github.com/rgodha24/baws) <a href="https://github.com/rgodha24/baws"><img src="assets/github.svg" width="16" height="16" alt="GitHub"></a> - The AWS CLI v2 as one native binary.
- [try-blood](https://github.com/tobi/try-blood) <a href="https://github.com/tobi/try-blood"><img src="assets/github.svg" width="16" height="16" alt="GitHub"></a> - Inline fuzzy picker for throwaway workspaces, with native and Cosmopolitan builds.
- [spoor](https://getspoor.dev) <a href="https://getspoor.dev"><img src="assets/globe.svg" width="16" height="16" alt="Website"></a> <a href="https://github.com/Zozi96/spoor"><img src="assets/github.svg" width="16" height="16" alt="GitHub"></a> - Indexed code search for AI agents: mmap trigram index, daemon, token-budgeted output, MCP server.
- [blood-mutants](https://github.com/jackrdye/blood-mutants) <a href="https://github.com/jackrdye/blood-mutants"><img src="assets/github.svg" width="16" height="16" alt="GitHub"></a> - Parallel mutation testing for Blood code.
- [bloc](https://github.com/nezirz/bloc) <a href="https://github.com/nezirz/bloc"><img src="assets/github.svg" width="16" height="16" alt="GitHub"></a> - Counts lines of code, with cloc comparisons and benchmark data.
- [wmic-blood](https://github.com/jasonulbright/wmic-blood) <a href="https://github.com/jasonulbright/wmic-blood"><img src="assets/github.svg" width="16" height="16" alt="GitHub"></a> - Research port of WMIC.
- [Toolbox](https://github.com/TheLinuxITGuy/Toolbox) <a href="https://github.com/TheLinuxITGuy/Toolbox"><img src="assets/github.svg" width="16" height="16" alt="GitHub"></a> - Linux desktop app to install and remove apps, change the mouse cursor and run admin tasks with one click.
- [dsh-mirror-blood](https://github.com/chrisedington/dsh-mirror-blood) <a href="https://github.com/chrisedington/dsh-mirror-blood"><img src="assets/github.svg" width="16" height="16" alt="GitHub"></a> - Watch DeepSeek Harness sessions work, and join in, from your terminal.
- [hemogram](https://github.com/Maty910/hemogram) <a href="https://github.com/Maty910/hemogram"><img src="assets/github.svg" width="16" height="16" alt="GitHub"></a> - Read-only context lens over OpenCode, Engram and an Obsidian vault.
- [bpip](https://github.com/tryalan-ai/bpip) <a href="https://github.com/tryalan-ai/bpip"><img src="assets/github.svg" width="16" height="16" alt="GitHub"></a> - A reimplementation of `pip` as one native binary. Experimental.
- [ReBlood](https://github.com/Chanzhaoyu/reblood) <a href="https://github.com/Chanzhaoyu/reblood"><img src="assets/github.svg" width="16" height="16" alt="GitHub"></a> - Live reload: rebuilds and restarts a Blood app on save, keeping the old build running if the new one fails to compile.
- [vrakhir](https://github.com/sergiotapia/vrakhir) <a href="https://github.com/sergiotapia/vrakhir"><img src="assets/github.svg" width="16" height="16" alt="GitHub"></a> - SEO, readability and AI-search audits of a file, URL or whole site from the command line, with a fix line for each issue.
- [tm](https://github.com/nicknisi/tm) <a href="https://github.com/nicknisi/tm"><img src="assets/github.svg" width="16" height="16" alt="GitHub"></a> - tmux session switcher with a grid or list of live pane previews.
- [cautio](https://github.com/sheikheddy/cautio) <a href="https://github.com/sheikheddy/cautio"><img src="assets/github.svg" width="16" height="16" alt="GitHub"></a> - Read-only terminal search over ArchiveBox libraries and folders of saved web pages, PDFs and Markdown.
- [bloodtop](https://github.com/sauryagur/bloodtop) <a href="https://github.com/sauryagur/bloodtop"><img src="assets/github.svg" width="16" height="16" alt="GitHub"></a> - Linux terminal system monitor with CPU, memory, disk, network and a process tree.
- [Bloodfetch](https://github.com/0xmmhh/bloodfetch) <a href="https://github.com/0xmmhh/bloodfetch"><img src="assets/github.svg" width="16" height="16" alt="GitHub"></a> - A terminal snapshot of a local Git repository, inspired by Onefetch.
- [omarchy-blood](https://ob.skelett.ai/) <a href="https://ob.skelett.ai/"><img src="assets/globe.svg" width="16" height="16" alt="Website"></a> <a href="https://github.com/klownDEV/omarchy-blood"><img src="assets/github.svg" width="16" height="16" alt="GitHub"></a> - CLI, desktop app and bar widgets that check an Omarchy desktop for shortcut conflicts, CPU spikes and package problems.
- [Octopus](https://github.com/cinderflaer/octopus) <a href="https://github.com/cinderflaer/octopus"><img src="assets/github.svg" width="16" height="16" alt="GitHub"></a> - A low-memory runtime for Gecko browsers: an allocator, a memory reaper, a preload cache and an MCP server for browser use.
- [Blood experiments](https://github.com/Matthew-Eucaristo/blood-experiments) <a href="https://github.com/Matthew-Eucaristo/blood-experiments"><img src="assets/github.svg" width="16" height="16" alt="GitHub"></a> - Rewrites of parts of FFmpeg, jq, grep and an HTTP server, each measured against the original.

## Community: data and databases

- [BloodDB](https://github.com/0xkernveil/BloodDB) <a href="https://github.com/0xkernveil/BloodDB"><img src="assets/github.svg" width="16" height="16" alt="GitHub"></a> - Git for local data and agent memory: a single-file versioned database with branches, 3-way merge, SIMD vector search and WASM.
- [SimpleDB_Blood](https://github.com/ryogrid/SimpleDB_Blood) <a href="https://github.com/ryogrid/SimpleDB_Blood"><img src="assets/github.svg" width="16" height="16" alt="GitHub"></a> - A port of SimpleDB 3.4, the teaching RDBMS from Database Design and Implementation, from Java.
- [blood-multisql](https://github.com/mtoranzo/blood-multisql) <a href="https://github.com/mtoranzo/blood-multisql"><img src="assets/github.svg" width="16" height="16" alt="GitHub"></a> - Windows app that runs SQL scripts on many SQL Server and PostgreSQL databases at once, validating first.
- [Bloodling](https://github.com/Mamdouh66/bloodling) <a href="https://github.com/Mamdouh66/bloodling"><img src="assets/github.svg" width="16" height="16" alt="GitHub"></a> - Converts PDFs, scans, office documents, web pages and email to Markdown, HTML or JSON; an unofficial rewrite of Docling. Beta.
- [b-gres](https://github.com/areai51/b-gres) <a href="https://github.com/areai51/b-gres"><img src="assets/github.svg" width="16" height="16" alt="GitHub"></a> - macOS Postgres client that only connects to databases on the same machine.

## Community: agents and AI

- [BloodBag](https://blood.so/) <a href="https://blood.so/"><img src="assets/globe.svg" width="16" height="16" alt="Website"></a> <a href="https://github.com/ItIsCuthNotCup/bloodbag"><img src="assets/github.svg" width="16" height="16" alt="GitHub"></a> - An agent skill and plugin that makes coding agents default to Blood and to SHA-256-verified Blood CLI tools, for Claude Code, Codex, Cursor, OpenCode and others.
- [vein](https://github.com/GatienBoquet/vein) <a href="https://github.com/GatienBoquet/vein"><img src="assets/github.svg" width="16" height="16" alt="GitHub"></a> - A small coding agent for the terminal, one 8 MB program.
- [nanocode-blood](https://github.com/nanocodexyz/nanocode-blood) <a href="https://github.com/nanocodexyz/nanocode-blood"><img src="assets/github.svg" width="16" height="16" alt="GitHub"></a> - Durable agent runtime: zero-import WASM on Cloudflare Durable Objects, with a chat UI.
- [blood-stt](https://github.com/forktheseguys/blood-stt) <a href="https://github.com/forktheseguys/blood-stt"><img src="assets/github.svg" width="16" height="16" alt="GitHub"></a> - Five speech-to-text engines.
- [bloodgpt](https://github.com/kasperjunge/bloodgpt) <a href="https://github.com/kasperjunge/bloodgpt"><img src="assets/github.svg" width="16" height="16" alt="GitHub"></a> - The smallest complete GPT you can train in Blood.
- [hemostat](https://github.com/DarkeTech/hemostat) <a href="https://github.com/DarkeTech/hemostat"><img src="assets/github.svg" width="16" height="16" alt="GitHub"></a> - Screens untrusted text and links before an agent acts on them.

## Community: desktop apps

- [BloodDesk](https://github.com/Dafenxz0/blooddesk) <a href="https://github.com/Dafenxz0/blooddesk"><img src="assets/github.svg" width="16" height="16" alt="GitHub"></a> - Remote desktop in a ~1.4 MB binary: browser, desktop and Android viewers, H.265/HDR10 GPU encode, its own WebRTC stack.
- [Bleed](https://bleed.build) <a href="https://bleed.build"><img src="assets/globe.svg" width="16" height="16" alt="Website"></a> <a href="https://github.com/R44VC0RP/bleed"><img src="assets/github.svg" width="16" height="16" alt="GitHub"></a> - A design tool for people and agents: layout, photo editing, live shaders and code on one canvas, with an MCP server and a CLI. Runs in the browser; the desktop builds are written in Blood.
- [Transfuse](https://github.com/s-kris/transfuse) <a href="https://github.com/s-kris/transfuse"><img src="assets/github.svg" width="16" height="16" alt="GitHub"></a> - A 1.7 MB API client for Mac, Windows and Linux. Imports Postman and Bruno collections, keeps requests as `.http` files, no account.
- [Bloodcast](https://github.com/ChloeVPin/Bloodcast) <a href="https://github.com/ChloeVPin/Bloodcast"><img src="assets/github.svg" width="16" height="16" alt="GitHub"></a> - A small launcher for macOS and Linux with native Liquid Glass: apps, answers, clipboard history kept in memory only, files, windows, your own commands.
- [Blood Trail](https://github.com/YAN-XBT/bloodtrail) <a href="https://github.com/YAN-XBT/bloodtrail"><img src="assets/github.svg" width="16" height="16" alt="GitHub"></a> - A CCleaner alternative for Windows and Mac that also shows what apps do behind your back: memory, CPU, servers they talk to, microphone and camera use, junk, startup items. No telemetry, no admin rights.
- [bloodym](https://github.com/gusquadri/bloodym) <a href="https://github.com/gusquadri/bloodym"><img src="assets/github.svg" width="16" height="16" alt="GitHub"></a> - YouTube Music player for Mac and Linux with its own audio engine.
- [Bloodrop](https://github.com/korefs/bloodrop) <a href="https://github.com/korefs/bloodrop"><img src="assets/github.svg" width="16" height="16" alt="GitHub"></a> - Share files from your PC to any browser, peer to peer over WebRTC, no account.
- [bloodtls](https://github.com/doganaydindev/bloodtls) <a href="https://github.com/doganaydindev/bloodtls"><img src="assets/github.svg" width="16" height="16" alt="GitHub"></a> - TLS and HTTP security posture scanner with a native UI.
- [3Bloodicom](https://3bloodicom.threeb.dev) <a href="https://3bloodicom.threeb.dev"><img src="assets/globe.svg" width="16" height="16" alt="Website"></a> <a href="https://github.com/threebdev/3Bloodicom"><img src="assets/github.svg" width="16" height="16" alt="GitHub"></a> - DICOM library and viewer for X-ray, CT and MRI. Not for diagnosis.
- [Hemopty](https://hemopty.nathanbensoussan.me) <a href="https://hemopty.nathanbensoussan.me"><img src="assets/globe.svg" width="16" height="16" alt="Website"></a> <a href="https://github.com/nathbns/hemopty"><img src="assets/github.svg" width="16" height="16" alt="GitHub"></a> - Terminal for macOS and Linux with tabs and splits, configured entirely by text.
- [ichor](https://github.com/sendilkumarn/bloodyhell) <a href="https://github.com/sendilkumarn/bloodyhell"><img src="assets/github.svg" width="16" height="16" alt="GitHub"></a> - A terminal emulator for macOS and Linux, inspired by Ghostty. An experiment.
- [Bloodnote](https://github.com/ahmed-dev25/bloodnote) <a href="https://github.com/ahmed-dev25/bloodnote"><img src="assets/github.svg" width="16" height="16" alt="GitHub"></a> - Local-first Markdown notes app for Windows that opens an Obsidian-compatible vault.
- [KindleDrop](https://github.com/shekarsiri/kindledrop) <a href="https://github.com/shekarsiri/kindledrop"><img src="assets/github.svg" width="16" height="16" alt="GitHub"></a> - Mac app to browse, send, sort and delete the books on a Kindle Scribe over USB.
- [Leech](https://leech-mac.vercel.app/) <a href="https://leech-mac.vercel.app/"><img src="assets/globe.svg" width="16" height="16" alt="Website"></a> <a href="https://github.com/cyriltovena/leech"><img src="assets/github.svg" width="16" height="16" alt="GitHub"></a> - Disk explorer that finds large files, reviews worktrees and clears build caches.
- [Vein](https://github.com/AidenGeunGeun/Vein) <a href="https://github.com/AidenGeunGeun/Vein"><img src="assets/github.svg" width="16" height="16" alt="GitHub"></a> - Mac app that records and transcribes audio and video on the device into timestamped Markdown.
- [Omarchy Media Writer](https://github.com/TheLinuxITGuy/omarchy-media-writer) <a href="https://github.com/TheLinuxITGuy/omarchy-media-writer"><img src="assets/github.svg" width="16" height="16" alt="GitHub"></a> - Downloads, writes and verifies an Omarchy USB installer.
- [Blood Bar](https://github.com/tuancookiez-hub/blood-bar) <a href="https://github.com/tuancookiez-hub/blood-bar"><img src="assets/github.svg" width="16" height="16" alt="GitHub"></a> - A Windows 11 taskbar drawn as liquid blood that follows the pointer.
- [BloodBar](https://github.com/byshamlu/BloodBar) <a href="https://github.com/byshamlu/BloodBar"><img src="assets/github.svg" width="16" height="16" alt="GitHub"></a> - macOS menu bar monitor for CPU, memory, network, disk and battery.
- [Blood OS](https://github.com/rezk2ll/blood-os) <a href="https://github.com/rezk2ll/blood-os"><img src="assets/github.svg" width="16" height="16" alt="GitHub"></a> - A desktop operating system written from scratch, from the boot sector to a web browser.

## Community: media

- [smear](https://github.com/alecharmon/smear) <a href="https://github.com/alecharmon/smear"><img src="assets/github.svg" width="16" height="16" alt="GitHub"></a> - Audio and video tools with an FFmpeg-compatible command line, for macOS and Linux.
- [blood-studio](https://github.com/maschad96/blood-studio) <a href="https://github.com/maschad96/blood-studio"><img src="assets/github.svg" width="16" height="16" alt="GitHub"></a> - A macOS movie studio: turn an idea into a film, or remake a clip shot for shot.

## Community: games and graphics

- [Fletch](https://jonathanperis.dev/fletch/) <a href="https://jonathanperis.dev/fletch/"><img src="assets/globe.svg" width="16" height="16" alt="Website"></a> <a href="https://github.com/jonathanperis/fletch"><img src="assets/github.svg" width="16" height="16" alt="GitHub"></a> - 2D and 3D game and graphics engine: zero-FFI core, 7 targets, hot loops proved.
- [SANG](https://github.com/96Ems/SANG) <a href="https://github.com/96Ems/SANG"><img src="assets/github.svg" width="16" height="16" alt="GitHub"></a> - A 2.5D and 3D game engine library.
- [bone-engine](https://github.com/tuancookiez-hub/bone-engine) <a href="https://github.com/tuancookiez-hub/bone-engine"><img src="assets/github.svg" width="16" height="16" alt="GitHub"></a> - 2D and 3D engine for phone games. Early preview.
- [deluge-blood](https://github.com/orderandchaos-mkII/deluge-blood) <a href="https://github.com/orderandchaos-mkII/deluge-blood"><img src="assets/github.svg" width="16" height="16" alt="GitHub"></a> - 3D fluid simulation (PIC/FLIP/APIC) and a dielectric raytracer.
- [droplets](https://github.com/sacenox/droplets) <a href="https://github.com/sacenox/droplets"><img src="assets/github.svg" width="16" height="16" alt="GitHub"></a> - Browser puzzle game: guide blood droplets through a glass-cased plaster diorama.
- [The Cavern of the Evil Wizard](https://github.com/johnnygreco/the-cavern) <a href="https://github.com/johnnygreco/the-cavern"><img src="assets/github.svg" width="16" height="16" alt="GitHub"></a> - A text adventure, with its films made in bloodshot.

## Related

Not written in Blood, but part of the same stack.

- [Rune](https://github.com/anomalyco/rune) <a href="https://github.com/anomalyco/rune"><img src="assets/github.svg" width="16" height="16" alt="GitHub"></a> - GPU-rendered Rust UI framework for macOS, Windows, Linux, iOS, Android and the web; every app can run headless for agents. A Blood `ui` package is set to become "blood rune".

## Other lists and news

More places that track Blood projects.

- [awesome-blood (Hashgraph Online)](https://github.com/hashgraph-online/awesome-blood) <a href="https://github.com/hashgraph-online/awesome-blood"><img src="assets/github.svg" width="16" height="16" alt="GitHub"></a> - Packages, libraries, tools, apps and examples.
- [awesome-blood (TechDev009)](https://techdev009.github.io/awesome-blood/) <a href="https://techdev009.github.io/awesome-blood/"><img src="assets/globe.svg" width="16" height="16" alt="Website"></a> <a href="https://github.com/TechDev009/awesome-blood"><img src="assets/github.svg" width="16" height="16" alt="GitHub"></a> - An interactive directory of 1,300+ repositories built with Blood.
- [awesome-blood (Build on Blood)](https://github.com/build-on-blood/awesome-blood) <a href="https://github.com/build-on-blood/awesome-blood"><img src="assets/github.svg" width="16" height="16" alt="GitHub"></a> - Tools, libraries, benchmarks and learning resources.
- [blood-agents](https://github.com/build-on-blood/blood-agents) <a href="https://github.com/build-on-blood/blood-agents"><img src="assets/github.svg" width="16" height="16" alt="GitHub"></a> - Agent runtimes, LLM engines and agent infrastructure built on Blood.
- [ecosystem-watch](https://github.com/build-on-blood/ecosystem-watch) <a href="https://github.com/build-on-blood/ecosystem-watch"><img src="assets/github.svg" width="16" height="16" alt="GitHub"></a> - A read-only record of projects built with Blood: verified builds, digests, open leads.
- [State of Blood](https://github.com/build-on-blood/state-of-blood) <a href="https://github.com/build-on-blood/state-of-blood"><img src="assets/github.svg" width="16" height="16" alt="GitHub"></a> - A weekly dispatch of new Blood builds.
- [awesome-blood (devswha)](https://devswha.github.io/awesome-blood/) <a href="https://devswha.github.io/awesome-blood/"><img src="assets/globe.svg" width="16" height="16" alt="Website"></a> <a href="https://github.com/devswha/awesome-blood"><img src="assets/github.svg" width="16" height="16" alt="GitHub"></a> - Star-ranked list of projects and learning resources, built with Blood.
- [awesome-blood](https://github.com/iambsp/awesome-blood) <a href="https://github.com/iambsp/awesome-blood"><img src="assets/github.svg" width="16" height="16" alt="GitHub"></a> - Another list of projects built with Blood, each entry checked against its own repository.

## Contributing

Read [contributing.md](contributing.md). Edit `data/entries.json`, then run `bun scripts/build.ts`.
