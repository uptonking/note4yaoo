---
title: dev-ing-toys-prompts
tags: [dev, prompt, toys]
created: 2026-04-11T01:31:00.503Z
modified: 2026-04-11T01:31:17.720Z
---

# dev-ing-toys-prompts

# guide

- warning
  - 少用subagents, 碰到网络问题或程序崩溃时， 恢复很难，并且中转站经常中断时会丢失subtask信息然后多次创建subagents执行重复的explore
# coding-xp
- coding的时候容易困惑和迷茫，特别是在处理未知问题和疑难问题的时候， 此时不要凭空猜想，寻找现有项目或主流项目的相似点、参考点，然后改进、迁移
  - 最好将灵感项目打开再浏览器或桌面，这样休息后可以进一步反思

- 有时agent会不停的改代码优化架构， api/format 就出现 v1/v2/v3 的混乱场景
  - 不要一直和agent聊架构， 直接和agent强调核心需求和核心流程， 优先主流程，细节不重要
  - 可以反问AI，为什么要做大的架构变更，现有的架构有什么问题， 新的架构解决了什么问题

- 
- 
- 
- 
- 
- 

# coding-harness-xp
- ai长时间工作改代码/加测试后， build/testing/io 花费的时间可能过多， 要定期优化
  - 可以白天高峰期慢的时候优化testing, 晚上全速work

- 有些常用工具AI也记不住API, 比如pdfium, 可以将代码clone到本地让ai理解

- task/goal的描述要用具体的features/bugs， 否则ai也找不到重点甚至偏移
  - ai工作时也可以直接发送instruction/goal来提醒

- ai容易工作一小段时间就停止然后提示你next, 有时候感觉是无底洞
  - /goal 可以让ai专注于目标

- ❓ 有些提示词不小心输入错误或复制粘贴错位会导致llm始终保持错误的指令/记忆

- 
- 
- 
- 
- 
- 
- 

- code-port/translation
  - 也可直接给明确的转译代码指令比模糊的rewrite更有效
  - 比如直接按模块按文件逐个转译，准确度更高，但可要求风格转换

## code-port/rewrite

- 优先 client/server architecture with sdk, 这样frontend/cli 都可以通过sdk来实现，避免重复
# prompts 🔠

## 📌 begonia(superdoc/ailovedoc)

> powerful text and doc editing solution for the agent era. 

- goals
  - pagination
  - virtualized render
  - track-change
  - multi-column layout
  - hybrid table and doc

project `superdoc` (at folder `../superdoc` ) implements reads, renders, edits, and writes and automates `.docx` files in the browser, headless on the server, and within AI agent workflows. but it is AGPL licensed. 
- the final goal is to implement a framework-agnostic, modular, extensible, headless ai docx editing solution named `begonia` similar to `superdoc` in current folder to avoid the licensing issues.
- begonia should be implemented in a modular and extensible architecture, with functional programming style.

- you have migrated/reimplemented some features from superdoc to begonia.

- 
- 

- feature-by-feature file map may have licensing risk. you can do it, but please use similar file/folder names instead of the same file/folder names as the original. you can also use similar implementation logic for features, but MUST not use the same function/variable names as the original. please make sure your feature implementation correct and extensible, without licensing issues.
- in your implementation, you can also improve the code logic for features and make your implementation correct and extensible. tests are not necessary for your implementation.
- the most important feature to implement at first step is ai editing with track change support, other features can be implemented later progressively. a runnable ai editing example with track change should be provided.
- you may implement code architecture and structure similar to superdoc, but rewrite it in functional programming style to avoid licensing issue. `EditorAdapter` is a good design, you might implement similar architecture. OOXML → ProseMirror handlers is powerful, you should implement your converter and handler by refrencing superdoc, but remember to avoid licensing issues. collaboration with yjs should be implemented. encryption/signing can be skipped now. you can reference as many superdoc code as possible, but remember to rewrite it to avoid license issue.
- please analyze related code and architecture, make a plan and implement your begonia project.

- please analyze git repo and code if you need, then explain to me what major features are in superdoc but missing in begonia.

- the most important feature is a powerful, robust, extensible, headless ai ooxml editing engine . 

please refactor code structure in begonia project to use similar architecture and code structure as superdoc, to make it easy to migrate more features in the future.

please recheck migrated features and improve the implementation in project begonia, make it runnable locally using npm without docker. Read core implementation logic details for major features, find possible bugs in code and fix them, make sure major features implementations are correct and extensible.

code at `./begonia` should use npm workspaces, typescript, prosemirror, yjs.

please continue to migrate features related to ooxml editing with ai agent progressively. this is the most important feature. 

- these are the most important features now, the goal is to achieve major feature pairity or even better.

you have worked on this problem several times but features are still lacking. They are the most important features at this moment, please migrate and improve it. make a plan and implement it to match major features of upstream without licensing issues.

- to achieve major feature parity with superdoc, help me choose the best option for long-term.

- please recheck logic parity detail by detail for every major feature, the goal is to achieve major feature parity(ux can differ) like superdoc for major features.

- begonia should have full feature parity matching superdoc for important/major features like document data-model, layout-engine(supports multi-column), toggling pagination, virtualized-rendering, zoom, editing engine, rich-text formatting, track-change.

- these are the most important features now, the goal is to achieve full feature pairity or even better.

- the goal now is to achieve robust and extensible ooxml editing engine with full feature parity of upstream supercode.

- the most important feature is a powerful, robust, extensible, headless ai ooxml editing engine with track change support .

- please deep research superdoc, is superdoc's solution for related feature/problem good enough? if yes, can you design a similar solution in begonia to improve it? 

- you have worked on this several times but features are still lacking. They are the most important features at this moment. DO NOT stop untill you achieve full feature parity. 

- you may deep research, and reference the upstream superdoc code(at folder `../superdoc`), you may use similar dependencies, and implement similar logic, but you should rewrite it in functional programming style without licensing issues.
- you may even do a big code refactor for begonia to match major features of superdoc in a similar architecture if it helps to make it easier to maintain and migrate more features in the long term. legacy code may be migrated or removed by rewriting.

- you might refactor/reorganize/improve the architecture/logic if it helps to make it correct, robust, extensible in the long term. only if there are obvious bugs or design defects, then you might propose big refactor or huge change. if there is only subtle bugs, just propose to improve the existing architecture.

- you may design feature parity docs at `upstream/superdoc/reports`, when you migrate/implment features, you can recheck and update it. all checking/docs/scripts related to upstream superdoc should be put in folder `upstream`. you may even design a script to automate it.
- feature parity docs may be outdated, please read related code and recheck/update.

- research and make a good design, then implement/improve begonia to match major features of superdoc, or even better than superdoc, without licensing issues.

- begonia is still beta software, you might merge/squash the db schema migrations, only use the latest schema is ok, db related compatibility is not required for now. 
- legacy/unused code might be refactored or removed. compatibility layer is not required. using only the latest code is ok.

- `./superdoc2` is a experimental toy that might be a reference for begonia in the future, just ignore all files at `./superdoc2` for now.

### draft-begonia

- yes, continue to improve.
- you may reference how superdoc implements/solves it, then do a similar or better implementation in begonia without licensing issue.

- superdoc's overall architecture is good enough to follow. Mostly begonia should use similar architecture like superdoc. you might improve the architecture/solution for begonia.
- begonia is heavily inspired by superdoc, you might refer to related code/logic for improvements or fixing issues.
- you might analyze related architecture/code and borrow good deisgn from upstream superdoc(source code at folder `../superdoc`) and rewrite it in functional-programming style for begonia to avoid licensing issues.
- it is unnecessary to search the web for superdoc details, just analyze the source code at folder `../superdoc`.

- the current goal is to improve the begonia paginated editor to have core features like superdoc editor to support good editor data model, correct caret/selection/range, powerful layout engine, flexible pagination, virtualized-render, multi-column layout, track-change. please also improve the architecture of begonia to be extensible/modular/headless like superdoc so that it will be easy to implement a v2 editor without prosemirror in the future. existing begonia v1 editor with prosemirror should become one backend implementation. core type definitions in begonia should be prosemirror agnostic.

- please recheck migrated features and improve the implementation in begonia. Analyze core data flow and implementation logic details for every major feature like editor-data-model/rich-formatting, selection range/offset/caret, document viewport/layout-engine(supports multi-column), toggling pagination, virtualized-render, zoom, track-change/diff, comment, OOXML-support, API, SDK, CLI, Agent..., 
compare the implementation logic/code of begonia with logic/code of superdoc to recheck and enhance the correctness of architecture and logic of begonia, find possible bugs in code and fix them, refactor code if you need, make sure major features implementations in begonia are correct, modular, extensible for long-term maintenance. 
- core implementation for major features should be framework-agnostic without react, ui wrappers/bindings should be sub packages, react should be used very sparingly. please improve and enhance the modular, extensible, headless core editor to be framework-agnostic, correct, robust.

- prioritize and recheck/improve major features like editor-data-model/rich-formatting, selection range/offset/caret, document viewport/layout-engine(supports multi-column), toggling pagination, virtualized-render, zoom, track-change/diff, comment, OOXML-support, API, SDK, CLI... in begonia, make related features/architecture correct, modular, extensible, robust for long-term maintenance.

- if major/important features already work without obvious bugs and have good architecture/data-flow, then you may mark current goal as achieved so that further improvements will be designed as separate goal/task.

- docs/tests/scripts might be outdated, recheck code and data flow to improve begonia.

- please recheck migrated features and improve the implementation in begonia. Analyze core data flow and implementation logic details for every major feature like , compare the implementation logic/code of begonia with logic/code of superdoc to recheck and enhance the correctness of architecture and logic in begonia, find possible bugs in code and fix them, refactor code if you need, make sure major features implementations in begonia are correct, modular, extensible for long-term maintenance. 
- recheck and improve major features/architecture in begonia, make them correct and robust without guessing, the fewer bugs, the better.

- prioritize and recheck/improve major features like editor-data-model/rich-formatting, selection range/offset/caret/focus/blur, document viewport/layout-engine(supports multi-column), toggling pagination, layout modes support vertical/horizontal/book like superdoc, multi-column layout supports unequal column widths like superdoc, virtualized-rendering should use scroll event listeners + spacer-based approach and have good support for horizontal-layout/external-container like superdoc, zoom in/out, Canvas-based text measurement, performant line-breaking like superdoc, editing with undo/redo support, track-change/diff, overlap handling in track change like superdoc, comment, OOXML-support, API, SDK, CLI, Agent.

- you may deep research, and reference the upstream superdoc code, you may use similar dependencies, and implement similar logic, but you should rewrite it in functional programming style without licensing issues. 
- core implementation in begonia for major features should be framework-agnostic without react, react should be used very sparingly. please improve and enhance the modular, extensible, headless core editor to be framework-agnostic, correct, robust.

### later-begonia

- charts and complicated shapes/drawings may be delayed.

- The current TASK is to refactor/improve the architecture of begonia to be more extensible/modular/headless like superdoc, so that it will be easy to implement a v2 editor without prosemirror in the future. 
  - Superdoc’s headless toolbar/UI already depend on a narrow host contract plus doc access, and the UI controller also uses a structural editor-like contract. These features of superdoc should be a good reference for how to improve begonia.
- a similar contract has been implemented in begonia, but not robust. 
  - existing begonia v1 editor with prosemirror should become one backend implementation. core type definitions in begonia should be prosemirror agnostic, a contract api like superdoc should be implemented.
  - related architecture/data-flow/logic should be migrated to use the new contract api, legacy architecture or code might be removed, related tests should be updated.
- For current TASK, you should focus more on refactoring/improving the functional extensible architecture/data-flow for begonia. after you finish the goal, major features of begonia should still work, full tests should still pass.

- 编辑器导出pdf: 内置FlowBlock的分页 如何实现 typst-pdf 的效果

- in superdoc, running `pnpm dev:super-editor` shows a mininal editor demo that supports to toggle pagination, and running `pnpm dev` shows a powerful editor demo that supports to toggle pagination, zoomable, toolbars, sidebars. please migrate the superdoc examples to begonia without licensing issues, and make it runnable locally in begonia. you should migrate all superdoc examples/features to a standalone package at `apps/playground`, the basic ux can be a list of editor example names at left sidebar, when click one example name, the demo will show on the right, so that it is easy to view and switch examples.
- please continue to improve and enhance begonia editor, and also improve the examples, you may add more modular examples to showcase the editing features.

- there are many smoke tests, it seems messy. can you refactor/redesign the tests as common units that are eaiser to maintain? 

- the tests/scripts/commands you just run took huge cpu/memory and is very slow. maybe there is some memory leak or lack of logic to stop running some commands/scripts/tests. 
- please recheck related implementation-logic/tests, improve it and make it correct and fast. 

- try to improve/refactor the full tests to make it faster so that full tests running within 1.5 minutes.
- improve the slow/complicated/heavy parts of tests, 
you might refactor/reorganize the tests architecture/logic to make it correct, fast, robust, maintainable in the long term.

### begonia-internals

- BrowserEditorWorkspace vs. BrowserPaginatedEditorWorkspace
  - Identical Engine Hook: Both invoke useBrowserEditorController with identical document configuration
  - Identical Toolbar Core: Both hook up an EditorToolbar wired to the editor's command host.

- BrowserEditorWorkspace
  - Direct mounting: attaches hostRef to div 
  - Browser handles layout and line breaking. No page gaps.
  - Real ProseMirror contenteditable nodes.
  - Native browser selection and blinking cursor.
  - native keyboard/mouse events hit the contenteditable element.

- BrowserPaginatedEditorWorkspace
  - Off-screen mounting: attaches hostRef to PaginatedEditingHost
  - Mathematical layout projection
  - Pure read-only DOM layout spans and blocks produced by the layout renderer.
  - calculates coordinate boxes and paints custom SVG/HTML cursor and selection rects.
  - pointer clicks hit-test document coordinates and dispatch tr.setSelection to the off-screen host, while PaginatedInputBridge routes focus and keystrokes. 

- 
- 
- 
- 
- 

### superdoc v2

project `begonia` (in current folder) is inspired by project `superdoc` v1(at folder `../superdoc` ). superdoc provides a powerful editing solution for documents like .docx. `../superdoc/packages/super-editor/src/editors/v1` is the source code for v1 editor. 
- there is a superdoc v2 editor coming soon. some work/code is already done at `./superdoc2.` 
- superdoc v2 docx-engine beta code for `@superdoc/docx-engine` package has been released at `../superdoc-v2-beta/docx-engine`, just minified code, not source code, the core file is `../superdoc-v2-beta/docx-engine/dist/docx-engine.es.js`. 
- `@superdoc/docx-engine` package is internal package at heavy testing stage, but source code is deleted by mistake, so code is lost. 

- The goal is to reimplement the source code of npm package `@superdoc/docx-engine` using typescript at `./superdoc2/docx-engine`, you have implemented some parts of the goal, for example reimplement `../superdoc-v2-beta/docx-engine` at `./superdoc2/docx-engine/src`, all code/scripts/docs related to superdoc v2 should be put in folder `./superdoc2`. begonia is a experimental editor, please reimplement superdoc v2 code so that we have a concrete implementation details of v2 editor to improve begonia editor in the future. you may reuse the exisiting @superdoc/docx-engine code/types-definitions directly, deep analyze the minified esm js code, then try to reimplement the typescript code of `../superdoc-v2-beta/docx-engine` at `./superdoc2/docx-engine`. mostly you only work at `./superdoc2/docx-engine`, other folders/files should be changed as less as possible, after you finish the work, all tests under `./superdoc2` should pass.
- you should reimplement `@superdoc/docx-engine` typescript code close to the released esm code for compatibility, so that it is easy to swap the package in the future. when you implement `@superdoc/docx-engine`, begonia should not be used as a reference, the released minified v2 beta code like   `../superdoc-v2-beta/docx-engine/dist/docx-engine.es.js` or `../superdoc-v2-beta/docx-engine/dist/assets/` are really good references. 

- you have already reimplemented part of `@superdoc/docx-engine`, but not robust. 
- please recheck migrated `@superdoc/docx-engine` features and improve the implementation at  `./superdoc2/docx-engine`. 
- you might update/improve the testing/scripts/toolchain under `./superdoc2`, but mostly you only work at `../superdoc2/docx-engine`, for other sub packages, most source code should not be changed. source code in other sub packages is already good, you might improve/refactor `./superdoc2/docx-engine` to match the other packages' data-structure/state/types/tests. code at `./superdoc2/docx-engine` should work well with the rest of superdoc v2 code at ``./superdoc2`.
- please compare the implementation logic/code of `./superdoc2/docx-engine` with logic/code of `../superdoc-v2-beta/docx-engine` to recheck and enhance the correctness of architecture and logic in `./superdoc2/docx-engine`, find possible bugs in code and fix them, refactor code if you need, make major features implementations in `./superdoc2/docx-engine` correct, modular, extensible for long-term maintenance. 

- `./superdoc2` is a experimental toy that might be a reference for begonia in the future, just ignore all files at `./superdoc2` for now.

- the latest minified code for `@superdoc/docx-engine` npm package is at `../superdoc-v2-beta/docx-engine`, please analyze the minified code and related superdoc v2 code if you want, then continue to restore and improve superdoc v2 at `./superdoc2/docx-engine`.

- you might refactor/improve the architecture/code/tests at `./ superdoc2/docx-engine` if it helps to make it correct, robust, extensible in the long term. for `./superdoc2/ docx-engine`, all code is beta software, legacy/unused code might be refactored or removed. compatibility layer is not required.
- `../ superdoc-v2-beta/docx-engine`'s overall architecture is good enough to follow, make a plan to restore/reimplement/improve it by the minified code, and make it work well with the other superdoc2 related packages.

- please recheck migrated features and improve the implementation at ./superdoc2. Analyze core data flow and implementation logic details for every major feature like editor-data-model/rich-formatting, selection range/offset/caret, document viewport/layout-engine(supports multi-column), toggling pagination, layout modes support vertical/..., multi-column layout supports unequal column widths, virtualized-rendering should use scroll event listeners + spacer-based approach and have good support for horizontal-layout/external-container, lazy virtualized render, zoom in/out, Canvas-based text measurement, performant line-breaking, track-change/diff, overlap handling in track change, comment, OOXML-support, API, SDK, CLI, Agent, compare the implementation logic/code of `./superdoc2/docx-engine` with logic/code of `../ superdoc-v2-beta/docx-engine` to recheck and enhance the correctness of architecture and logic of `./superdoc2/docx-engine` , find possible bugs in code and fix them, refactor code if you need, make sure major features implementations in ./superdoc2/docx-engine are correct, modular, extensible for long-term maintenance. 

- make `./superdoc2/docx-engine` works well with other packages at `./superdoc2`, api/code/tests at `./ superdoc2/docx-engine` might be refactored/updated to match other superdoc2 packages, legacy/unused code at `./superdoc2/docx-engine` might be refactored or removed.

#### draft-v2

- I have updated some superdoc v2 code at `./superdoc2/shared` and `./superdoc2/packages`, the toolchain/build/tests scripts might be broken now. please analyze all the package.json and scripts, then fix the package versions/tsconfig/toolchain in npm workspaces.
  - generally source code inside src folder for `./superdoc2/shared` and `./superdoc2/packages` should not be changed, but you might change the source code at `./superdoc2/docx-engine`. Mostly you should fix the package config and scripts. 
- package `./superdoc2/docx-engine` is a typescript reimplementation of folder `../superdoc-v2-beta/docx-engine`, you might refer to the minified code at `../superdoc-v2-beta/docx-engine` if you want to change `../superdoc-v2-beta/docx-engine`.
  - after your fix/improvement, then run the full tests, fix/improve the toolchain/build/tests in ./superdoc2. 

- core implementation for major features should be framework-agnostic without react, ui wrappers/bindings should be sub packages, react should be used very sparingly. please improve and enhance the modular, extensible, headless core editor to be framework-agnostic, correct, robust.

- superdoc v1(at folder `../superdoc`) has a lot of common design with superdoc-v2-beta like FlowBlock/layout-engine/DomPainter/..., you may reuse or refer to the code if you want. there is also some historical code from superdoc v1 that may be a good reference, you might reference the v1 code/commits if you want. 
  - some historical git commits from v1:
  - `0f1806248` (2026-03-27): restructures SuperEditor under `editors/v1` to prepare for multiple editor versions.
  - `16f70fb3e` (2026-05-18): adds editor-neutral layout identity and hit mapping.
  - `7e11b28b7` (2026-06-16): public-minimal v2 port, explicitly marked as ported from private `superdoc/orbit`.
  - `388224d45` (2026-06-17): adds the v2 package/runtime shell and v1 wiring; the commit metadata says most source paths were private and omitted.
  - `46e30cc76` and `cd4cea9a0` (2026-06-18): historical v2 host/wiring fixes.
  - `873dd2545` (2026-06-23): reverts the public v2 integration and removes the v2 runtime/integration files from the current line.

- after you finish the superdoc v2 reimplementation, you may add some examples at `./superdoc2/examples` to showcase the core features of superdoc v2 editor.

- please read related code and deep analyze the core architecture of v2 beta and v1, what are the differences between v1 and v2 editor. compare the major architectre/data-flow, editing-related features, agent features, ... Deep analyze the core architecture/features of v1 and v2 beta, explain to me the differences, whether it is easy to upgrade from v1 editor to v2 editor.
  - finally write your findings/results to file v2-editor.md.

### docx-editor

project `superdoc` at folder `../superdoc` is also a paginated editor like `docx-editor` in current folder. analyze related code/docs/architecture/data-flow in superdoc, explain to me how does the core superdoc editor  implement the paginated editor layout engine architecture, whether superdoc editor supports multi-column layout, whether it supports virtualized rendering for huge document. 
then compare the architecture/implementation of superdoc and docx-editor, explain the differences for core features like pagination, virtualized render, multi-column layout, track-change...

## 📌 hardoc(onlyoffice-pdf)

onlyoffice(code is at several git repos in current folder) implements reads, edits, and file conversions for common office files like .docx/.xlsx/.pptx/.pdf.

onlyoffice-pdf-editor(code is at several git repos in current folder) implements renders, edits, annotates `.pdf` files in the browser, but it is AGPL licensed.
- the goal is to implement a new headless, extensible, framework-agnostic pdf view/editing solution named hardoc at folder `./watoffice/hardoc` with in-place text editing features similar to onlyoffice-pdf-editor/adobe-acrobat to avoid the licensing issues.
- hardoc pdf editor should be more of a headless client-server architecture, so that a hardoc pdf web/cli/sdk can be built on the same architecture. the hard web pdf editor ui/ux might be similar to onlyoffice-pdf-editor.
- hardoc should be implemented in a modular and extensible architecture for core pdf features like viewing and editing, with functional programming style.

- goals for pdf editing:
01.  modular and extensible architecture for pdf viewing and editing: you may design sub packages like state/view/command/transform/... when you need. you may design a sdk if you want.
02.  in-place text editing feature like adobe acrobat; undo/redo
03.  pdf highlights, annotations with simple shapes
04.  pdf file open and save
05.  in-place text editing is the most important feature to implement now, the following features can be planned, but unnecessary to implement at this moment: forms, ocr, collaboration, ai-editing, complicated shapes, search. any feature you feel unimportant to in-place text editing can be delayed to implement,  but architecture should be extensible enough to support them later.

- tech stack needs to use open source libs/fwk:
you may reference architecture and implementation details of onlyoffice pdf editor. 
code at `./hardoc` should use npm workspaces, typescript.
AGPL dependencies like MuPDF should be avoided, ask for approve if you must use.

- serveral questions need to be made clear before implementation:
01. should core pdf data model be headless/dom-agnostic, so that it will be usable in nodejs?
02. should wasm like pdfium be used?
03. should canvas framework like fabric/knova be used?

please analyze onlyoffice architecture, and give tips to my question before iplementing new pdf editor hardoc.

- the core pdf editor should be modular and extensible. 

one goal is to support to view both text pdf and scanned image pdf, text pdf should also support in-place text editing like onlyoffice/adobe-acrobat. both text and scanned pdf should support annotations/highlights.

one goal is to enhance hardoc pdf editor with more important features:
01. robust undo/redo that is friendly to collaborative editing
02. ocr, you may reference how onlyoffice implements it, you may integrates Tesseract(whether to use wasm is up to you)
03. pdf search
04. view page thumbnails, pdf bookmarks, search... these ui-related features should be implemented in an extensible way like state/view so that it will be easy to adjust ux later.
05. advanced annotation shapes
07. ready for ai editing, you may reference how onlyoffice, full migration is not required
06. the core pdf editor and app should be modular and extensible. an extensible pdf sdk can be provided.

one goal is to enhance hardoc pdf editor with more features:
- collaborative editing
- ocr with llm

project onlyoffice and project at `~/Documents/repos/office/all-pdf/open-pdf-studio` can be used as implementation reference, you can reference their architecture and code, but you should rewrite code to avoid licensing issue. 
- git repo at `~/Documents/repos/office/all-pdf/open-pdf-studio` is a buggy and not-featureful pdf editor. please read related code and analyze architecture. do you think open-pdf-studio is good start point for implement a custom pdf editor?  compare the architecture of open-pdf-studio and onlyoffice.
  - 采用图片的方案

- the final goal is to implement from scratch a extensible web pdf editor named hardoc with in-place text editing features similar to onlyoffice/adobe-acrobat at folder `./hardoc`  to avoid the licensing issues. 

- 🐛
- forms, complicated shapes should be planned but implementation may be delayed, so that architecture should support these features later.
- please make a plan for the extensible text editing editor first, then implement it at folder `./hardoc`.

- please refactor code structure in hardoc project to use similar architecture and code structure as onlyoffice without licensing issue, to make it easy to migrate more features in the long term. legacy code may be migrated or removed by rewriting.

- please analyze code and docs if you need, then explain to me what major features are in onlyoffice pdf editor but missing in hardoc. 

recheck and migrate full features of True PDF text editing engine with annotation support. 

- you have migrated/reimplemented some features from onlyoffice pdf editor to hardoc.

- please recheck logic parity detail by detail for every major feature, the goal is to achieve major feature parity(ux can differ) like onlyoffice-pdf-editor for major features.

- you have worked on this several times but features are still lacking. They are the most important features at this moment, please migrate and improve it. 

make a plan and implement it to match major features of upstream without licensing issues.

- you can reference code from onlyoffice pdf editor. feature-by-feature file map may have licensing risk. you can do it, but please use similar file/folder names instead of the same file/folder names as the original. you can also use similar implementation logic for features, but MUST not use the same function/variable names as the original. please make sure your feature implementation correct and extensible, without licensing issues.
- in your implementation, you can also improve the code logic for features and make your implementation correct and extensible.  

please make a plan, then improve the core in-place text editing engine to make it correct and extensible without licensing issues.

- the goal now is to achieve full feature parity of native True PDF text editing engine like onlyoffice pdf editor.

- the most important feature in hardoc is a powerful, robust, extensible, native True PDF in-place text editing engine with annotation support like onlyoffice pdf editor.

- you may deep research and reference good deisgn from onlyoffice pdf editor.

- please deep research the onlyoffice pdf editor, then can you design a similar solution to solve it? is onlyoffice's solution good enough? if yes, solve it in a similar way for hardoc.

- you have worked on this several times but still not solve it. 

- you may reference the upstream onlyoffice-pdf-editor code(code is at several git repos in current folder), use similar dependencies, and implement similar logic, but you should rewrite it in functional programming style without licensing issues.
- you may even do a big code refactor for hardoc to match major features of onlyoffice-pdf-editor if it helps to make it easier to maintain and migrate more features in the long term. legacy code may be migrated or removed by rewriting.

- you may design a feature parity doc at `upstream/parity/feature-parity.md`, when you migrate/implment features, you can recheck and update it. all checking/docs/scripts related to upstream onlyoffice-pdf-editor should be put in folder `upstream`. you may even design a script to automate it.
- research and make a plan, then implement hardoc to match major features of onlyoffice-pdf-editor, or even better than onlyoffice-pdf-editor, without licensing issues.

------

- yes, continue to improve.
- you may reference how onlyoffice-pdf-editor implements/solves it, then do a similar or better implementation in hardoc without licensing issue.

- onlyoffice-pdf-editor's overall architecture is good enough to follow. Mostly hardoc should use similar architecture to onlyoffice pdf editor. 

You should implement hardoc pdf editor in a similar architecture of onlyoffice pdf editor. If onlyoffice does not use the rust core architecure, you MUST NOT do it.

DO NOT search the web for onlyoffice pdf api, you should find and read source code of onlyoffice pdf editor directly in current folder.

- hardoc should have full feature parity matching onlyoffice-pdf-editor for important/major features like document rendering/pagination/zoom, in-place text-editing engine, undo/redo for editing, pdf annotations/highlights, plugin architecture and manager, pdf search, pdf page-thumbnails, bookmarks.

- please recheck migrated features and improve the implementation in hardoc. Analyze core data flow and implementation logic details for every major feature like document rendering/layout/pagination/zoom, in-place text-editing engine, undo/redo for editing, pdf annotations/highlights, ..., compare the implementation logic/code of hardoc with logic/code of onlyoffice-pdf-editor to recheck and enhance the correctness of architecture and logic in hardoc, find possible bugs in code and fix them, refactor code if you need, make sure major features implementations in hardoc are correct, modular, extensible for long-term maintenance.

- docs/tests/scripts might be outdated, recheck code and data flow to improve hardoc.

- prioritize and recheck/improve major features like document rendering/layout/pagination/zoom, selection range/offset/caret, in-place text-editing engine， undo/redo for editing, pdf annotations/highlights... in hardoc, make related features/architecture correct and robust without guessing, the fewer bugs, the better.
- prioritize and recheck/improve major features like document rendering/layout/pagination/zoom, selection range/offset/caret, in-place text-editing engine， undo/redo for editing, pdf annotations/highlights, pdf search, pdf page thumbnails and navigation, bookmarks... in hardoc, make related features/architecture correct, modular, extensible for long-term maintenance.

- if major/important features already work without obvious bugs and have good architecture/data-flow, then you may mark current goal as achieved so that further improvements will be designed as separate goal/task.

- core implementation for major features should be framework-agnostic without react, ui wrappers/bindings should be sub packages, react should be used very sparingly. please improve and enhance the modular, extensible, headless core editor to be framework-agnostic, correct, robust.

### draft-hardoc

- ONLYOFFICE’s solution is good enough at the architecture level, not at the implementation level. The strong pattern in the local source is: one document-owned runtime, promotion/recognition when native editing gets unsafe, and native engine primitives for operations like scanPage, RedactPage, merge/split, form extraction, and appearance generation. 
  - For hardoc, it seems the appropriate architecture might be a service-authoritative pdf runtime, rather than trying to force every parity-critical operation through pure TS logic. 
  - hardoc should be more of headless client-server architecture. native/source first, promote only for unsafe contents/objects.

### draft-excel/watarble 📈

- onlyoffice(code is at several git repos in current folder) implements reads, edits, and file conversions for common office files like .docx/.xlsx/.pptx/.pdf. 
- project hardoc(at folder `./watoffice/hardoc`) implements a pdf editor like onlyoffice-pdf-editor/adobe-acrobat. I also wants to implement a headless, extensible spreadsheet editor like onlyoffice-spreadsheet-editor/microsoft-office-excel at folder `./watoffice/watarble`. 
  - onlyoffice spreadsheet related code exists in several repos/folders, please analyze the core architecture for spreadsheet and pdf. 
- the goal is to implement a headless, extensible, framework-agnostic excel/spreadsheet editing solution named watarble at `./watoffice/watarble` to avoid the licensing issues. 
  - watarble should be more of a headless client-server architecture, so that a watarble spreadsheet web/cli/sdk can be built on the same architecture. the watarble web spreadsheet editor ui/ux might be similar to onlyoffice-spreadsheet-editor.
  - onlyoffice spreadsheet has a solid data model for a spreadsheet engine, watarble should implement a similar data model and spreadsheet engine.
  - watarble should be implemented in a modular and extensible architecture with functional programming style.

- you have migrated/reimplemented some features from onlyoffice-spreadsheet-editor to watarble.

- you may reference the upstream onlyoffice-spreadsheet-editor code(code is at several git repos in current folder), use similar dependencies, and implement similar logic, but you should rewrite it in functional programming style without licensing issues.
- you may even do a big code refactor for watarble to match major features of onlyoffice-spreadsheet-editor if it helps to make it easier to maintain and migrate more features in the long term. legacy code may be migrated or removed by rewriting.

- you might refactor/reorganize the architecture/code of watoffice/hardoc/watarble to make major features/architecture correct, modular, extensible for long-term maintenance.

- prioritize and recheck/improve major features like spreadsheet data-model and rich formatting, spreadsheet editing with undo/redo and history, selection range/offset/caret, formula, spreadsheet rendering/zoom, search, pivot table, collaborative-editing... in watarble, make related features/architecture correct, modular, extensible for long-term maintenance. 
- features might be planned but delayed: VBA, shapes, drawings, smartart, image, chart, sparkline, comment, encryption/signature, translation, AI.

- research and make a plan, then implement watarble to match major features of onlyoffice-spreadsheet-editor, or even better than onlyoffice-spreadsheet-editor, without licensing issues.

- please analyze related architecture/code in onlyoffice, then explain to  me the core architecture for onlyoffice-spreadsheet-editor, then help me decide whether to build a standalone spreadsheet editor in a new folder or implement the spreadsheet editor inside `./hardoc` and share/reuse some code with hardoc.
  - then help me decide whether to create two projects as hardoc and sheet-editor or should i implement sheet-editor inside hardoc to share/reuse some code. which architecture is better and easier to migrate features from onlyoffice to hardoc/sheet-editor in the future.

- for excel formula feature, you might use npm package `@formulajs/formulajs`, the source code is at folder `./formulajs` for your reference.

- 
- 
- 
- 
- 

## grist-office

Project `grist` (in current folder) is a modern relational spreadsheet. It combines the flexibility of a spreadsheet with the robustness of a database. 
- The final goal is to implement an alternative modular, extensible react frontend webapp in folder `./app/client-react` at the current git branch `feat/office-react`, with almost the same features as existing backbonejs frontend webapp at `app/client`, using modern tech stacks like npm, reactjs, typescript, tailwindcss, zustand, @tanstack/react-table, @tanstack/react-router without legacy backbonejs/knockoutjs. After you finished the react webapp,  `npm run start:app` should start the new react webapp, the legacy yarn toolchain/code should still be kept for backward compatibility, the legacy backonejs should still works, so you should implement the react webapp in a way to make it easy to merge code changes from `main` branch to `feat/office-react` branch in the future, so please reuse as many code from main branch as possible.
- The core goal is to rewrite most of the existing backbonejs ui/ux with modern react ui/ux.
- react webapp should support all the routing urls of existing backbonejs webapp with @tanstack/react-router, using the same existing backend api.

- you can prioritize the core speadsheet view/create/edit/save data flow, speadsheet-unrelated features may be delayed. 

- please read and analyze git commits/code if you need, then explain to me what major features are in backbonejs webapp but missing in react webapp.

- the following features are not top priority for react webapp, might be planned but delayed if you want:
01. displayed on a static website with grist-static.
02. A self-contained desktop app for viewing and editing locally: grist-desktop.
03. Native forms. Create forms that feed directly into your spreadsheet.
04. Sandboxing options for untrusted documents
05. AI Formula Assistant 
06. integrations to airtable/...

- tech stack for react webapp needs to use open source libs/fwk:
  - use npm workspaces, typescript, reactjs(not vue), tailwindcss, zustand, no jquery/knockoutjs/backbone.
  - you can reuse upstream/existing dependencies for easier feature migration, avoid GPL-like deps.
  - for ui components, you can use base-ui, source clone is at `~/gh-mirror/mui/base-ui` for your reference.
  - use floating-ui instead of @popperjs/core, source code is here for your reference `~/gh-mirror/floating-ui/floating-ui`.
  - for data table, you should use @tanstack/react-table. the source code for @tanstack/react-table and @tanstack/react-router is cloned at folder `~/gh-mirror/tanstack` for your reference.
  - you may use zustand for state management in framework-agnostic core package, the source code is at folder `~/gh-mirror/pmndrs/zustand` for your reference.

- the most important feature in react webapp is a modular, extensible, headless spreadsheet view/editing engine with undo/redo history support like backbonejs webapp. you should implement it in a way to make it easy to merge code changes from `main` branch to `feat/office-react` branch in the future, so please reuse as many code from main branch as possible.

- you have migrated/reimplemented some features from backbonejs webapp to react webapp.

- please recheck logic parity detail by detail for every major feature, the goal is to achieve major feature parity(ux can differ) for major features.

- you have worked on this several times but features are still lacking.

- please deep research the existing backbonejs webapp, then can you design a similar solution in react webapp to achieve full feature parity?

- you may deep research and reference the existing backbonejs webapp code, you may use similar dependencies, and implement similar logic, but you should rewrite it in functional programming style with modern tech stacks like typescript-utils/react. 
- you may even do a big code refactor in react webapp to match major features of backbonejs webapp in a similar architecture if it helps to make it easier to maintain and migrate more features in the long term. legacy code may be migrated or removed by rewriting.

- you may design feature parity docs at `upstream/feature-parity.md`, when you migrate/implment features from backbonejs webapp to react webapp, you can recheck and update it. all checking/docs/scripts related to upstream backbonejs webapp should be put in folder `upstream`. you may even design a script to automate it.
- research and make a plan, then implement the react webapp to match major features of existing backbonejs webapp, or even better than backbonejs webapp.

- `grist-static` is a fully in-browser build of Grist for displaying spreadsheets on a website without back-end support.

-------

- please recheck migrated features and improve the implementation in react webapp. Analyze core data flow and implementation logic details for every major feature like spreadsheet data-model and rich formatting, spreadsheet editing with undo/redo and history, custom-widget, formula, drag-and-drop-dashboard, incremental-imports..., compare the implementation of react webapp with backbonejs webapp to recheck and enhance the correctness of architecture and logic in react webapp, find possible bugs in code and fix them, refactor code if you need, make sure major features implementations in react webapp are correct, modular, extensible for long-term maintenance.

- prioritize and recheck/improve major features like spreadsheet data-model and rich formatting, spreadsheet editing with undo/redo and history, custom-widget, formula, drag-and-drop-dashboard, incremental-imports... in react webapp, make related features/architecture correct and robust without guessing, the fewer bugs, the better.

- if these major/important features already work without obvious bugs and have good architecture/data-flow, then you may mark current goal as achieved so that further improvements will be designed as separate goal/task.

- RBAC or ui/ux is not important at the moment, related feature may be delayed, you can update the parity docs.

-------

- the browser/nbrowser related features/tests like `npm run test:nbrowser:react-smoke` can be very slow.
- please recheck related implementation-logic/tests, improve it by making the downloaded binary/resources cached locally, so that later testing/running can reuse it directly if already existed. improve the cache logic, and update related data-flow/tests, make sure the implementation is correct, robust, extensible without unnecessary redownloading.

- the tests/scripts/commands you just run took huge memory and is very slow. maybe there is some memory leak or lack of logic to stop running some commands/scripts/tests. please recheck related implementation-logic/tests, improve it and make it correct and fast. 

- recheck and improve it, make related features/data-flow/architecture correct and robust without guessing, the fewer bugs, the better.

- every time you update some code, running tests is very slow, can you improve it?

### draft-grist-react

## slaides(PPTist)

project `PPTist` at `../PPTist` is an online presentation webapp that replicates most of the commonly used features of MS PowerPoint, allowing for the editing and presentation of PPT online, also supports AIPPT. But it has AGPL license.
- project `slaides` at current folder is an old version of `PPTist` with apache2 license, but many commits behind PPTist.

- please read and analyze git commits/code if you need, then explain to me what major features are in PPTist but missing in slaides.

- the final goal is to implement a framework-agnostic, modular, extensible, headless ai ppt editing solution named `slaides` with features similar to `PPTist` to avoid the licensing issues. legacy vue code should be kept for reference only.
- goals:
01.  re-architect slaides project to have a framework-agnostic headless core package, with react/vue ui binding package and appropriate utils package.
- migrate PPTist's robust feature-rich ppt view/editing features to slaides, this is the most important feature, the goal is full feature parity for ppt view/editing, for example page zoom, Page Editing, Element/Images/Shapes Editing, Rich text editing, Slide Show...
01.  undo/redo support, friendly to collaboration.
02.  Import/export .pptx files, Export local files (PPTX, JSON, images, PDF).
03.  Mobile friendly: Basic editing, Basic preview, Play preview.
04.  migrate PPTist's ai editing solution to slaides, better to implement as a separate package: ai workflow, outline editing, use template, streaming-generation...
05.  a runnable demo/example should be provided.

- the following features can be planned, but implemention may be delayed if you want:
- the following features should be implemented if the core architecture is stable:
01. table
02. chart
03. Formulas
04. Audio, Video
05. vue ui binding

- tech stack for project slaides needs to use open source libs/fwk:
  - projects/packages at `slaides` should use npm workspaces, typescript, reactjs(not vue), tailwindcss.
  - you can reuse dependencies from PPTist for easier feature migration.
  - for rich text editing in ppt, you should still use prosemirror. the source code for prosemirror is cloned at folder `~/Documents/repos/yaoo/nostalgia-studio/editor-prosemirror/src-pkgs` for your reference.
  - you may use `zustand/vanilla` for state management in framework-agnostic core package, the source code is at folder `~/gh-mirror/pmndrs/zustand` for your reference.
  - for drag-drop, you may use  `~/gh-mirror/atlassian/pragmatic-drag-and-drop` to implement robust dnd.
  - all local packages names should start with `@datalking/`, for example @datalking/slaides-core, @datalking/slaides-react ...

- project PPTist can be used as implementation reference, you can reference its architecture and code.
- you may deep research and reference the upstream code, you may use similar dependencies, and implement similar logic, but you should rewrite it in functional programming style without licensing issue. 
you may use similar file/folder names instead of the same file/folder names as the original. you may also use similar implementation logic for features, but MUST not use the same function/variable names as the original. please make sure your feature implementation correct and extensible, without licensing issues.

- the most important feature in slaides is a framework-agnostic, modular, extensible, headless ai ppt view/editing engine with undo/redo history support like PPTist.

- you have migrated/reimplemented some features from PPTist to slaides.

- please recheck logic parity detail by detail for every major feature, the goal is to achieve major feature parity(ux can differ) for major features.

- you have worked on this several times but features are still lacking.

- please deep research the PPTist, then can you design a similar solution in slaides to achieve full feature parity?

- you can deep research, referencing good deisgn from PPTist editing engine.

- you may reference the upstream code, use similar dependencies, and implement similar logic, but you should rewrite it in functional programming style without licensing issues.

- you may even do a big code refactor to match major feature of PPTist in a similar architecture if it helps to make it easier to maintain and migrate more features in the long term. legacy code may be migrated or removed by rewriting.

- research and make a full plan, then implement slaides to match major features of PPTist, or even better than PPTist, without licensing issues.

## 📌 aichorage(unsloth/janai/tranfromerlab-app)

> Local models with joy: download, discover, import, run, and chat with local llms, or connect to cloud llm providers.

- goals
  - 重后端、弱前端
  - runtime
  - download
  - api

project unsloth-studio/desktop(at folder `../unsloth` , Apache2 or AGPL license) provides cli/webapp/tauri-app that support to run and train text, audio, embedding, vision, image/video models on Windows, Linux and macOS. It supports to run local gguf/mlx models, but it cannot install custom llm backend. It also supports auto detect locally downloaded models from local huggingface-cache/ollama/lm studio.
- project transformerlab-app(at folder `../all-runtime-llamacpp/transformerlab-app-electron`, AGPL license) provides cli/webapp/electron-app that supports to train, fine-tune, chat with your own model locally. it can be used to train/tune local model, but it also supports to import local models, install custom llm backend plugin, run and chat with local models with selected runtime.

- The final goal for project `aichorage` in current folder is to implement a cli/webapp/electron-app/sdk with headless, extensible, client/server architecture with similar features like unsloth-studio/desktop cli/webapp/tauri-app, also like lm studio. It should be built using modern tech stacks like python, uv, electron, npm workspaces, reactjs, @tanstack/react-router, @base-ui/react, zustand, typescript v7, tailwindcss, oxlint, oxfmt. you might resue the Apache2 unsloth utils/packages, but you should reimplement the AGPL unsloth-studio/desktop to avoid licensing issues. you should implement the goal in a way to make it easy to migrate code changes/features from unsloth-studio/desktop to aichorage in the future.
- The core goal is to support most of the existing unsloth-studio/desktop features/ux, like support for various llm runtimes/backends, model hub to browse/search and download models with download manager , run models to expose OpenAI-compatible API, Connect to cloud llm api, chat with local models or cloud llm api. 

- features that may be planned but delayed(not in current goal): full parity of unsloth-style UI/UX, recipe templates, voice models and related features, image/video models, model training/tuning related features, model export.

- you might refer to the architecture and ui/ux of unsloth-studio/desktop, but you should rewrite it with headless client/server architecture to avoid licensing issues. It would be even better if aichorage cli/webapp/electron-app can be built on the same architecture. Some big architecture changes for aichorage are using electron instead of tauri, aichorage should support to install custom llm backend like different versions of llama.cpp/mlx, pluggable llm runtime/backend should be extensible/flexible, every local model can use a default backend like llama.cpp/mlx, but user can configure a custom backend in local model config if he wants, so that if user does not configure the backend explicitly, user can use the downloaded default backend or lazy download the suggested backend to run model. 
- The llm runtime/backend is the most important foundation. llm backend/runtime should be pluggable, extensible, configurable. all llm backend/runtime should be optional and supports to install/uninstall/enable/disable, so that the architecture is extensible and flexible, and user can even just use the airchorage ui with cloud llm api, so local model is not required. but llama.cpp should be installed by default to make it easy to use out of the box. you may design a standalone llm-runtime package to make the architecture modular, resuable, extensible.
- aichorage cli/backend/web should be extensible, configurable, flexible. Apart from good defaults value, a `.env.example` might be provided in related sub packages if you want. you may borrow some good design/config from upstream transformerlab-app/unsloth.

- transformerlab-app-electron provides a good reference for how to support to install multiple backend/runtime plugin like llama.cpp/mlx-vlm/mlx-audio from ui, you may reference useful architecture/features/code from it and migrate this custom llm backend plugin feature to aichorage(llama.cpp installed by default, other backends may be installed by user later), you should ignore llm training/tuning code from it. tranfromerlab-app electron app also supports windows/linux/mac, you may reference the related logic if you want. 
- unsloth-studio/desktop also supports windows/linux/mac, you may reference the related logic if you want. unsloth supports auto detect existing local models from local huggingface-cache/lmstudio, please migrate it to aichorage. unsloth also supports llama-server/mlx-lm/mlx-vlm backend on windows/linux/mac, also a good reference. you should ignore llm training/tuning code from it. Unsloth can provide 2 llm apis that both support streaming, tool calling, and vision inputs: Anthropic-compatible api /v1/messages , OpenAI-compatible api /v1/chat/completions and /v1/responses. unsloth llm api has very very good fixes for tool-calls. It also support web search. 
  - unsloth has very good support for openai-compatible api and anthropic-compatible api and gguf/mlx/vlm, text, vision, TTS audio, embedding models, you may refer to it if you want. it also support auto inference settings, chat templates editing, self-healing tool-calling, advanced web search, code execution, you may refer to the architecture/code and improve it for aichorage.

- project omlx(at folder `../all-runtime-mlx/omlx`, Apache2 license) provides mlx inference server with continuous batching & SSD caching for running mlx model on mac. it does not support gguf models or llama.cpp. it supports text LLMs, vision-language models (VLM), OCR models, embeddings, and rerankers on Apple Silicon. These popular features should also be supported in aichorage, but should be adapted and implemented with aichorage's pluggable-llm-runtime. Multi-Mac Inference from omlx can be ignored. you may analyze related architecture in omlx, then you may get some ideas from their code or reuse their utils/packages/code, then implement/improve omlx runtime with continuous batching and tiered KV caching for aichorage(gguf/llama.cpp not required, the existing mlx runtime should work as default runtime for mlx models, user can download and install omlx later ). 
- lm studio can load multiple models at the same time, and it also supports Parallel Requests, Multiple requests to the same model or different models can be processed simultaneously, this feature is powerful and increases productivity. core engine source code of lm studio is at folder `../all-runtime-mlx/mlx-engine` and `../all-runtime-mlx/lms` for your reference. you may analyze related code in lm studio core engine, unsloth-studio and transformerlab-app , then you may get some ideas from their code and implement/improve something like Parallel Requests in aichorage.
- analyze related code/architecture if you want, then make a correct/robust/extensible design for mlx concurrency/batching/ssd-caching, it should work well with the pluggable-mlx-runtime architecture. 

- lm studio also supports to show model working log that can display the prompt processing or token generation progress(lm studio has this feature in ui as developer logs). if there is something like this in the lmstudio/unsloth/transformerlab-app/omlx, you may get some ideas from their code and implement something like model logs in aichorage. it is better to design a option to configure the log level like off/debug/verbose/user/ai/..., you might design an extensible/robust architecture for the logging.
- for every ai message in chat ui, model metadata like token-generation-speed/token-count/other-metadata... might display at the bottom of the ai message if related metadata can be got or calculated, please implement/improve this feature to aichorage, you might add a toggle in settings.

- some local models if you need: ~/.lmstudio/models/unsloth/LFM2.5-1.2B-Thinking-GGUF/LFM2.5-1.2B-Thinking-UD-Q5_K_XL.gguf, ~/.lmstudio/models/unsloth/gemma-4-E4B-it-UD-MLX-4bit, ~/.lmstudio/models.

- you have migrated/reimplemented some features from upstream transformerlab-app/omlx/unsloth-studio/desktop to aichorage.

- you may deep research and reference the code of upstream projects(unsloth-studio/desktop, transformerlab-app, omlx), you may use similar dependencies, and implement similar logic, but you should rewrite it without licensing issues.
- you may even do a big code refactor for airchorage to match major feature of unsloth in a extensible architecture if it helps to make it easier to maintain and migrate more features in the long term. legacy code may be migrated or removed by rewriting.

- you may design a feature parity doc at `upstream/feature-parity.md`, when you migrate/implment features, you can recheck and update it. all checking/docs/scripts related to upstream jan/transformerlab-app/unsloth-studio should be put in folder `upstream`. you may even design a script to automate it.

- research and make a good design, then implement/improve aichorage to match major features of unsloth, or even better than unsloth, without licensing issues.

- tech stack for project aichorage needs to use open source libs/fwk:
  - you can use similar dependencies from transoformerlab-app/unsloth-studio for easier feature migration. AGPL deps should be avoided.
  - Apart from reusing existing jan ui/ux, you may use `@base-ui/react` for new ui/ux, the source code is at folder `~/gh-mirror/mui/base-ui` for your reference.
  - for python backend/cli, unsloth-studio/transformerlab-app has good codebase and architecture, you may reference them.

- please recheck logic parity detail by detail for every major feature, the goal is to achieve major feature parity(ux can differ) like jan for major features.

- you have worked on this several times but features are still lacking.

- aichorage should have full feature parity matching jan for important/major features like llm search/download, running local gguf/mlx models, chat with local models or cloud llm api.

- these are the most important features now, the goal is to achieve major feature pairity or even better.
- make a plan, then migrate and improve major feature pairity, without licensing issues

- please deep research unsloth(at folder `../unsloth` ), then can you design a similar solution in aichorage to improve it? is unsloth's solution good enough? if yes, solve it in a similar way for aichorage.

- research and make a good design, then implement/improve aichorage to match major features of unsloth, or even better than unsloth, without licensing issues.

- aichorage is still beta software, you might merge/squash the db schema migrations, only use the latest schema is ok, db related compatibility is not required for now. 
- legacy/unused code might be refactored or removed. compatibility layer is not required.

- you might refactor/reorganize/improve the architecture/logic if it helps to make it correct, robust, extensible in the long term. only if there are obvious bugs or design defects, then you might propose big refactor or huge change. if there is only subtle bugs, just propose to improve the existing architecture.

### draft-aichorage

- yes, continue to improve.
- you may refer to how unsloth implements/solves it, then do a similar or better implementation in aichorage without licensing issue.

- you may borrow good deisgn from to upstream transformerlab-app/unsloth-studio/desktop and rewrite it to avoid licensing issues.

- unsloth's overall architecture is good enough to follow. Mostly aichorage should use similar architecture to unsloth.

- please recheck migrated features and improve the implementation in aichorage. Analyze core data flow and implementation logic details for every major feature like pluggable-llm-runtime(llama.cpp, mlx-lm, mlx-vlm, omlx), model-search/download/auto-discovery/caching, openai-compatible api, chat with local-model/cloud-llm-api-provider..., compare the implementation logic/code of aichorage with related transformerlab-app/unsloth-studio/desktop logic/code to recheck and enhance the correctness of architecture and logic in aichorage, find possible bugs in code and fix them, refactor code if you need, make sure major features implementations in aichorage are correct, modular, extensible for long-term maintenance. 

- prioritize and recheck/improve major features like pluggable-llm-runtime(llama.cpp, mlx-lm, mlx-vlm, omlx), model-search/download/auto-discovery/caching, openai-compatible-api, chat with local-model/cloud-llm-api-provider... in aichorage, make related features/architecture correct, modular, extensible for long-term maintenance. 

- if these major/important features already work without obvious bugs and have good architecture/data-flow, then you may mark current goal as achieved so that further improvements will be designed as separate goal/task.

- recheck and improve it, make related features/data-flow/architecture correct and robust without guessing, the fewer bugs, the better.

- docs/tests/scripts might be outdated, recheck code and data flow to improve aichorage.

- 
- 
- 
- 

-------

- local model testing/running can be very slow and take huge disk space.
local model testing/running can be very slow.
- please recheck implementation logic related to model/llm-runtime-backend downloading and related tests, improve it by making the downloaded models/binary/resources cached locally, so that later testing/running can reuse it directly if already existed. improve the cache logic, and update related data-flow/tests, make sure the implementation is correct, robust, extensible without unnecessary redownloading. 

- try to improve/refactor the full tests to make it faster so that full tests running within 3 minutes.
- improve the slow/complicated/heavy parts of tests, 
you might refactor/reorganize the tests architecture/logic to make it correct, fast, robust, maintainable in the long term.

- in jan app, there is a download manager that supports to show download progress and provides downloading related features. please refer to the code of jan(at folder `../jan` ) and migrate this feature to aichorage. you might reuse ui of jan, but the downloading related backend like pause/resume/cancel/... should be rewritten in python, you might improve this feature in aichorage.

- 
- 
- 
- 
- 
- 
- 
- 
- 
- 

### later-aichorage

- cloud-only version: mineru-api, openai-like api

- 
- 
- 
- 
- 
- 

- 优化数据库的结构

- 对并行执行的支持度如何? 同时运行多个backend/runtime? 同一个runtime运行多个模型? 多个请求的queue?

- runtime是否是都采用binary的方案? 同时运行多个版本的backend/runtime时，是否存在端口冲突?

- tasks that are out of scope for near-term parity and may be delayed:
  - team/workspace/rbac: basic owner/member safeguards are sufficient for now; broader workspace ACL parity may be delayed.
  - running embedding models: embedding-model import and runtime execution may be delayed.
  - full parity for Jan-style UI/UX is unnecessary; aichorage UI/UX may differ.

- 🤔 是否要实现管理本地已有的ollama/lmstudio, 如start/stop
  - pros: 对使用本地已有工具的场景更友好
  - cons: 内置runtime需要支持多种格式如 /v1/chat/completions, /v1/responses， 还要考虑本地ollama的版本、模型版本， 带来的问题比收益多
  - 参考很多主流开放性ai的产品如cursor/cherry-studio, 都支持用户配置api，所以通过平台/系统来管理本地的工具是非必要的

### aichor(paseo) harness

- features
  - remote-control
  - existing coding agents
  - automation: cli, mcp, worktree
  - plugins

> aichor is a self-hostable agent built with pi and extensible architecture, also supports to manage existing agent harness like claude code, codex...

project paseo(at folder `../all-agi-harness/paseo` , AGPL License) provides a interface to orchestrate multiple coding agents. It runs a local server called the daemon that manages your coding agents. Clients like the desktop app, mobile app, webapp, and CLI connect to it. 
- project pi(at folder `../all-agi-harness/pi`, MIT License ) is a minimal agent toolkit: unified LLM API, agent loop, TUI, coding agent CLI.

- The final goal for this project `aichor` is to implement a paseo-like agent framework/sdk/cli/server/webapp/electron-app with headless, extensible, flexible architecture in current folder with similar features like paseo's core features, but built using client/server architecture, modern tech stacks like npm workspaces, reactjs, @tanstack/react-router, @base-ui/react, zustand, typescript v7, tailwindcss, oxlint, oxfmt. you should implement the goal in a way to make it easy to migrate code changes/features from paseo to aichor in the future.
- you might refer to the architecture and ui/ux of paseo, but you should rewrite it with headless client/server architecture with functional-programming style to avoid licensing issues. It would be even better if aichor cli/web-app/electron-app can be built on the same architecture. A big architecture change for aichor is that, aichor should support external cli agents claude-code/codex/pi like paseo, but it also ships a built-in agents named `pichor` that is built with `../all-agi-harness/pi/packages/coding-agent`, so that user can use aichor app with pichor even if user does not have any existing cli agent on his machine. It would be even better if built-in pichor and external cli agents use the same architecture. you might refer to related code if you want, then design a correct and extensible architecture for aichor.
- The core goal for aichor is to reimplment most of the existing paseo features, self-hosted daemon, server/desktop/web/CLI/sdk, CLI that is able to script agent work and drive remote daemons, remote control over a direct connection or a custom relay, supporting multi-providers like Claude-Code/Codex/OpenCode/Pi through the same interface, optional worktrees/branches for diff/review/preview, integrations like Paseo Hub for github, use a api/protocol/contract that is mostly compatible with paseo to make it easy for user to switch, Schedules for task with cadence, Diagnostics with connection/daemon/provider/log, agent config with tools/browser-tool/system-prompt, in-app browser and tools .
- features that may be planed but delayed: terminal ui(aichor focuses on ui, not terminal), paseo-vscode, voice control, integrations like copilot/slack/discord, full parity of paseo-style UI/UX. fully compatible with paseo api is not required, supporting most common use cases is enough.

- for SQLite db operation, you should use npm package `kysely` with better-sqlite3 , the source-code/api/docs is at `../../libfwk/endback/kysely` for your reference. 
- opencode v2 provides a good db design for agent harness, you might refer to it at `../all-agi-harness/opencode` . but you might not refer to the effect.ts related implementation, use functional typescript for implementation in aichor.
- for every ai message in chat ui, model metadata like token-generation-speed/token-count/other-metadata might be shown at the bottom of the ai message if related metadata can be got or calculated, please implement/improve this feature to aichor, you might add a toggle in settings.

- you have migrated/reimplemented some features from upstream paseo to aichor.

- paseo's overall architecture is good enough to follow.
- you may deep research and refer to the architecture/data-flow/code of upstream paseo and pi, you may use similar dependencies, and implement similar logic, but you should rewrite it in functional-programming style for aichor without licensing issues.
- you may even do a big code refactor for aichor to match major feature of paseo in a extensible architecture if it helps to make it easier to maintain and migrate more features in the long term. legacy code may be migrated or removed by rewriting.

- research and make a good design, then implement/improve aichor to match major features of paseo, or even better than paseo, without licensing issues.

- please deep research paseo(at folder `../paseo` ), then can you design a similar solution in aichor to improve it? is paseo's solution good enough? if yes, solve it in a similar way for aichor.

- aichor is still beta software, you might merge/squash the db schema migrations, only use the latest schema is ok, db related compatibility is not required for now. 
- legacy/unused code might be refactored or removed. compatibility layer is not required.

- 
- 
- 
- 
- 

#### draft-aichor

- you might refer to how paseo(source code at folder `../all-agi-harness/paseo`) implements/solves it, then do a similar or better implementation in aichor without licensing issue.

- paseo's overall architecture is good enough to follow. Mostly aichor should use similar architecture like paseo.
- you may analyze related architecture/code and borrow good deisgn from upstream paseo(source code at folder `../all-agi-harness/paseo`) and rewrite it in functional-programming style for aichor to avoid licensing issues.
- it is unnecessary to search the web for paseo details, just analyze the source code at folder `../all-agi-harness/paseo`.

- prioritize the major features: improve the server/desktop/web/CLI/sdk architecture, enhance the built-in pichor agent and improve the external agent like claude-code/codex/pi, make the llm provider config extensible/flexible, remote control.

- please recheck migrated features and improve the implementation in aichor. Analyze core data flow and implementation logic details for every major feature like self-hosted daemon, server/desktop/web/CLI/sdk, CLI that is able to script agent work and drive remote daemons, remote control over a direct connection or a custom relay, supporting multi-providers like Claude-Code/Codex/OpenCode/Pi through the same interface, optional worktrees/branches for diff/review/preview, integrations like Paseo Hub for github, use a api/protocol/contract that is mostly compatible with paseo to make it easy for user to switch, Schedules for task with cadence, Diagnostics with connection/daemon/provider/log, agent config with tools/browser-tool/system-prompt, in-app browser and tools..., compare the implementation logic/code of aichor with related logic/code of paseo to recheck and enhance the correctness of architecture/data-flow/logic in aichor, find possible bugs in code and fix them, refactor code if you need, make sure major features implementations in aichor are correct, robust, extensible for long-term maintenance. 

- prioritize and recheck/improve major features like    ... in aichor, make related features/architecture correct, modular, extensible, robust for long-term maintenance.

- if major/important features already work without obvious bugs and have good architecture/data-flow, then you may mark current goal as achieved so that further improvements will be designed as separate goal/task.

- recheck and improve major features, make related features/data-flow/architecture correct and robust without guessing, the fewer bugs, the better.

- docs/tests/scripts might be outdated, recheck code and data flow to improve aichor.

- please continue to improve aichor with a comprehensive settings page like paeso.
  - the bottom-left menu item of sidebar should be settings, the current "Connections" should be a menu item in settings page. 
  - reimplement the "Appearance" settings features of paseo in aichor, settings of theme/details-level/fonts should also be supported in aichore, just like paseo. (code highlight setting might be ignored.)
  - In aichor Appearance settings, use System theme by default, allow to switching light/dark/system theme, other themes are not required.
  - implement "Shortcuts" settings like paseo for supported features only.
  - Rename "Host" settings to "Devices" in aichor. it is unnecessary to migrate all settings, just migrate common settings, currently it should show Overview/Providers/Metadata/Connections/Pair Devices/Projects/Workspaces. other settings might be supported if you want.

- 
- 
- 
- 
- 

### aichorite-legacy-jan

project jan(at folder `../jan` ) is a apache2-licensed, local, powerful chatgpt-like tauri app that supports to download and run LLMs, Connect to cloud llm api, install custom llm backend like custom llama.cpp.

- you may reuse most webapp code from jan, ux may differ. Since you can reuse many frontend code, the python backend should be the hard work. Strictly following jan-rust-backend architecture/logic/code is unnecessary. 

- most features/ux from jan should be migrated/reimplemented in aichorage. rag should be planned, but rag implementation may be delayed.

- multi-user/team/workspace concepts in tranfromerlab-app should be implemented in aichorage, you may borrow the good design/architecture of transformerlab-app, but strictly following is unnecessary. all custom backend plugins may be installed in global scope, but each team can only use plugin enabled in their team. a default workspace and username/password should be created so that user can use it easily by just click login.

## 📌 dreamansion(directus)

- tips
  - 可用域名 dreamansions

- goals
  - ~~replace monaco with codemirror6~~ , 可替换的文本编辑器似乎价值不大
  - 📈 obsidian bases: with agentfs
  - pdf editing
  - pdf backlink/citation/preview
  - obsidian rich-editor and plugin: 内置了很多核心插件(实现方式不一定是插件，只提供了开关)如filetree/search/backlinks/bases, canvas, slides, graph-view
    - 如何兼容obsidian的plugin: 下载后 批量替换api? 自动转换?
    - 第三方插件: obsidian-homepage, obsidian-outliner, obsidian-iconize, obsidian-admonition
  - knowledge-base

project `directus` (at folder `../directus` ) is a source-available licensed, powerful, flexible, headless backend platform that helps users to build projects better/faster. It provides rest api, working with new or existing databases, content versioning, draft/publish content, support to change data model without restarting server, optional Realtime Data, file management, modules/hooks, extensions and marketplace, user account/auth, Policy-based Access Control, admin management studio webapp, horizontal scaling, workflow automations, SDK, AI Assistant.

- The final goal for this project `dreamansion` is to implement an directus-like backend platform with headless, extensible, flexible architecture in current folder with similar features like directus core features, but built using modern tech stacks like npm workspaces, expressjs, knex(for db crud), reactjs, @tanstack/react-router, @base-ui/react, typescript, tailwindcss, oxlint, oxfmt. you should implement the goal in a way to make it easy to migrate code changes/features from directus to dreamansion in the future.
- The core goal is to reimplment most of the existing directus features, like rest api, working with new or existing databases, content versioning, draft/publish content, i18n, data model relationships like one2many/many2one/many2many/many2any/translations/..., support to change data model without restarting server, optional Realtime Data, file management, modules/hooks, extensions, sdk, simple user account/auth, Policy-based Access Control, admin studio ui, horizontal scaling. since directus is source-available, you might refer to its architecture/data-flow/logic/code, but you should rewrite it in dreamansion to avoid license issue. backend architecture of directus is really extensible, you may borrow the good design and data flow, admin frontend of directus should be rewritten in react, @tanstack/react-router, @base-ui/react. 

- project directus-schema-sync(at folder `../directus-schema-sync`, apache 2 license) implements a solution to sync Directus schema, configuration and selected data between environments. similar feature should be implemented as a sub package in dreamansion. you may reuse the apache code if you want.
- project directus-extension-safe-rename(at folder `../directus-extension-safe-rename`, MIT license) implements a solution to rename collections/fields — updating all metadata, relations, permissions, presets, flows, and more in a single atomic transaction. similar features should be implemented as a sub package in dreamansion. you may reuse the MIT code if you want. In admin studio, please design a rename menu or button for editing the collection/field/item names.   please design a extensible architecture so that your implementation should also work with existing related features like rest-api/relations/versioning/translation/... in dreamansion. make sure this feature work correctly, with extensible architecture. 
- you have partly implemented the schema-sync/schema-rename feature, but not robust, please enhance it, make it correct, extensible, robust for the long term.

- project directus-rstore(at folder `../directus-rstore`, MIT license) implements a local-first data store for Vue and Nuxt applications. It makes it easy to build reactive Vue and Nuxt applications, and connect to your backend with hooks or plugins. A TASK is to build similar utils as sub packages in dreamansion to make it easy to build reactive applications for rstore, react and dreamansion. The core packages in directus-rstore like @rstore/core, @rstore/directus, @rstore/vite-directus ... are all framework agnostic. you might use similar architecture to build similar packages like @datalking/rstore-react, @datalking/rstore-dreamansion, @datalking/rstore-vite-dreamansion, playground-react-dreamansion .... you might reuse some code or just import the rstore related packages (from npm) for implementation in dreamansion since it is MIT license. you might use similar dependencies like the packages used in rstore and implement similar logic for dreamansion utils packages. @rstore/directus package is built with @directus/sdk, similarly, @datalking/rstore-dreamansion should be built with @datalking/dreamansion-sdk. for the example playground-react-dreamansion app, you might refer to the doc `../directus-rstore/docs/plugins/vite-directus.md`, then build similar app to showcase the integration of rstore, react and dreamansion, you might build examples to showcase how to use @datalking/rstore-vite-dreamansion to generate rstore collections and a dreamansion plugin in react app, how to use @datalking/rstore-react for a react app where you create the store yourself. for complicated state management in react examples, you might use zustand if necessary. you might add more examples to showcase the core features of rstore and dreamansion like Data Query/Mutation, Cache, Batching, reusable modules, Offline, Devtools.

- features that may be planned but delayed(not in current goal): full parity of directus-style admin UI/UX, complicated multi-user/team/workspace/access-control, sso auth, workflow automations, extension marketplace, AI Assistant, MCP server, GraphQL API.

- you have migrated/reimplemented some features from upstream directus to dreamansion.

- you may deep research and refer to the architecture/data-flow/code of upstream directus, you may use similar dependencies, and implement similar logic, but you should rewrite it in functional-programming style for dreamansion without licensing issues.
- you may even do a big code refactor for dreamansion to match major feature of directus in a extensible architecture if it helps to make it easier to maintain and migrate more features in the long term. legacy code may be migrated or removed by rewriting.

- you may design a feature parity doc at `upstream/feature-parity.md`, when you migrate/implment features, you can recheck and update it. all checking/docs/scripts related to upstream directus should be put in folder `upstream`. you may even design a script to automate it.

- these are the most important features now, the goal is to achieve major feature pairity or even better.
- research and make a plan, then migrate and improve major feature pairity, without licensing issues

- please deep research directus(at folder `../directus` ), then can you design a similar solution in dreamansion to improve it? is directus's solution good enough? if yes, solve it in a similar way for dreamansion.

- research and make a good design, then implement dreamansion to match major features of directus, or even better than directus, without licensing issues.

------

- you may refer to how directus(source code at folder `../directus`) implements/solves it, then do a similar or better implementation in dreamansion without licensing issue.

- directus's overall architecture is good enough to follow. Mostly dreamansion should use similar architecture like directus.
- you may analyze related architecture/code and borrow good deisgn from upstream directus(source code at folder `../directus`) and rewrite it in functional-programming style for dreamansion to avoid licensing issues.
- it is unnecessary to search the web for directus details, just analyze the source code at folder `../directus`.

- please recheck migrated features and improve the implementation in dreamansion. Analyze core data flow and implementation logic details for every major feature like rest api, working with new or existing databases, content versioning, draft/publish content, i18n/translation, data model relationships like one2many/many2one/many2many/many2any/translation/..., support to change data model without restarting server, schema-sync, schema-rename, optional Realtime Data, file management, modules/hooks, extensions, sdk, ..., compare the implementation logic/code of dreamansion with related logic/code of directus to recheck and enhance the correctness of architecture/data-flow and logic in dreamansion, find possible bugs in code and fix them, refactor code if you need, make sure major features implementations in dreamansion are correct, modular, extensible for long-term maintenance. 

- prioritize and recheck/improve major features like rest api, working with new or existing databases, content versioning, draft/publish content, i18n/translation, data model relationships like one2many/many2one/many2many/many2any/translation/..., support to change data model without restarting server, schema-sync, schema-rename, optional Realtime Data, file management, modules/hooks, extensions, sdk, ... in dreamansion, make related features/architecture correct, modular, extensible, robust for long-term maintenance.

admin management studio webapp
please refer to the upstream `../directus` , improve the admin management studio for major features like db model crud for collections/fields, data model relationships, draft/publish, Content Versioning, schema-rename, file management, extension management, Import/Export, user management, rest api...  Focus on the ui/ux of major features first, full parity of directus-studio-style UI/UX is not required. when you improve the admin studio, you should also make the dreamansion headless backend/server/api more correct/robust.

- if major/important features already work without obvious bugs and have good architecture/data-flow, then you may mark current goal as achieved so that further improvements will be designed as separate goal/task.

- recheck and improve major features, make related features/data-flow/architecture correct and robust without guessing, the fewer bugs, the better.

- docs/tests/scripts might be outdated, recheck code and data flow to improve dreamansion.

------

- the tests/scripts/commands you just run took huge memory and is very slow. maybe there is some memory leak or lack of logic to stop running some commands/scripts/tests. 
- please recheck related implementation-logic/tests, improve it and make it correct and fast. 

- try to improve/refactor the full tests to make it faster so that full tests running within 2.5 minutes.
- improve the slow/complicated/heavy parts of tests, 
you might refactor/reorganize the tests architecture/logic to make it correct, fast, robust, maintainable in the long term.

### directus(client偏弱)

### draft-vscode(server偏弱)

- 对vscode-editor的修改是否会导致不兼容 coder-server

- for the core editor, is it possible to use codemirror v6 to replace monaco editor by rewriting related logic with codemirror v6 state/view/plugin? 
- https://code.visualstudio.com/api/extension-guides/custom-editors this doc shows vscode support custom editor, it seems a promising idea.

- the final goal is to keep all exisitng vscode features working, just add a new `./scripts/dreamansion.sh` like existing `./scripts/code.sh` to start the app with codemirror v6 editor.
  - also add new `./scripts/dreamansion-web.sh`
- you should implement it in a way to make it easy to merge code changes from `main` branch to new `feat/codemirror` branch in the future, so please keep as many code from main branch unchanged as possible, most of codemirror related code/scripts should be designed as separate package or file without touching exising files.

- analyze vscode source code and architecture/data-flow, deep-research the monaco-editor related features, then explain to me whether it is possible to replace/rewrite monaco editor with codemirror v6(replace the core editing feature first, other features can be planned but delayed.)

- 
- 
- 
- 
- 
- 

### vscode-research

- goals
  - ~~replace monaco with codemirror6~~ , 可替换的文本编辑器似乎价值不大
  - 📈 obsidian bases: with agentfs
  - obsidian rich-editor and plugin: 内置了很多核心插件(实现方式不一定是插件，只提供了开关)如filetree/search/backlinks/bases, canvas, slides, graph-view
    - 如何兼容obsidian的plugin: 下载后 批量替换api? 自动转换?
    - 第三方插件: obsidian-homepage, obsidian-outliner, obsidian-iconize, obsidian-admonition
  - knowledge-base
  - Replace Monaco's core editing feature (text buffer, cursor, selection, basic operations) with CodeMirror v6, while keeping most existing VS Code code unchanged for easier future merges from main branch to feat/codemirror branch.

project `vscode` in current folder is a popular, open-source, powerful coding ide that provides editor, workbench, fileTree, global/in-file search, extension, cmd-palette, copilot-agent. 

- codemirror v6 source code is at folder `~/gh-mirror/codemirror` for your reference.
- text editor can be implemented with codemirrror v6, diff editor can be implemented with `@codemirror/merge` package at `~/gh-mirror/codemirror/merge`.

- The custom editor API path is NOT viable. Custom editors use webviews (iframe isolation) which prevents synchronous model updates, direct access to decorations/diagnostics, native find/replace, undo/redo integration, and language service features. The only viable path is to replace the internal editor widget implementation.
  - The custom-editor is an alternative editor association built on webviews and separate resolver inputs, not a drop-in replacement layer for the built-in text editor stack.

- Can Stay Unchanged (Strong Abstractions)
  - ITextModel (src/vs/editor/common/model.ts)
  - Editor Input Layer (src/vs/workbench/common/editor/)
  - Editor Groups (src/vs/workbench/services/editor/)
  - Model Service (src/vs/editor/common/services/model.ts)
  - BaseTextEditorModel (src/vs/workbench/common/editor/textEditorModel.ts)
- Tight Coupling Points (Monaco Leaks Into Workbench)
  - ICodeEditor / IDiffEditor interfaces (src/vs/editor/browser/editorBrowser.ts:606)
  - CodeEditorWidget instantiation (src/vs/workbench/browser/parts/editor/textCodeEditor.ts:41)
  - ICodeEditorService workbench wrapper (src/vs/workbench/services/editor/browser/codeEditorService.ts)
  - Editor Options (src/vs/editor/common/config/editorOptions.ts)
  - Type guards scattered throughout
- Would Need Rewrite (Monaco-Specific Features, live in src/vs/editor/contrib/ and are Monaco-specific "contributions")
  - bracketMatching, clipboard, codeAction, codeLens, colorPicker
  - contextmenu, cursorUndo, dnd, find, folding, format
  - gotoLine, hover, inPlaceReplace, indentLines, inlineHint
  - inspectTokens, linesOperations, linkedEditing, message
  - multicursor, parameterHints, placeholder, quickCommand
  - quickOutline, referencesSearch, rename, selectionHighlight
  - snippet, suggest, wordHighlighter, wordOperations, etc.
- Strategy for Phase 1: Implement core editing only. Defer these features. They map to CodeMirror extensions, but reimplementing them all is Phase 2+ work.

- Implementation Strategy: Minimal Existing-File Changes
  - Create a parallel implementation alongside Monaco, then add minimal abstraction points in existing files to wire in CodeMirror
  - Approach: Implement ICodeEditor Interface with CodeMirror Backend

- Verification: Phase 1 Success Criteria
  01.  Open text file — File loads, text displays correctly in CodeMirror widget
  02.  Edit text — Typing, insertion, deletion work, content syncs to ITextModel
  03.  Undo/redo — CodeMirror's history extension integrated with VS Code's undo stack
  04.  Save file — ITextModel content saves correctly (model independent of editor)
  05.  Cursor/selection — Cursor moves, selections work, events emit correctly
  06.  View state — Close and reopen file restores cursor position, scroll position
  07.  Split editor — Multiple views of same model work (ITextModel shared)
  08.  Editor options — Font size, line numbers, readOnly config apply to CodeMirror
  09.  Editor groups — Tabs, layout, groups work unchanged (Monaco-free layer)
  10. Search in file — Basic find works (find contrib feature deferred to Phase 2)

- Phase 2+: Monaco Contribution Features (Deferred)
  - Each Monaco contribution in src/vs/editor/contrib/ maps to a CodeMirror extension

## 📌 redmansion(colanode/vscode-obsidian/zotero)

- features
  - sync targets: local folder, cloud/self-hosted server
  - pause/resume syncing
  - lazy attachments/binary 
  - local folder renaming

- goals
  - text for workspace
  - sqlite的概念和使用对user无感
  - 简化了同步处理逻辑，先sync remote 到 local-db, 再让用户从local-db和file内容中选择

- non-goals
  - viewer for large binary files like docx/pdf, just ocred/converted text

This project `redmansion` (also named colanode) is a local-first Slack and Notion alternative that supports writing, pages/subpage, databases and file management. web, desktop, react-native apps are available.
- project joplin(at folder `../joplin`, AGPL license) is a offline-first note taking app that supports markdown, attachments, ocr, and powerful Synchronization. Windows, Linux, macOS, Android and iOS apps are available, NO web app.
- The goal is to enhance redmansion with offline and syncing related features, making redmansion more powerful and easier to use. You can refer to the architecture/data-flow/code/ideas of joplin, but copying AGPL code should be avoided, you might rewrite it in functional style for redmansion.
- The goal is to enhance offline-first features for redmansion desktop app: User should be able to open the desktop app and use it directly without configuring a server url, Joplin has very good support for offline usage like that, but for webapp, the existing server-backed workflow is ok. The first time to open the redmansion desktop app, please auto create a default local user account and a default local workspace, a default welcome getting started page should open in editor to make it easy to get user onboard, so that it is easy to use out of the box. If user want to sync to server, configuring a cloud/self-hosted server sync target should be supported in settings page. 
- You might refer to the joplin syncing architecture for syncing targets like local-folder/local-server/cloud-server/onedrive, then design a robust/extensible syncing architecture for redmansion. But unlike joplin, 
multiple sync targets should be supported in redmansion desktop app, for example, docs in redmansion can be synced to local folder and server at the same time. for example, if user edits a doc in redmansion desktop app, the local folder sync target should be updated automatically, when user edits the file in local folder of sync target using external editor like vscode, changes should also be synced to redmansion. multiple cloud servers as sync targets are not required now, you should support to sync from desktop app to 1 local folder and 1 cloud server at this moment.
- for syncing, rules in .gitginore file should be supported.

- These features are very challenging, the current architecture in redmansion might be refactored to make it easy to implement more features in the future.
- analyze related architecture/data-flow/code in redmansion and joplin, then implement a extensible offline and syncing architecture for redmansion.

- 
- 
- 
- 
- 

- you have implemented part of the goals and features, please analyze related data-flow/code, improve the implementation for the offline and syncing related features, you might refactor/reorganize the architecture/logic to make it correct, robust, extensible in the long term. 
- review the implementation of the offline and syncing related features, then make a plan to improve it

- docs/tests/scripts might be outdated, recheck code and data flow to improve redmansion.

- please try to analyze and fully understand related data-flow/architecture/code before editing/updating code to make redmansion correct, robust without hallucination. 

- docs/tests/scripts might be outdated, please analyze and recheck related data-flow/code to improve redmansion for every feature above and major offline and syncing related features.  you might refactor/reorganize the architecture/logic if it helps to make it correct, robust, extensible in the long term.
- analyze all the architecture/data-flow/code related to offline and syncing features, if there are obvious bugs, then make a comprehensive plan to fix all the bugs or improve the architecture if you want.

- no parallel subagents, just explore the code directly.

- if major/important features already work without obvious bugs and have good architecture/data-flow, then please propose the top 2 features related to offline and syncing that is worth it to improve.

- redmansion is still beta software, you might merge/squash the db schema migrations, only use the latest schema is ok, db related compatibility is not required for now. 
- update you plan, make sure your plan is correct and robust.

- recheck the architecture/data-flow/code of features related to offline and syncing, desktop-app/webapp should have similar consistent experience, and recheck offline and syncing related features, make it correct, robust in the long term. 

- you might refactor/reorganize/improve the architecture/logic if it helps to make it correct, robust, extensible in the long term. only if there are obvious bugs or design defects, then you might propose big refactor or huge change. if there is only subtle bugs, just propose to improve the existing architecture.

- How do you like my idea? if it is ok, make a plan to improve it, desktop-app/webapp should have similar consistent experience, and make it work well with the existing offline and syncing related features.
- How do you like my idea? if it is ok, make a plan to improve it, and make it work well with the existing offline and syncing related features.

- 
- 
- 
- 

### draft-redmansion

- draft
  - add server target is disabled
  - login user can open cloud workspace
  - improve web/mobile
  - sync status/tips
  - avoid sync loop
  - file name starts with dot, like .gitignore
  - ~~improve sync cloud first then reconcile local files, what if local file needs dynamic computing~~ 

- roadmap
  - image
  - attachment
  - ocr
  - ~~sqlite on server~~ 

- for a existing local folder that has synced to cloud server previously, how to open the local folder in redmansion desktop app again and sync to the cloud server correctly.

- some ideas for the redmansion desktop app to enhance the offline and syncing related features(webapp workflow might stay unchanged or updated to be consistent with the desktop workflow): 
  - 1 workspace is designed to have 1 local folder target, 1 cloud/self-hosted server.
  - when opening redmansion desktop app for the first time, a default user and default workspace is created automatically, and a default folder is also auto created at path `~/Documents/redmansionYYYYMMdd`(use the latest date), so a local folder sync target is added automatically, user may add other sync targets like cloud-server/local-server later. Opening redmansion desktop app later will auto open the last workspace.
  - when redmansion desktop app has a local folder as a sync target, it should auto export the redmansion contents to local folder and markdown files that mirrors file tree structure in redmansion file tree ui and write metadata at `.redmansion/manifest.json` if you want, every note should be exported as a markdown file, for example, a note like `work/meetings` has subpages, then the note should be exported as a nested folder like `work/meetings/` and the note itself should be exported as `work/meetings/_index.md` (or work/meetings/meetings.md or work/meetings/meetings_readme.md to avoid name conflict), notes without subpages should be exported as markdown file directly. you might store redmansion id/hash/file-path relations or other metadata at `.redmansion/manifest.json` if you want.
  - when user uses redmansion desktop app, local sqlite is source of truth, data exported to local folder automatically. when user uses external editor like vscode to edit the local folder, then user opens the same folder with the same .redmansion/manifest.json or redmansion local folder watcher detects the file changes, redmansion desktop should parse all the local markdown files or changed file, then try to update the local sqlite. Before updating local sqlite, if a cloud server sync target is set, check the last sync status and changed files, if no conclict, merge cloud changes to local sqlite first, then update local sqlite with reparsed local markdown files, if conflicts exist, show a conflicts file list and ask the user to select cloud content or local file content to save. I think this workflow in my idea makes it easy to implement and works good enough for one-person workflow. 
  - when user use redmansion desktop app to open local folder, if the folder does not contain .redmansion/manifest.json, a workspace with the same name of the folder should be created automatically, the local folder should be set as sync target automatically, other sync targets like cloud/local-server may be added later. if the folder contains .redmansion/manifest.json, just pull the latest cloud content to local sqlite first, then try to update the local sqlite with reparsed content of local folder as the similar workflow previously mentioned, the local folder should be set as sync target automatically. 
  - when both app.sqlite and workspace.sqlite are missing: if using redmansion to open a folder that does not contain .redmansion/manifest.json, auto create a new user and a new workspace with the same name of the folder, the local folder should be set as sync target automatically. if using redmansion to open a folder that contains .redmansion/manifest.json, ask the user to login and sync, or just use it locally with syncing to local folder enabled and syncing to server disabled .
  - when app.sqlite exists but workspace.sqlite is missing: if using redmansion to open a folder that does not contain .redmansion/manifest.json, use the user info from app.sqlite, a new workspace with the same name of the folder is created automatically, the local folder should be set as sync target automatically. if using redmansion to open a folder that contains .redmansion/manifest.json, use the user info from app.sqlite, ask the user to sync, or just use it locally with syncing to local folder enabled and syncing to server disabled .
  - generally, local sqlite is the source of truth, before updating local sqlite with reparsed local files' contents, sync the cloud data to local sqlite first, then provide the user with conflicts list if any conflict exists.
- redmansion is designed to be offline first, user mostly manage files at local folder or cloud/self-hosted server, local sqlite should be invisible to user: in most cases, before updating local sqlite, fetch cloud content first, then update local sqlite by cloud changes(always succeed), then try to update local sqlite by changes from local files as mentioned above, if conflicts exist, provide the conflicts list.
- redmansion desktop app is offline-first, if a workspace has a cloud/self-hosted server as a sync target, user can pause/resume syncing manually. if user clicks the pause syncing button, user can still edits the content from desktop ui or external editor like vscode, then when user click the resume syncing button, changes should be handled correctly. the offline editing and syncing implementation has a lot in common with the use case of opening a local folder with valid manifest config. the architecture has been optimized to share some common logic and make the data flow correct, extensible and consistent. manual pause and sync should work for desktop app first, web/mobile is not required now. 
- downloading files/attachments/binary to local folder sync target should be lazy and follow the file structure in the workspace, for example, a `pets/cat.png` should be exported to local folder sync target at `pets/cat.png` only when it is clicked/opened. to simplify the implementation, generally the attachment/file download result should be success or failure, all or nothing, no crash/intermediate state, interrupted downloads or incompleted downloads like *.part should be auto deleted. no global cache or private .staging design for this feature.

- improve the offline and syncing related features for the use cases of renaming local folder sync target. 
  - support to rename the sync target of local folder in desktop app ui only, web/mobile is not required. in settings page, when user clicks the rename button and input new name, just rename the local folder to the new name, related config/logic/watcher should update automatically, and all desktop app features should work after renaming.
  - when desktop app is open and the local folder is renamed(not from ui, but renamed from filesystem), local folder sync target should be disabled automatically, show a warning at user avatar or notification if you want, most desktop app features should still work with local sqlite. user can add a new local folder sync target later. 
  - when desktop app is closed/not-open and the local folder is renamed, then user opens desktop app and tries to open/restore the last workspace, local folder sync target should be disabled automatically, show a warning at user avatar or notification if you want, most desktop app features should still work with local sqlite. user can add a new local folder sync target later.
  - when both app.sqlite and workspace.sqlite exists, and user open a local folder contains valid manifest config, just pull the latest cloud content to local sqlite first, then try to update the local sqlite with reparsed content of local folder as the similar workflow previously mentioned, the local folder should be set as sync target automatically. 
  - for the renaming in desktop app feature, add some reminder text or ux feedback for user, like renaming is a heavy and risky action, it may take some time, when renaming is in progress, show the in-progress status and guide user to wait some time, when renaming finishes, the in-progress status disappears.

- please analyze offline and syncing related data-flow/code, then make a plan to improve it. 

- for offline use of desktop app, logout does not remove data, logout just show the onboarding page with user avatar that enable login again quickly, if user clicks the avatar to login again, most data/ui before logout just restores. when logout, most data stays unchanged, but cloud-server/local-folder syncing stops if it exists; when login again, most data/ui before logout shows again, cloud-server/local-folder syncing auto resumes.

- for offline use of desktop app, when desktop app is open and local folder is edited by external editor like vscode, update only changed files to local sqlite, but if desktop app is not open and a file is edited by external editor, then when desktop is open, how to update only changed files? update your plan to improve it.

- if my idea works well for one-person workflow, how does it work for a multi-user team? please make a extensible design for team collab but implementation may be delayed for team.
  - does it work well for webapp?

- The current server target creates a dedicated remote workspace behind the scenes and mirrors the local workspace into it; it does not let the user choose an existing remote workspace. That avoids accidental merges but is a product choice, not an architectural necessity.
- redmansion restores its working SQLite/Yjs workspace from canonical data under .redmansion. The visible Markdown files are editable projections; they are not the only recovery source.

- in joplin app, when sync target is set to a local folder, image are not exported as .jpg/.png but random name like `.resource/11ebaf4a20084f99879f4af3b763d363`, which is inconvenient. in redmansion, please just export the image in a readable format like `attachments`

- redmansion desktop remains single-instance; simultaneously sharing one folder target between independent redmansion processes is outside this phase.

- ✅ when user delete .gitignore, related files that are ignored previously should be synced to local sqlite then to cloud server. 
  - ❌ when user add .gitignore, related files that are synced previously should be deleted from local sqlite and cloud server, but still exists in local folder. 
  - is this design good ?

- 
- 
- 
- 

### draft-cloud

- redmansion is offline-first, but it should also work well with client/server architecture.
- help me design a extensible cloud workflow that also works well with local desktop app.
- if user does not login, user can still click "create workspace" menu item from top left workspace icon, then the workspace is created locally.
- if user has login, clicking "create workspace" menu item from top left workspace icon will also auto create a workspace in server, it should work well with local desktop app.
- generally, if user has login, everything user has done locally should be synced to server automactically.

- when user login, what happens to the local workspace and local user? 

- 
- 
- 
- 

### draft-editor

- 编辑器中的 subpage 无法删除

- please analyze code related to the existing rich text editor, then design a extensible architecture to make it easy to implement a new editor called VibeEditor that just shows the plain text, both the existing editor and the new VibeEditor should be usable and switchable from the a new icon next to the top-right settings icon of editor. 
  - both editors should work well on desktop-app and webapp.

- 
- 
- 
- 
- 
- 

### improvements

- page-preview, pdf-preview, file-preview

- subpage在editor中无法通过 DEL键 删除

- 外部修改导致的格式丢失问题，如何处理

- guards
  - 打开超大文件夹

### settings

- file suffix
- breadcrumb

### draft-web

- when you update/refactor/unify the db schema for desktop/web/mobile, you should update related data-flow as well, the latest desktop app is the latest data flow, you might update related web/mobile data flow, but it is unnecessary for web/mobile to follow desktop strictly.

- 
- 
- 

### draft-later

- default local username: local@redmansion.invalid

## later

## ilove-image(stirling-image)

- codebase
  - a client/server app
  - the backend handles uploads, auth, SQLite, pipelines, tool execution, AI bridge calls, and serves the built SPA

git repo `./ilove-image` is several commits behind `./ilove-stirling-image` . ilove-image has MIT license, while ilove-stirling-image has GPL license. 
the goal is to migrate major features from ilove-stirling-image to ilove-image. 

please analyze git commits and code if you need, then explain to me what major features are in stirling-image but missing in ilove-image.

- please make migrations to ilove-image. 
- the following 2 features can be ignored:
01. HEIC/HEIF input and output
02. CUDA Docker variant can be ignored. Lite Docker variant should be migrated.
03. any features you feel unimportant or redundant can be ignored too
- feature-by-feature file map may have licensing risk. you can do it, but please use similar file/folder names instead of the same file/folder names as the original. you can also use similar implementation logic for features, but MUST not use the same function/variable names as the original. please make sure your feature implementation work, but without licensing issues.
- in your implementation, you can also improve the code logic for features and make your implementation clean and extensible. tests are not necessary for your implementation, but you can write some important tests if you want. do not write too many tests, if logic is simple/clear, skipping tests is ok. 

- please rename all local packages whose names start with "@stirling-image/" to "@datalking/", for example "@stirling-image/image-engine" should be renamed to "@datalking/image-engine". then update related code/tests/scripts. make sure project and tests still runs with no error using npm, without docker.

- you have migrated/reimplemented some features from ilove-stirling-image to ilove-image. 

- for important features, the goal is to achieve major feature pairity or even better.

- please refactor code structure in ilove-image project to use similar architecture and code structure as ilove-stirling-image without licensing issue, to make it easy to migrate more features in the future. 

please recheck migrated features and improve the implementation in ilove-image, make it runnable locally with npm. make sure implementation is correct and extensible.

- research and make a full plan, then implement ilove-image to match major features of ilove-stirling-image, or even better than ilove-stirling-image, without licensing issues.

## ilove-pdf(bentopdf)

- codebase
  - a client-side-only PDF app, not a client/server architecture
  - Core PDF work is done with browser libraries and browser runtimes like pdf-lib, pdfjs-dist, tesseract.js, and qpdf.wasm

git repo `./ilove-pdf` is several commits behind `../ilove-bentopdf` . ilove-pdf has MIT license, while ilove-bentopdf has GPL license. 
the goal is to migrate major features from ilove-bentopdf to ilove-pdf. 

please analyze git commits and code if you need, then explain to me what major features are in ilove-bentopdf but missing in ilove-pdf.

- please make migrations to ilove-pdf. 
- the following 8 features should be migrated:
01. dynamic WASM loading
02. bookmarks / TOC / page labels / Bates
03. attachment extract/edit
04. overlay/underlay
05. better Compare PDFs
06. better OCR
07. better Image/PDF UX
08. features: divide pages, extract images, prepare PDF for AI, PDF layers
- other features can be ignored: 
01. Forms and signing, digital signature / validation / timestamp
02. Big conversion expansion, many Office, email converters, but you can migrate some if you want 
03. Workflow/automation
04. repair PDF
05. Encryption
06. PDF to PDF/A, PDF booklet,ebook, deskew, font-to-outline, rasterize PDF, ...
07. any features you feel unimportant or redundant can be ignored
- feature-by-feature file map may have licensing risk. you can do it, but please use similar file/folder names instead of the same file/folder names as the original. you can also use similar implementation logic for features, but MUST not use the same function/variable names as the original. please make sure your feature implementation work, but without licensing issues.
- in your implementation, you can also improve the code logic for features and make your implementation clean and extensible. tests are not necessary for your implementation, but you can write some important tests if you want. do not write too many tests, if logic is simple/clear, skipping tests is ok. 

- please recheck the migrations and improve implementation for the the following features:
01. dynamic WASM loading
02. PDF layers, overlay/underlay
03. better OCR, make ocr robust
04. better extract
- these are the most important features now, the goal is to achieve major feature pairity or even better.
- feature-by-feature file map may have licensing risk. you can do it, but please use similar file/folder names instead of the same file/folder names as the original. you can also use similar implementation logic for features, but MUST not use the same function/variable names as the original. please make sure your feature implementation correct and extensible, without licensing issues.
- in your implementation, you can also improve the code logic for features and make your implementation correct and extensible. tests are not necessary for your implementation.

ocr is the most important feature in ilove-pdf project. 

please recheck your migrated ocr features and implementation logic, make sure the logic is correct without licensing issues. improve the ocr logic to make it robust and extensible.

- you have migrated/reimplemented some features from ilove-bentopdf to ilove-pdf. 

please refactor code structure in ilove-pdf project to use similar architecture and code structure as ilove-bentopdf without licensing issue, to make it easy to migrate more features in the future. 

you may deep research and reference the upstream code, you may use similar dependencies, and implement similar logic, but you should rewrite it in functional programming style without licensing issue. 
you may use similar file/folder names instead of the same file/folder names as the original. you may also use similar implementation logic for features, but MUST not use the same function/variable names as the original. please make sure your feature implementation correct and extensible, without licensing issues.

if migration/refactoring of similar code architecture as ilove-bentopdf is complicated, you can make a plan first, then migrate by the plan.

now recheck migrated features and improve your implementation in ilove-pdf, make it runnable locally with npm. make sure implementation is correct and extensible.

for the most important features like pdf compare and PDF layer, why are you always migrating and improving without full features matching the upstream? 
you have improved several times, why is it always lacking features behind the upstream? what is the reason? 
what should be done to macth the upstream? explain to me. if it it complicated, you can make a plan and discuss with me.

- please deep research related code of ilove-bentopdf, then can you design a similar solution in ilove-pdf to achieve full feature parity?

- research and make a full plan, then implement ilove-pdf to match major features of ilove-bentopdf, or even better than ilove-bentopdf, without licensing issues.
# code-review 👀
- review your implementation, analyze related code/config/deployoments, do some testings to recheck , continue to improve, make it correct, robust

- review git changes, make fixes/improvements where needed, then make it ready to push to github.

for project hardoc, 
please recheck migrated features and improve the implementation, make it runnable locally using npm without docker. Analyze core data flow and implementation logic details for major features, find possible bugs in code and fix them, refactor code if you need, make sure major features implementations are correct, modular, extensible for long-term maintenance.

- docs/tests/scripts might be outdated, recheck code and data flow to improve begonia.

please recheck migrated features and implementations for possible licensing issues. if the code is too similar to upstream, you can adjust the risking code to avoid licensing issues. if features are already migrated under different names, it is unnecessary to design it as a standalone/separate tool as the upstream did, this also helps to avoid licensing issues.

document what you have migrated from which commit id for future migration reference at file `doc/devlog-migrations.md` . you can also add some concise(less than 120 lines) migration guide/steps/tips in it to make it easy to do migrations later.

- review core implementation/config/deployment, run some tests for core features, continue to improve
# tests 🧪
- run the full tests and fix the bugs

- run the full tests to find possible problems, then fix the problems or improve the testing architecture/performance.

- the tests/scripts/commands you just run took up all my cpu up to 97% and make other tasks stopped unexpectedly. Analyze related tests/scripts/commands, refactor/improve it to take up less os cpu/memory, a balance of speed and parallelism would be even better.

- the tests/scripts/commands you just run took huge memory and is very slow. maybe there is some memory leak or lack of logic to stop running some commands/scripts/tests. 
- please recheck related implementation-logic/tests, improve it and make it correct and fast. 

- try to improve/refactor the full tests to make it faster so that full tests running within 150s.
- improve the slow/complicated/heavy parts of tests, 
you might refactor/reorganize the tests architecture/logic to if it helps to make it correct, fast, robust, maintainable in the long term.

- the tests and related docs are a little messy, simplify it and remove duplicated/repeated/unnecessasy tests/logic.

- most sequential tests should be avoided , you might deisgn better tests if you want.

- you should rerun the full tests again after you finish your fix, repeat until full tests pass.

- if my macos system is overloaded, you can run the tests at higher time budget. 

- please refactor/improve the testing architecture.
- testing files in each package should exist in a sibling folder of `src`. for example, all tests for `packages/core/src` should be put at `packages/core/test`, testing files like `*.test.ts` should not be put inside `src` folder in any package. And the file/folder structure in `packages/engine/test` should mirror `packages/engine/src` .
- after you finish the refactor, all features should still work, all tests should still pass.

- you have migrated/implemented major features in project react web, but when you migrated/implemented features, tests are not taken good care of. please fix and update existing tests. 
when you improve the tests, you can also improve the source code logic by fixing or refactoring code. DO NOT get locked to the risk code that has weak or wrong logic, you should fix them.
finally make sure all tests run and pass locally with npm. you can update/fix tests file by file progressively. outdated or over-complicated or hard-to-maintain tests can be removed or rewritten. 

- you have improved the codebase several times, but running the tests/parity/scripts took a lot of time for code changes/improvement.  please refactor and improve the tests/scripts/devops/ci to make it faster and more maintainable.  you may combine/deduplicate/reduce/clean/redesign some tests/scripts/devops/ci/outdated/legacy if you need. update the readme/docs after your cleanup.

- tests should run fast on local mac and github ci linux.

- tests is a little messy in this monorepo project. in all subpackages, move tests inside src folder to sibling test folders of src like apps/desktop/test, apps/server/test, packages/client/test...

## testing-mac/linux

- running tests is slow on my mac, please refactor/improve to make it fast, also make it correct and fast in ci .github/workflows/validate.yml .
# warning ⚠️
- the command/scripts/tests you just run might have memory leaks, it is eating up ram and disk space on my mac. 
fix it, then continue your task

# rafactor
- all code is beta software, legacy/unused code might be refactored or removed. compatibility layer is not required.

- analyze related code, then make a plan to improve it, you might refactor exisiting code to reuse/share some common logic.

- analyze the core data-flow/code-logic of major features, find possible bugs and memory leak, improve it for the long term maintenance.

- please try to analyze and fully understand related data-flow/architecture/code before editing/updating code to make the data-flow/logic/code correct and robust without hallucination. 

- why do you want to make a big change/refactor? is current architecture not correct or extensible? why is your proposal better?

- i think the design for journal related feature is heavy and bug-prone. please analyze related data-flow/code, make it correct and robust, no stale logs/items, make it correct, clean, consistent. you might do a big refactor or change to the existing journal design. 

- you might refactor/reorganize/improve the architecture/logic if it helps to make it correct, robust, extensible in the long term. only if there are obvious bugs or design defects, then you might propose big refactor or huge change. if there is only subtle bugs, just propose to improve the existing architecture.

- The goal is to refactor existing code and architecture to be more clear, extensible, functional-programming style, while improving logic correctness at the same time.
One task is to remove `class extends` inheritance and js prototype. `class extends` inheritance and prototype MUST be avoided by refactoring and rewriting.
es6 class may be used very very sparingly. No confusing `this` , no prototype. 
Prefer to avoid relying on dynamic binding, `.bind()` , `.call()` , `.apply()` , or method context unless truly necessary. 

Prefer composition over Inheritance: Replace class hierarchies with small, composable functions.
Prefer pure functions, immutable data, explicit inputs/outputs, and small composable functions.
Extract repeated logic into small, composable, named functions. The core logic becomes a pure function that can be unit tested.
Use function composition instead of nested calls.
If a function is too large, decompose it into smaller pure functions composed together.

Prefer explicit parameters, local variables, closures, or plain objects.
Prefer to reduce hidden state, side effects, mutation, and tightly coupled modules.
Prefer to avoid mutating inputs. prefer immutable-style functions: `(state, action) => newState` .
Prefer to replace mutation with immutable transformations.
Prefer to replace nested imperative logic with composition, mapping, filtering, or small helpers.
Prefer `map/filter` if it is better than LOOP. `reduce` should be avoid, you may use LOOP to replace `reduce` .

No Side Effects in Core Logic: Separate core business logic from I/O (database calls, network requests, DOM access, console.log). Core business functions must be pure; side effects should be pushed to the edges of the application.
Prefer to extract all side effects (logging, API calls, DOM updates) to the function's edges.

Identify shared mutable state across modules (globals, singletons, module-level variables), and improve the architecture to make it resuable and clear.

you may do some big code refactor to improve the architecture and data flow logic if it helps to make it easier to maintain in the long term.

make a plan, refactor and improve the codebase progressively.

Keep the existing code/architecture working. Do not rewrite the whole codebase at once. you may refactor and improve code progressively.

yes, continue to refactor and improve towards more functional-programming style

for project begonia, 
please refactor code structure if you need, to make sure all source code and tests files should have less than **600** lines of code(other code-unrelated or unimportant files are not required). because if too many code exists in a single file, it will be hard to maintain. small files and modular architecture are always preferred. after your code refactor, all features should still work, all tests should still pass.

please refactor code to migrate from pnpm to npm.
please keep as many code as possible unchanged, so most bun scripts and code should be kept for backward compatibility, but bun wont be used any more. bun code should not be removed. you should create new script for nodejs or add new entrypoint for nodejs. now update your plan.

Make minimal, mechanical changes first, then deeper improvements only when safe.

you may reference the upstream code, use similar dependencies, and implement similar logic, but you should rewrite it in functional programming style without licensing issue. 

there are many onlyoffice-pdf-editor audit/report code/scripts in this project, please reduce them and make them tidy. you can reorganize related code/scripts and track feature parity under a specific folder at `./upstream` to make it easy to maintain and migrate more features in the long term.
it would be better if you could make a scripts like `npm run check:upstream-parity` to check feature parity with upstream superdoc. and you may update related markdown/json/reports by running the scripts.

in project hardoc, 
current code is under active development. please review and refactor code if you need to make code more clean, correct, and extensible. please refactor outdated/legacy code that contains something like `superdoc/v0/v1/v2/v3/Compat/legacy...` by keeping only the right architecture or good implementation in the long term and removing legacy/deprecated code, so that the latest code does not contain legacy code and the logic is more clean and easier to maintain in the long term.

- try to avoid circular dependencies

- try to avoid hard-coded config/option

- this is beta software, database migrations may be merged or squashed, no compatibility layer, just use the latest schema. 
- legacy or unused code might be refactored or removed.

- the goal for now is to rename this project from `redmansion` to `redmansion`.
  - packages names and import names should update, like from `@redmansion/server` to `@datalking/redmansion-server`, from `@redmansion/client` to `@datalking/redmansion-client`.
  - for database table name or column name or other name in code, the abbreviation `RDMN` or `RDMN_ ` should be updated to `DRMN` or `DRMN_`.
  - code/db/docs/tests should be updated accordingly.
  - after you finish the rename work, major features should still work, all tests should still pass.
# toolchain
- make a plan to improve the toolchain architecture/performance.
  - update typescript to latest v7 and update related toolchain/scripts.
# devops-workflow
- at the end of the plan, you should push to github, then inspect ci status by woodpecker-cli, fix issue if it exists.

## cloudflare

- you might use `cf` cli to query cloudflare info if you want.
# backups
- services-to-backup
  - newapi
# libs
- you should use npm package @embedpdf/viewer-react@3.0.0-next.1 to implement the pdf viewer, source code is at git repo `../embed-pdf-viewer` , you might refer to the api/docs/examples at the git repo.
# harness
- if you have almost the core info and enough understanding, please create the plan for implementation.

- DO NOT use codex browser-use or computer-use skills, just focus on tests.

- DO NOT use parallel subagents, just explore code directly.

```prompt
i start this llm api gateway by `dist/one-api --config config.yaml`. when i use codex-cli with it, codex always shows "exceeded retry limit, last status: 429 Too Many Requests". please analyze logs and related code , and explain to me which channels/providers is the cause of the rate limit ?
```

## claude-code

- analyze all the architecture/data-flow/code related to offline and syncing features, if there are obvious bugs, then make a comprehensive plan to fix all the bugs or improve the architecture if you want, 
DO NOT edit code in plan mode, you should only edit code after showing me the plan.

- no parallel subagents, just explore the code directly

## codex

## eval/testing

- Without using web search or any external sources, what’s  the latest prime minister in japan from your internal knowledge?

- Without using web search or any external sources, what is your latest knowledge cutoff date?
# llm-hub-lite/vps 🚧
- leader: foundational services like git/auth/woodpecker/beszel/openobserve
- worker_1: ai like new-api/cpapi/librechat, auther
- worker_2: large traffic/disk - gitea, minio, searx, drive/filebrowser/opencloud, paperless
- worker_3: activepieces/flowy, mail
- worker_4: grist/wabase, outline
- worker_5: la suite - docs, drive, people
- worker_more: solleader, terraleader, lunaleader
  - shop: dujiao-next, 
  - email: server-25, clients/providers-aggregator
  - im/forum: zulip
  - 图床/image/media
  - office: onlyoffice, Collabora Online
  - devops: gitea(可放敏感信息)
  - cms: odoo, directus
  - media: immich
  - db: pg, pgvector, mongo, redis, search, minio/rustfs
  - ocr, parsing, embedding

- ram intensive
  - nodejs, python, java
  - caching
  - search
  - analytics: logging
- cpu intensive
  - concurrency: proxies, gateway
  - db, serch
  - analytics: logging
  - parsing, ocr
  - media transcoding: video, audio, image
  - auth: hashing
  - ci/cd, git ops
  - gaming

- i have deployed this repo to my 6 vps, leader node deploys beszel-controller/beszel-worker/woodpecker-controller/observer, worker_1 node deploys auther/club/librechat/aichorouter/cpapi/cpamp/cursorapi/aichor1/relaichor1/onoffice, worker_2 node deploys filer/openclouds/paperlex/librechat/wapdf/searx/aichor/relaichor/verge2, worker_3 deploys flowy/verge3, worker_4 deploys wabase/outline/verge4, worker_5 deploys ladocs/verge5.
  - Most requests should go to leader node first, then proxying to follower/worker nodes.
  - all services are running well as a cluster.
  - current vps cluster is mostly used by only one user, me.
  - the current architecture of Foundation apps/services and Consumer apps/services is good.

- analyze related architecture/scripts/code, then 

- analyze the core architecture/docs/scripts/code, then explain to me step by step how to deploy this repo from scratch to my vps 

- I just get a new vps(with ip 137.175.xx.xx) as worker_5 node, the current goal is to deploy a ladocs service to worker_5 node.

- this repo should be a reproducible apps/services stack using docker. 

- ssh should only be used for the first deployment, later devops should not use ssh, daily devops should work with workflow like `github push > woodpecker update` .

- please review existing apps/services architecture/implementation, analyze all the services/docs/code if you want, then make a comprehensive plan to improve the docker architecture/servces in a single vps, making all the services correct, robust, extensible in the long term. 

- code/docs for beszel has been cloned at `../all-vps-monitor` for reference if you want.
- code/docs for woodpecker has been cloned at `../all-cicd/woodpecker` for reference if you want.
- code/docs for aichorouter(new-api) has been cloned at `~/Documents/repos/ai-ml-llm/all-router-token/new-api` for reference if you want.
- code/docs for cpapi(CLIProxyAPI) has been cloned at `~/Documents/repos/ai-ml-llm/all-router-token/CLIProxyAPI` and `~/Documents/repos/ai-ml-llm/all-router-token/Cli-Proxy-API-Management-Center` for reference if you want.
  - source code for cpamp(CPA-Manager-Plus) is cloned at `~/Documents/repos/ai-ml-llm/all-router-token/CPA-Manager-Plus` for reference if you want.
  - but the default Cli-Proxy-API-Management-Center is not good enough.
  - the current goal is to keep the existing Cli-Proxy-API-Management-Center still work and deploy a new management panel CPA-Manager-Plus in Full Mode to worker_1 node at https://cpamp.aichorage.de/management.html . in cloudflare, i have already configured cpamp.aichorage.de to leader node.
  - since cpamp is an alternative to cpapi, you might use similar config/patterns.
- code/docs for observer(openobserve) has been cloned at `../all-logging/openobserve` for reference if you want.
- code/docs for librechat has been cloned at `~/Documents/repos/ai-ml-llm/LibreChat` for reference if you want.

- caddy/beszel/woodpecker are the foundation of the whole docker stack, they should be correct and robust for bootstrapping and restarting. other apps/services should be extensible to add/disable/enable, for example, new-api and cliproxyapi should be enabled by default, but they should support to be disabled by environment variables like `APP_NEWAPI_DISABLE=true` or `APP_CLIPROXYAPI_DISABLE=true`. 
- please design a extensible architecture to support to add/disable/enable new apps/services in the future. docker/config for foundational caddy/beszel/woodpecker should not be coupled to other apps/services.

- please improve the bootstrap/restart related scripts for the use case of restarting vps so that when vps is restarted, all the services including baszel can restore correctly and quickly, without data loss. 

- 👀
- please delete all the repo/config/data/backup about this repo on vps root@166.88.
- I will deploy this repo to a new vps from scractch. 

- you might refactor/reorganize/improve the architecture/logic if it helps to make it correct, robust, extensible in the long term.

- this repo is still beta software, you might merge/squash the db schema migrations, only use the latest schema is ok, db related compatibility is not required for now. 
- legacy/unused code might be refactored or removed. compatibility layer is not required. using only the latest code is ok.

- you might refactor/reorganize/improve the architecture/logic if it helps to make it correct, robust, extensible in the long term. only if there are obvious bugs or design defects, then you might propose big refactor or huge change. if there is only subtle bugs, just propose to improve the existing architecture.

- analyze related code/config, find the reason, then fix the issue, 

- you might do multi-stage implementation to deploy the code if it helps, 
- you might run `ssh root@107.150.7.138` as leader node and do whatever you want.
- you might run `ssh root@107.175.66.2` as worker_1 node and do whatever you want.
- you might run `ssh root@166.88.160.139` as worker_2 node and do whatever you want.
- you might run `ssh root@192.3.91.103` as worker_3 node and do whatever you want.
- you might run `ssh root@137.175.100.182` as worker_5 node and do whatever you want.

- at the end of the plan, 
- after you finish the improvements/fixes, please push to github to trigger auto deployment with woodpecker ci, then inspect ci status by `woodpecker-cli`, fix issue if it exists.
  - after the success of re-deployment, you might do some tests to recheck 
  - you might run `ssh root@107.175.66.2` as worker_1 node(or `ssh root@ip` for other vps node) and do whatever you want. 

- you might use `cf` cli to query cloudflare info if you want. there are several security rules in cloudflare.

## bootstrap

- the current git changes contain huge breaking changes, I will commit and push to github right now. 
- analyze the latest foundation/consumer architecture, then explain to me step by step how to deploy/redeploy this repo to 4 vps by scripts like ops/bootstrap-vps.sh : leader node(23.254.182.254) first, then worker_1 node(166.88.160.139), then worker_2 node(166.88.160.139), then worker_3 node(198.46.xx.xx), including dns configuration in cloudflare like *.aichorage.de. 
- the existing deployment might be cleaned and redeployed if latest architecture is not compatible, data loss is allowed. 

## updates/maintenance

- ### aichor/paseo

- please update aichor/aichor3 by upgrading paseo to the latest docker image that is offcially published, you might do some database migration if necessary. then you should publish the aichor image (at file `images/aichor/Dockerfile`) first, because deployment will use it.
  - keep the currently pinned Codex/ Claude/OpenCode/Pi versions and update only paseo.
  - i want to play with the latest plugin feature in paseo.
  - source code for aichor/aichor3(paseo) has been cloned at folder `~/Documents/repos/ai-ml-llm/all-agi-harness/paseo` for reference if you want.
- after your update, you should push to github to trigger auto deployment with woodpecker, then inspect ci status by `woodpecker-cli`, fix issue if it exists.
  - when you finish the update, all services should still running well, and features in aichor and aichor3 should still work well without data/config loss. aichor and aichor3 are 2 separate services(not high availability).

- ### aichorouter/new-api/cpa

- please update aichorouter and cpapi by upgrading new-api and cli-proxy-api to the latest docker image that is offcially published, you might do some database migration if necessary. legacy `./apps/newapi` service should stay unchanged because it's unrelated to this upgrade.
- after your update, you should push to github to trigger auto deployment with woodpecker, then inspect ci status by `woodpecker-cli`, fix issue if it exists.
  - when you finish the update, all services should still running well, and features in aichorouter/cpapi/cpamp should still work well without data/config loss.

- ### ip-sentinel
- this repo IP-Sentinel is deployed on my 2 vps, Master node is deployed on 166.88.160.139, agent node is deployed on 137.175.xx.xx. Integrated telegram bot token is `8960900708:AAFXB_xxxx`, user id is 501659xxxx .
  - master node is installed by `bash -c "$(curl -fsSL https://raw.githubusercontent.com/hotyue/IP-Sentinel/main/master/install_master.sh)"` .
  - agent node is installed by`bash -c "$(curl -fsSL https://raw.githubusercontent.com/hotyue/IP-Sentinel/main/install.sh)"` .
  - it was running well yesterday, i could get the overall report of agent node in telegram bot. but now i cannot get the report of agent node, no valid response in telegram bot, it just responded "司令部指令下达：正在召唤所有哨兵回传简报...", but no valid data.
  - please analyze related code/config, find the reason, then fix it, making telegram bot working well.
  - you might run `ssh root@166.88.160.139`  or  `ssh root@137.175.xx.xx` and do whatever you want.

- 
- 
- 
- 
- 
- 

## devops/fixes

- all services from this repo are running well on my 5 vps. but disk usage in worker_3 node takes up to 91%.
  - please ssh into worker_3 node(ubuntu os) , analyze disk usage, then make a comprehensive plan to clean up unused/legacy files or docker related files to make worker_3 node healthy.
  - legacy or old or unused files might be removed from worker_3 node.
  - after your cleanup/improvements, all services on worker_3 node should still work well.
  - you might run `ssh root@192.3.91.103` as worker_3 node and do whatever you want.

- idle cpu usage on all worker nodes mostly take up less than 8%, but worker_3 node and worker_5 node often take up more than 18%, sometimes even more than 30%. 

- recheck healthcheck related code/scripts/cpu-usage, recheck ram swap 

- 
- 
- 
- 

- ❓
- when only updating app service, how to make foundational caddy/beszel stable without restarting/offline?
  - Normal app pushes validate foundation files but do not pull/recreate Woodpecker or Beszel; a manual/approved foundation workflow upgrades them safely.

- Image upgrades are explicit operations; ordinary pushes do not silently change production images.

- 在upstash的redis达到每月限额后, 相关服务节点会不停重试, 导致cpu占用高
  - Upstash Redis free tier reached its quota (ERR max requests limit exceeded. Limit: 500000, Usage: 500000), trapping librechat-api in an infinite rapid reconnection retry loop.

## multi-nodes

- make docker services like beszel/woodpecker work in a multi-node architecture like controller/worker mode.

in a multi-nodes high-availability architecture

- please refactor/improve this project to be able to automate devops on multiple vps nodes, with environment variables or interactive shell scripts for automation.
  - ssh should only be used for the first deployment for all vps, later devops should not use ssh, daily devops should work with workflow like `github push > woodpecker update` . 
- the current architecture of Foundation apps/services and Consumer apps/services is good.
  - caddy docker service should be the foundation of all services on all vps nodes.
  - for foundational apps/services like beszel/woodpecker, the deployment should use controller/worker modes. for example, beszel Hub is controller, beszel agent is worker, woodpecker-server is controller, woodpecker-agent is worker.
- on the first deployment, ask the user if the current vps node is Leader/Follower node: 
  - if current vps is Leader node, foundational apps/services will be deployed as controller mode on Leader node, one special case is that beszel agent should also be deployed on Leader node by default, mostly worker should not be deployed on Leader node. Consumer apps/services should not be deployed on Leader node.
  - if current vps is Follower node, foundational apps/services will be deployed as worker mode on Follower node. Consumer apps/services should not be deployed on Leader node, but might be deployed on Follower node.
  - All requests should go to leader node first, then proxying to follower/worker nodes.
- all services/apps except caddy should support to be enabled/disabled by configuration or environment variables, caddy is always enabled on all vps. if user wants to disable a service, configuration should be supported on Leader node. Is this a good idea? 
  - foundation apps like woodpecker/baszel/observer are enabled by default, consumer apps like librechat/cpapi/aichorouter/cursorapi/flowy are enabled by default, all other services/appa are disabled by default.
- currently, some consumer services like cpapi/aichorouter/cursorapi/flowy supports to be deployed to single node, some consumer services like librechat/new-api might be deployed to multiple nodes. there is a architecture problem/inconsistency for multi-nodes consumer services like librechat/new-api, the problem is that they are deployed to all nodes implicitly. please refactor and improve the architecture for multi-nodes consumer services to make the nodes explicit like deploying single-node services. you should design a good solution to make the configuration flexible/extensible so that user can deploy leader/worker_1/worker_2/worker_3/... to different vps nodes easily, these services should not be coupled to specific vps ip. for example, multi-nodes consumer services are configured as leader/worker_1/worker_2 in this git repo, leader/worker_1/worker_2 should support to be deployed to 176.98.170.139/176.98.170.138/176.98.170.137 respectively, they should also support to be deployed to 176.98.170.137/176.98.170.138/176.98.170.139 respectively. 

- please make it configurable/extensible/flexible to change which ip will be leader/follower, so that vps ip can updated easily. data loss when changing ip is allowed, user might migrate data manually.
  - i have configured domain/dns in cloudflare as status.aichorage.de (for beszel), ci.aichorage.de(for woodpecker), cpapi.aichorage.de(for CLIProxyAPI)... generally the url is like *.aichorage.de.
- the architecture should be extensible to add new Consumer apps/services later.

- please also improve the bootstrap/restart related scripts for the use case of restarting vps so that when vps is restarted, all the services can restore correctly and quickly, without data loss. 
  - bootstrap leader node first, then other nodes.
  - the current design of copying config/secrets from leader to follower nodes is good.
  - bootstrap scripts `ops/bootstrap-vps.sh` should be correct and robust for both first deployment and manual re-deployment.
- restic backup should be enabled and use local backup on local vps by default, remote s3-like/R2 backup should be optional.

- please review existing apps/services, analyze all the services/docs/code if you want, then make a comprehensive plan to refactor/improve for both single-node and multi-nodes architecture, making all the services correct, robust, extensible in the long term. 

- review exising code/implementation, make both single-node consumer app and multi-nodes consumer apps work correctly, continue to implement/improve 

- you should make sensitive configurations in environment variables, not hard-coded.
  - i have 3 vps, the leader is 23.254.1xx.xx, the worker is 166.88.1xx.xx and 198.46.1xx.xx . 

## single-node

- a solution has been implemented to support to deploy a new docker service to any follower node by new environment variables or new interactive shell scripts, so that requests still go to leader node then proxied to follower node. for services that high-availability is not required, these services can be deployed to a single server.
- continue to improve the architecture that supports to deploy a new docker service to any follower node, using aichorouter/cpapi as example, making the architecture correct, robust, extensible.

- please design a solution to deploy a apache-answer service called `club` to any follower node user specified. deploy it to worker_1 node by default, just like aichorouter/aichor/flowy. in cloudflare, i have configured club.aichorage.de to leader ip and worker1-club-origin.aichorage.de to worker_1 ip .
  - use the docker image https://hub.docker.com/r/apache/answer
  - source code for club(apache-answer) has been cloned at folder `~/Documents/repos/saas/all-msg-forum-team/answer` for reference if you want.
  - optimize club to take minimal system resources by default for a single node, for example, use sqlite.

- please design a solution to deploy a stalwart service called `mailer` to any follower node user specified. deploy it to worker_3 node by default, just like aichorouter/aichor/flowy. in cloudflare, mail related dns records have been configured .
  - use the docker image  
  - source code for mailer(stalwart) has been cloned at folder `~/Documents/repos/devops/msg-forum-email/stalwart` for reference if you want.
  - source code for stalwart cli has been cloned at folder `~/Documents/repos/devops/msg-forum-email/stalwart-cli` for reference if you want.
  - optimize mailer to take minimal system resources by default for a single node, for example, use RocksDB, disable External Antivirus (ClamAV), Lower Max Concurrent Connections to 300.
- ipv4 is enough, ipv6 is not required.

- please design a solution to deploy a onlyoffice service called `onoffice` to any follower node user specified. deploy it to worker_1 node by default, just like aichorouter/aichor/wabase. in cloudflare, i have configured onoffice.aichorage.de to leader ip and worker1-onoffice-origin.aichorage.de to worker_1 ip .
  - with WOPI, please make onoffice works well with filer(https://filer.aichorage.de) service that is deployed on worker_2 node. 
  - you might use the latest Docker image  https://hub.docker.com/r/onlyoffice/documentserver , and the code for the docker image is at  `~/Documents/repos/office/all-office/onlyoffice/Docker-DocumentServer` for reference .  
  - store the data outside the Docker containers on the host machine as it allows to easily update
  - Enable WOPI by default
  - enable Collaborative editing (review & track changes, comments, chat)
  - enable AI assistant by default
  - enable test example, Persist the /example/ files across container updates. secure the  POST api xxx/example/upload , add basic_auth to caddy to protect file upload.
  - optimize onoffice to take minimal system resources by default for a single node, for example, disable Spell-checking.
  - source code for onoffice has been cloned at folder `~/Documents/repos/office/all-office/onlyoffice` for reference if you want. `~/Documents/repos/office/all-office/onlyoffice/watoffice` is a experimental project that is unrelated to onlyoffice and it can be ignored.
  - source code for filer(filebrowser) has been cloned at folder `~/Documents/repos/saas/filebrowser` for reference if you want.
- [Installing ONLYOFFICE Docs on a local server using Docker ](https://helpcenter.onlyoffice.com/docs/installation/docs-community-install-docker.aspx)
  - ONLYOFFICE Docs is a part of ONLYOFFICE Workspace that comprises also ONLYOFFICE Community Server, ONLYOFFICE Control Panel and ONLYOFFICE Mail. 

- please design a solution to deploy a collabora office service called `collabora` to any follower node user specified. deploy it to worker_2 node by default, just like aichorouter/aichor/wabase. in cloudflare, i have configured collabora.aichorage.de to leader ip and worker2-collabora-origin.aichorage.de to worker_2 ip .
  - with WOPI, please make collabora works well with openclouds(https://openclouds.aichorage.de) service that is also deployed on worker_2 node. 
  - you might use the latest distroless Docker image  https://hub.docker.com/r/collabora/code , and the code for the docker image is at  `~/Documents/repos/saas/all-office/collabora-online.mirror/docker` for reference . The image already ships a health check that uses the built-in probe `["CMD", "/usr/bin/coolwsd", "--probe"]`.
  - enable built-in AI assistant by default
  - Enable settings iframe 
  - optimize collabora to take minimal system resources by default for a single node, for example, disable grammar checking using LanguageTool, disable Translation like deepL.
  - source code for collabora has been cloned at folder `~/Documents/repos/saas/all-office/collabora-online.mirror` for reference if you want.
  - source code for openclouds(opencloud) has been cloned at folder `~/Documents/repos/saas/all-storage/opencloud` and `~/Documents/repos/saas/all-storage/opencloud-compose` for reference if you want.

- please design a solution to deploy a gitea service called `gtea` to any follower node user specified. deploy it to worker_2 node by default, just like aichorouter/aichor/wabase. in cloudflare, i have configured gtea.aichorage.de to leader ip and worker2-gtea-origin.aichorage.de to worker_2 ip .
  - use the docker image docker.gitea.com/gitea 
  - make gtea work well with fail2ban on worker_2 node.
  - Enable recording Audit Log.
  - optimize gtea to take minimal system resources by default for a single node, for example, use sqlite, disable LFS support, disable Repository indexer.
  - source code for gtea(gitea) has been cloned at folder `~/Documents/repos/saas/all-devops/gitea` for reference if you want.

- please design a solution to deploy a outline wiki service called `outline` to any follower node user specified. deploy it to worker_4 node by default, just like aichorouter/aichor/wabase. in cloudflare, i have configured outline.aichorage.de to leader ip and worker4-outline-origin.aichorage.de to worker_4 ip .
  - the default Authentication should use auther.aichorage.de from worker_1 node, you might refer to related code/config .
  - store file uploads on the same server that Outline is running. When running in docker, files are stored inside the container by default. please configure files to be persisted to the host file system.
  - optimize outline to take minimal system resources by default for a single node, for example, use sqlite, disable Tika, disable AI.
  - source code for outline has been cloned at folder `~/Documents/repos/saas/outline` for reference if you want.
  - source code for auther(authelia) has been cloned at folder `~/Documents/repos/saas/authelia` for reference if you want.

- please design a solution to deploy a opencloud service called `openclouds` to any follower node user specified. deploy it to worker_2 node by default, just like aichorouter/aichor/filer/...  you might refer to `~/Documents/repos/saas/all-storage/opencloud-compose` and `~/Documents/repos/saas/all-storage/opencloud-docs`, you might use it directly or use custom config and make openclouds easy to follow official updates in the future. in cloudflare, i have configured openclouds.aichorage.de to leader ip and worker2-openclouds-origin.aichorage.de to worker_2 ip .
  - support oidc with existing auther.aichorage.de service from worker_1 node. 
  - Use PosixFS regular filesystem as the openclouds storage backend
  - mount persistent local directories for configuration and data.
  - Set Default Quota per User Role with 5GB.
  - optimize openclouds to take minimal system resources by default for a single node, for example, disable Collabora office integration, disable frontend update check.
  - source code for openclouds(opencloud) has been cloned at folder `~/Documents/repos/saas/all-storage/opencloud` and `~/Documents/repos/saas/all-storage/opencloud-compose` for reference if you want.
  - source code for auther(authelia) has been cloned at folder `~/Documents/repos/saas/authelia` for reference if you want.

- please design a solution to deploy a filebrowser service called `filer` to any follower node user specified. deploy it to worker_2 node by default, just like aichorouter/aichor. in cloudflare, i have configured filer.aichorage.de to leader ip and worker2-filer-origin.aichorage.de to worker_2 ip .
  - support simple Password authentication, no oidc for now. disable signup by default.
  - support User Directory Auto-Creation, and  Shared + Personal directories
  - support Storage quotas(folder, per-user scope, and share caps) 
  - support to use SQLite as its indexing backend
  - optimize filer to take minimal system resources by default for a single node, for example, use sqlite, disable FFmpeg, disable onlyoffice integration.
  - source code for filer(filebrowser) has been cloned at folder `~/Documents/repos/saas/filebrowser` for reference if you want.

- please design a solution to deploy a paperless-ngx service called `paperlex` to any follower node user specified. deploy it to worker_2 node by default, just like aichorouter/aichor. in cloudflare, i have configured paperlex.aichorage.de to leader ip and worker2-paperlex-origin.aichorage.de to worker_2 ip .
  - source code for paperlex(paperless-ngx) has been cloned at folder `~/Documents/repos/saas/paperless-ngx` for reference if you want.
  - optimize paperlex to take minimal system resources by default for a single node, for example, use sqlite, disable Tika, disable AI.

- please design a solution to deploy a lasuite-docs service called `ladocs` to any follower node user specified, also design sensible configurations to make it work well on a single vps. please deploy it to worker_5 node by default, just like aichorouter/flowy/wabase. in cloudflare, i have configured ladocs.aichorage.de to leader ip and worker5-ladocs-origin.aichorage.de to worker_5 ip .
  - source code for ladocs(lasuite-docs) has been cloned at folder `~/Documents/repos/saas/lasuite-docs` for reference if you want.
  - `~/Documents/repos/saas/lasuite-docs/documentation/installation/compose.md` and `~/Documents/repos/saas/lasuite-docs/documentation/examples/compose` are the core doc and examples for docker deployment, you might use self-hosted redis/postgresql/minio if you want. for oidc, please self host authelia docker service with naming `auther` on worker_1 node and make it work well with ladocs.  in cloudflare, i have configured auther.aichorage.de to leader ip and worker1-auther-origin.aichorage.de to worker_1 ip . configure auther/authelia to make it extensible/flexisible so that it might be used with other services in the future. source code for auther(authelia) has been cloned at folder `~/Documents/repos/saas/authelia` for reference if you want.

- please design a solution to deploy a searxng service called `searx` to any follower node user specified. deploy it to worker_2 node by default, just like aichorouter/aichor. in cloudflare, i have configured searx.aichorage.de to leader ip and worker2-searx-origin.aichorage.de to worker_2 ip .
  - source code for searx(searxng) has been cloned at folder `~/Documents/repos/ai-ml-llm/all-search-etl/searxng` for reference if you want.

- please design a solution to deploy a paseo-relay-go service called `relaichor1` to any follower node user specified. deploy it to worker_1 node by default, just like aichorouter/aichor/relaichor. in cloudflare, i have configured relaichor1.aichorage.de to leader ip and worker1-relaichor1-origin.aichorage.de to worker_1 ip .
  - source code for relaichor1(paseo-relay-go) has been cloned at folder `~/Documents/repos/ai-ml-llm/all-agi-harness/paseo-relay-go` for reference if you want.
  - relaichor1 should be a standalone consumer service just like relaichor. https://aichor.aichorage.de and https://aichor3.aichorage.de should support to use it in the future.
  - please make it easy to switch between relaichor and relaichor1 service for user, so that user might use either relaichor or relaichor1 if they want.
- please design a solution to deploy a paseo-relay service called `relaichor` to any follower node user specified. deploy it to worker_2 node by default, just like aichorouter/aichor. in cloudflare, i have configured relaichor.aichorage.de to leader ip and worker2-relaichor-origin.aichorage.de to worker_2 ip .
  - source code for relaichor(paseo-relay) has been cloned at folder `~/Documents/repos/ai-ml-llm/all-agi-harness/paseo-relay` for reference if you want.
  - relaichor should be a standalone consumer service. https://aichor.aichorage.de and https://aichor3.aichorage.de should support to use it in the future.

- please design a solution to deploy a paseo service called `aichor1` to any follower node user specified. deploy it to worker_1 node by default, just like aichorouter/aichor. in cloudflare, i have configured aichor1.aichorage.de to leader ip and worker1-aichor1-origin.aichorage.de to worker_1 ip .
  - source code for aichor/aichor1(paseo) has been cloned at folder `~/Documents/repos/ai-ml-llm/all-agi-harness/paseo` for reference if you want.
  - source code for pi agent has been cloned at folder `~/Documents/repos/ai-ml-llm/all-agi-harness/pi` for reference if you want.
  - aichor1 should be similar to aichor, but deployed as a separate service unrelated to aichor. aichor1 might reuse the aichor config and docker image that contains @openai/codex, @anthropic-ai/claude-code, opencode-ai, @earendil-works/pi-coding-agent by default. aichor1 is not designed to achieve high-availability with aichor. In the future, i plan to add aichor1 as a new host in https://aichor.aichorage.de, so that user use the existing aichor host by default, they can also use the aichor1 host. Please design a extensible architecture to make it easy to add more paseo daemon host later.
  - you might update the aichor/aichor1 docker image to the latest published version.
- please improve aichor by creating a child docker image that contains the latest @openai/codex, @anthropic-ai/claude-code, opencode-ai, @earendil-works/pi-coding-agent by default, so that user can use the remote agent out of the box. this doc `~/Documents/repos/ai-ml-llm/all-agi-harness/paseo/public-docs/docker.md` is a good reference.
  - i have a idea, like the existing cursorapi, you might put the image at `images/aichor/Dockerfile` , and implement a `ops/publish-aichor-image.sh` , so user can update and publish paseo image manually by the script, then the auto deployment is handled by woodpecker ci.
  - you might refactor/improve the workflow of aichor and cursorapi to reuse common logic and make it consistent.
  - aichor should also work well for unexpected vps restart, the data/config should work, previous conversation list and content should show as normal.
    - `claude -c` or `claude --resume` or `codex resume` or `pi -c` or `pi -r` can show the previous conversation content or list.

- please design a solution to deploy a bentopdf service called `wapdf` to any follower node user specified. deploy it to worker_2 node by default, just like aichorouter/cpapi. i have configured wapdf.aichorage.de to leader ip and worker2-wapdf-origin.aichorage.de to worker-2 ip .
  - source code for wapdf(bentopdf) has been cloned at folder `~/Documents/repos/office/ilove-bentopdf` for reference if you want.

- please design a solution to deploy a grist service called `wabase` to any follower node user specified. deploy it to worker_4 node by default, just like aichorouter/flowy/... `wabase.aichorage.de` has been configured at cloudflare.
  - source code for wabase(grist) has been cloned at folder `~/Documents/repos/saas/all-airtable/grist-core` for reference if you want. 

- please design a solution to deploy a activepieces service called `flowy` to any follower node user specified. deploy it to worker_3 node by default, just like aichorouter/cpapi. `flowy.aichorage.de` has been configured at cloudflare.
  - source code for flowy(activepieces) has been cloned at folder `~/Documents/repos/saas/activepieces` for reference if you want. 

- please design a solution to deploy a cursor-api-proxy service called `cursorapi` to any follower node user specified. deploy it to worker_1 node by default, just like aichorouter/cpapi. `cursorapi.aichorage.de` has been configured at cloudflare.
  - source code for cursorapi(cursor-api-proxy) has been cloned at folder `~/Documents/repos/ai-ml-llm/all-router-2api/cursor-api-proxy` for reference if you want. 
  - you might use the provided docker config or custom docker config with optional CURSOR_API_KEY configured by user manually.

- please design a solution to deploy a outlookEmail service called `pigeon` to any follower node user specified. deploy it to worker_2 node by default, just like aichorouter/cpapi. `pigeon.aichorage.de` has been configured at cloudflare.
  - pigeon should work well with https://mail.szlottery.eu.org so that it can receive and send emails as mail.szlottery.eu.org. you might use support@szlottery.eu.org for testing, you might also use 837276086@qq.com for testing.
  - source code for pigeon(outlookEmail) has been cloned at folder `~/Documents/repos/devops/all-saas/outlookEmail` for reference if you want.  you might use the provided docker config or custom docker config.

- observer has been migrated to foundation
  - please design a solution to deploy a openobserve service called `observer` to any follower node user specified.  also deploy it to worker_1 node, just like aichorouter/cpapi. `observer.aichorage.de` has been configured at cloudflare.
  - source code for openobserve has been cloned at folder `../all-logging/openobserve` for reference if you want.  you might use the provided docker config or custom docker config.

- optimize relaichor for single-node, minimal cpu/ram resources. 
  - by default, the max cpu should be 0.8, the max ram should be 0.9gb.
  - if required, cloudflare r2 might be used.

- review exising code/implementation, make both single-node consumer app and multi-nodes consumer apps work correctly, make a comprehensive plan to implement/improve relaichor.

- you might refactor/reorganize/improve the architecture/logic if it helps to make it correct, robust, extensible in the long term. only if there are obvious bugs or design defects, then you might propose big refactor or huge change. if there is only subtle bugs, just propose to improve the existing architecture.

- review your implementation, make both single-node consumer app and multi-nodes consumer apps work correctly, make a comprehensive plan to implement/improve aichorouter and cpapi.

- worker-4 is not bootstraped for now, i will run `ops/bootstrap-vps.sh` script on worker-4 node after your configuration and implementation.

- you might do multi-stage implementation to deploy wabase, 
- you might run `ssh root@107.175.66.2` as worker_1 node and do whatever you want.

- in cloudflare, i have configured wabase.aichorage.de to leader ip and worker4-wabase-origin.aichorage.de to worker-4 ip .

## single-orphan-node

- continue to improve the architecture that supports to deploy a new docker service to any follower node, using aichorouter/cpapi as example, making the architecture correct, robust, extensible.

- a architecture has been implemented to support to deploy a new docker service to any follower node by new environment variables or new interactive shell scripts, so that requests always go to the follower node directly without leader node, just like a orphan service. verge service is an example. a orphan service is intentionally single-node; high availability is out of scope.
- use hysteria/verge as a example use case of this architecture/solution.

- please design a solution to deploy a hysteria service called `verge2` to any follower node user specified. deploy it to worker_2 node by default. in cloudflare i have configured verge2.aichorage.de to worker_2 node ip .
  - verge2 and verge have the same features and use the same docker image, but they are 2 unrelated services as 2 orphan service without high availability.
  - source code for verge/verge2(hysteria2) has been cloned at folder `~/Documents/repos/devops/all-vpn-proxy/hysteria` for reference if you want.
  - source code for clashx meta has been cloned at folder `~/Documents/repos/devops/all-vpn-proxy/ClashX.Meta` for reference if you want.
  - source code for clashx meta mihomo has been cloned at folder `~/Documents/repos/devops/all-vpn-proxy/mihomo` for reference if you want.
  - source code for ClashMetaForAndroid has been cloned at folder `../all-vpn-proxy/ClashMetaForAndroid` for reference if you want.
  - source code for FlClash has been cloned at folder `../all-vpn-proxy/FlClash` for reference if you want.

- you might refer to how wabase/verge are configured on worker_4 node. requests to wabase still go to leader node first, but requests to verge goes directly to worker_4 node.
  - similarly, on worker_2 node, only requests to verge2 should go directly to worker_2 node, all other requests to services like librechat/wapdf/aichor/relaichor/searx should still go to leader node first. 
  - you might improve the config/architecture to make orphan service and consumer service correct and consistent.

- optimize verge for single-node, minimal cpu/ram resources. 

- please also improve the bootstrap/restart related scripts for the use case of restarting vps so that when vps is restarted, all the services including orphan services can restore correctly and quickly, without data loss. 
  - bootstrap leader node first, then other nodes.
  - the current design of copying config/secrets from leader to follower nodes is good.
  - bootstrap scripts `ops/bootstrap-vps.sh` should be correct and robust for both first deployment and manual re-deployment.

- you might reuse existing utils/scripts if it helps. 
- if this feature is very different from existing services, you might design it as a standalone feature with standalone scripts.

- review exising code/implementation, make single-node consumer services, multi-nodes consumer services, orphan-node services all work correctly, make a comprehensive plan to implement/improve verge2.

- 
- 
- 
- 
- 
- 
- 
- 

- this repo is still beta software.
- legacy/unused code might be refactored or removed. compatibility layer is not required. just using the latest code/logic is ok.

## changing-vps

- I want to change vps ip of worker_1 node from current ip 166.88.160.139 to a new vps with ip 107.175.66.2.
  - my idea is like this: assume root permission is given on both vps and target-ip vps is new vps, also assume dns has already been updated in cloudflare. please design a script at `ops/change-vps-for-consumer-node.sh` that can receive source-ip and target-ip, then `scp` existing config/secrets/sqlite/pglite/data from source-ip to current mac/linux at `~/backup-vps` as temporary backup(local restic backup should be ignored, data loss is allowed), then `scp` temporary backup at `~/backup-vps` to target-ip with the same location. then run `scp ops/bootstrap-vps.sh "root@targetIp:/root/llm-hub-lite-bootstrap.sh"`, then run bootstrap script on target-ip vps to bootstrap with the `node-id` from source-ip to start the services. finally remind user to manually clean up `~/backup-vps` and run`ops/clean-vps.sh` on source-ip vps.
  - after changing ip, all vps should still work, all services including caddy/beszel/woodpacker/observer should still work.
  - How do you like my idea? If it is okay, you might improve it. then make a comprehensive plan to implement it.

- i have run `clean-vps.sh` on 192.3.9xx.xxx. 
- I want to continue to change vps ip of worker_3 node from current ip 198.46.1xx.xxx to a clean vps with ip 192.3.9xx.xxx.
- does script `ops/change-vps-for-consumer-node.sh` provide good support it ? 
- after changing ip, all vps should still work, all services including caddy/beszel/woodpacker/observer should still work.
- analyze related script/code, you might refactor/improve the logic for migration. 
- add a option to disable restic backup for migration, it should be off by default, but turn it on for worker_3 because 192.3.9xx.xxx has very little disk size.
- finally explain to me step by step how to migrate worker_3 node.

- I want to change vps ip of worker_4 node from current ip 198.46.xx.xx to a new vps with ip 23.94.xx.xx.
  - root permission is given on both vps and target-ip vps is a new vps. dns has already been updated in cloudflare.
  - there is a helper script at ops/change-vps-for-consumer-node.sh, it can receive source-ip and target-ip, then `scp` existing config/secrets/sqlite/pglite/data from source-ip to current mac/linux at `~/backup-vps` as temporary backup(local restic backup should be ignored, logs or data loss is allowed), then `scp` temporary backup at `~/backup-vps` to target-ip with the same location. then run `scp ops/bootstrap-vps.sh "root@targetIp:/root/llm-hub-lite-bootstrap.sh"`, then run bootstrap script on target-ip vps to bootstrap with the `node-id` from source-ip to start the services. finally remind user to manually clean up `~/backup-vps` and run`ops/clean-vps.sh` on source-ip vps.
  - after changing ip, all vps should still work, all services  on worker_4 node should still work.
  - How do you like my idea? If it is okay, you might improve it. then make a comprehensive plan to implement it.

- you might run `ssh root@198.46.xx.xx`  or  `ssh root@23.94.xx.xx` and do whatever you want.

- the current goal is to swap ip of verges node and worker_5 node and make all the services still work well. you should migrate all services/data/config of current verges node to worker_5 node, migrate all services/data/config of current worker_5 node to verges node. after you finish the goal, all the services should still work well.
  - you might backup data to another vps(137.175.xx.xx) before transferring data if you want . or you might design better ideas for swapping vps .

- 
- 
- 

- some problem is that current `worker_2` node(192.3.xxx.xxx) has logical id `worker_3`.

- you might run `ssh root@ip` and do whatever you want.

## monitor/observability

- cpu usage in worker_1 node always takes up to 27%-50% even when idle, while all other 4 vps takes only 4%-10% cpu most of the time.
- please ssh into worker_1 node , analyze cpu usage, then make a comprehensive plan to improve cpu usage for core services on this vps node to make worker_1 node healthy.
- you might also pay attention to the backup/recovery/restic related daemon/services, it might cause high cpu usage.

- analyze related code/config to recheck if restic is the cuase, then fix it and improve it.  

- after your cleanup/improvements, all services on worker_1 node should still work well.

## security

- review the config on all vps, make the architecture more secure, robust in the long term.

## aichor/paseo

- https://aichor.aichorage.de and https://relaichor.aichorage.de are running well.
- i have downloaded paseo mac app and android app, how can i use android app to control mac daemon or aichor daemon with relaichor .

## woodpacker

- recent woodpacker tasks/pipelines mostly take 13/13/12/13/10/... minutes.
- it is too slow and driving users impatient/crazy.
- please review the architecture of woodpacker cicd and core devops scripts/code, then design a correct, robust, fast, extensible solution to speed up the cicd experience. the goal is that when users run `git push` to github, woodpacker can handle the tasks correctly and fast, the auto deployment workflow should be intuitive and fluent.
- you might refactor/reorganize/improve the architecture/logic if it helps to make it correct, robust, extensible in the long term. 
- please design a correct/robust/extensible architecture for cicd, use parallel design if it helps and without too much complexity, serial tasks might still be used for correctness and simplicity.
- when implementing parallelism for ci tasks, take care of the task order for important use cases like updating foundational services like caddy/besze/woodpecker/observer, you might prioritze leader node first then follower if helps.
- this repo is still beta software.
- legacy/unused code might be refactored or removed. compatibility layer is not required. just using the latest code/logic is ok.

- after your refactor/improvement, all services should still work, all config/secrets should not be lost, most data should not be lost, single-node consumer services, multi-nodes consumer services, orphan-node services should all work correctly.

- review exising code/implementation, then make a comprehensive plan to refactor/improve the cicd architecture/experience.

- review exising code/implementation, then continue to improve the cicd architecture/experience.

## 🐛 issues

- 配置其他域名如 https://datalking.dpdns.org 重定向到 https://wabase.aichorage.de 时，提示 SSL handshake failed

- 
- 
- 
- 
- 

# llm-hub-red
- you might design a multi-phase implementation to deploy the code if it helps.

- you might use ssh to login leader/worker nodes and do whatever you want.
  - euleader: ssh root@151.242.127.35
  - euworker_1: ssh root@37.114.48.113
  - euworker_2: ssh root@185.45.194.24
  - euworker_3: ssh root@195.170.172.228
  - euworker_4: ssh root@62.105.222.178
# llm-hub-bay 🚧
- you might design a multi-phase implementation to deploy the code if it helps.

- you might use ssh to login leader/worker nodes and do whatever you want.
  - bayleader: ssh root@198.46.182.199
  - bayworker_1: ssh root@198.46.138.157
  - bayworker_2: ssh root@185.255.113.38
  - bayworker_3: ssh root@170.205.52.32
  - bayworker_4: ssh root@198.13.40.240
  - bayworker_5: ssh root@192.3.245.90
  - bayworker_6: ssh root@158.51.124.163
  - bayworker_7: ssh root@
# surge/raw-ip-vps
- this repo should be a reproducible apps/consumer-services stack using docker. 
- for daily deployment, after code changes are pushed to github, changes will be git pulled to vps, then user can run restart scripts to restart services.

- services in this repo are mostly deployed to a standalone vps node called primary node(ubuntu 26.04). currently it serves caddy/hysteria2/gost. all services works well.
  - code/services in `./indigenous-node` are deployed to another vps node called indigenous node (debian 13). services from indigenous node support to work with or without services from primary node.

- please refactor/improve this project to be able to automate devops on a single vps node, with environment variables or interactive shell scripts for automation.

- caddy service should be the foundation of all other services . 
  - All requests should go to caddy first, then proxying to other consumer services.

- please design a solution to deploy a hysteria consumer service called `verges`. it is enabled by default. in cloudflare, i have already configured `verges.aichorage.de` to the vps node ip.
  - source code for verges(hysteria) has been cloned at folder `../all-vpn-proxy/hysteria` for reference if you want.
- more service might be added later.

- all services/apps except caddy should support to be enabled/disabled by configuration or environment variables, caddy is always enabled. if user wants to disable a service, configuration changes should be pushed to github . Is this a good idea? 

- please make it configurable/extensible/flexible to change which vps ip, so that vps ip can updated easily. data loss when changing ip is allowed, user might migrate data manually.
  - the architecture should be extensible to add new consumer apps/services later.

- please also improve the bootstrap/restart related scripts for the use case of restarting vps so that when vps is restarted, all the services can restore correctly and quickly, with the same data/config. 

- please review existing apps/services, analyze all the services/docs/code if you want, then make a comprehensive plan to refactor/improve for a single-node docker services architecture, making all the services correct, robust, extensible in the long term. 

- 
- 

- you might do multi-stage implementation to deploy the code if it helps, 
- you might run `ssh root@137.175.xx.xx` as the vps node and do whatever you want.

- 
- 
- 
- 
- 

- this repo is still beta software. legacy/unused code might be refactored or removed. compatibility layer is not required. just using the latest code/logic is ok.

- you might use ssh to login vps nodes and do whatever you want.
  - surge: ssh root@154.23.172.251
  - surging: ssh root@surging
  - surging1: ssh root@surging1
  - stash1: ssh root@stash1
  - stash2: ssh root@stash2

## forwarding/chaining

- services in this repo are mostly deployed to a standalone vps node called primary node(ubuntu 26.04). currently it serves caddy/hysteria2/gost. all services works well.
  - code/services in `./indigenous-node` are deployed to another vps node called indigenous node (debian 13). services from indigenous node support to work with or without services from primary node.
  - the verges service from primary node can be accessed as verges.aichorage.de. the proxy service related to indigenous node and primary node can be accessed as edge-direct.aichorage.de or edge.aichorage.de .
  - the vless+reality proxy of indigenous node uses 3x-ui without docker.
  - a client can use edge-direct.aichorage.de:443 (direct) or edge.aichorage.de:8443 (via primary).

- but the ip/network quality of primary node is not good, gemini/claude might reject service. 

- i just bought a new vps node called indigenous node (debian 13), which has good ip/network quality. 
- please keep the existing primary node services including verges still work and deisgn a solution to deploy a proxy forwarding service using primary node and indigenous node. 
  - my idea is like that: when user visit google.com, request first goes to primary node, and it just directly forwards to indigenous node, and the indigenous node uses vless+reality to proxying access to google.com with good ip. so finally it looks like that user visits google.com using the indigenous ip. how do you like my idea? you might improve it.
- the network forwarding of primary node might use gost with docker.
- the vless+reality proxy of indigenous node might use 3x-ui without docker, you might write some script at folder `./indigenous-node` and git cloned to the indigenous node to run the start/devops related script. please design a good architecture to automate devops on indigenous node just like on primary mode, with environment variables or interactive shell scripts for automation. please also improve the bootstrap/restart related scripts for the use case of restarting indigenous vps so that when vps is restarted, all the services can restore correctly and quickly, with the same data/config. the verges service can be accessed as verges.aichorage.de, you might also design similar config for proxying service like `edge.aichorage.de` on indigenous node if you want. i have not configured related dns/domain on cloudflare.
  - indigenous node vps has only 1 cpu, 512mb ram, 3gb disk space in total, please optimize the configurations of vless+reality for minimal system resources usage.
  - source code for verge/verge2(hysteria2) has been cloned at folder `~/Documents/repos/devops/all-vpn-proxy/hysteria` for reference if you want.
  - source code for gost has been cloned at folder `~/Documents/repos/devops/all-vpn-proxy/gost` for reference if you want.
  - source code for 3x-ui has been cloned at folder `../all-vpn-proxy/3x-ui` for reference if you want.
  - source code for Xray has been cloned at folder `../all-vpn-proxy/Xray-core` for reference if you want.
  - source code for REALITY has been cloned at folder `../all-vpn-proxy/REALITY` for reference if you want.

- since indigenous node runs vless+reality, is it possible to support both primary node proxy forwarding mode and standalone no-forwarding proxying mode so that user can choose to use the mode they want? it would be even better if user can switch different config from the 3x-ui webapp or run some scripts to update config from vps cli.

- please review existing apps/services, analyze all the services/docs/code if you want, then make a comprehensive plan to refactor/improve for a good proxy forwarding architecture, making all the services correct, robust, extensible in the long term. 

- make it configurable/extensible/flexible to support to run indigenous related scripts/services on other vps, so that vps can updated easily. Also make it configurable/extensible/flexible to support other forwarding service so that primary node might be easily replaced with other vps. data loss when changing ip is allowed, user might migrate data manually. user might update related config in cloudflare manually.

- sensitive data like auth-token/ip should not be git committed, they might exist in git ignored files like .env.

- you might run `ssh root@137.175.xx.xx` as the primary node and do whatever you want.
- you might run `ssh root@76.9.xx.xx` as the indigenous node and do whatever you want.

- 
- 
- 

## NAT/LXC

- roadmap
  - 懒猫禁止了udp, 所以端口转发udp也会被丢弃

- NAT 通常会限制端口数量和支持的协议
  - 常用端口 22, 80, 443
  - 代理端口 

- you have deployed this repo to many nat/lxc vps: surge, surge1, surge2, surge3, stash1, stash2.
  - i want them to work well with clashx meta on my mac, the config file is at `~/.config/clash.meta/verge2609.yaml`.
  - most of the services are running well.

- I just got 3 NAT/LXC vps: surge1(debian13), surge2(alpine), surge3(alpine). No public port is exposed by default. I added 4 public ports for each vps: 
  - for surge1: 23110 -> 22/tcp, 23111 -> 443/tcp, 23112 -> 80/tcp/udp.
  - for surge2: 23120 -> 22/tcp, 23121 -> 443/tcp, 23122 -> 80/tcp/udp.
  - for surge2: 23130 -> 22/tcp, 23131 -> 443/tcp, 23132 -> 80/tcp/udp.
- please design a automation code/scripts solution that can be deployed to any vps. The solution should support to install vless+reality+vision by default, and a optional gost proxying/forwarding service. i have configured surge1.aichorage.de, surge2.aichorage.de, surge3.aichorage.de in cloudflare . after your implementation and deployment, i want surge1/surge2/surge3 work well with clashx meta on my mac, the config file is at `~/.config/clash.meta/verge2609.yaml`.
  - i have another proxying service verge2.aichorage.de as worker_2 node at folder `~/Documents/repos/devops/llm-hub-lite` . you might update code in llm-hub-lite if you want.
  - i want to enable gost forwarding on surge1 node, i have configured surge1-relay.aichorage.de in cloudflare, please make it like this: verge2.aichorage.de can be used directly, surge1-relay.aichorage.de can be used as a proxying to verge2.aichorage.de, because surge1-relay is better for peak hours traffic.

- also design a solution to auto restart all services on vps restart, so that all services are usable for restart.

- you might run `ssh surge1` as surge1 node and do whatever you want.
- you might run `ssh surge2` as surge2 node and do whatever you want.
- you might run `ssh surge3` as surge3 node and do whatever you want.

- review your implementation/config, test core deployments, continue to improve, make it correct, robust, extensible.
- to make clashx meta experience faster/better with surge1/surge2/surge3, improve vless/reality/vision stack with tcp tuning, bbr, or example config like below

```
cat > /etc/sysctl.d/99-bbr.conf <<'EOF'
net.ipv4.tcp_congestion_control=bbr
net.core.default_qdisc=fq
net.ipv4.tcp_fastopen=3
net.core.rmem_max=67108864
net.core.wmem_max=67108864
net.ipv4.tcp_rmem=4096 87380 67108864
net.ipv4.tcp_wmem=4096 65536 67108864
net.ipv4.tcp_moderate_rcvbuf=1
EOF
```

- please also try to make gost service flexible and vendor/framework neutural, so that i might use surge2/surge3 as forwarding service in the future, or i might use gost to proxying other new service in the future, make it configurable/flexible.

- 
- 
- 
- 
- 
- 

- every NAT/LXC vps has very limited ram/disk-space, optimize it for minimal resource usage.
- make the deploy automation scripts flexible to support both debian/ubuntu and alpine, so that the optimized config can be auto select and used for the corresponding linux os.

- 
- 
- 
- 
- 
- 

- please check whether the 4 ports are open and tcp/udp are working well on each vps.
# naming
- i want to add a prefix or suffix to word "agent" to express a feature of AI agent. I might use it as the logo or brand name for my agent/llm product. Please design some good names for me
# more
- When a task requires deleting, moving, or renaming more than one file, stop and present a clear list of affected files. Do not execute the command until the user provides approval or confirmation. 

```prompt

```
