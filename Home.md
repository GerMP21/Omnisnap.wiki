# Omnisnap developer wiki

Omnisnap captures a page in every browser engine installed on the machine (Blink, Gecko, WebKit), compares the layout of every element against a Chrome baseline, and writes a self-contained report: which element changed, why, whether anyone would see it, and which engine is the odd one out.

This wiki explains **how it works inside**: how the pieces fit, what each module does with its input, where the code lives, and how to change it. It is for people who work on Omnisnap, not for people who use it.

## Where to read what

| You want… | Read |
|---|---|
| To install and use Omnisnap | [README](https://github.com/GerMP21/Omnisnap/blob/0259ece50e0a6e652d2e5d8136bd2953171b0c38/README.md), [quick start](https://github.com/GerMP21/Omnisnap/blob/0259ece50e0a6e652d2e5d8136bd2953171b0c38/docs/quickstart.md), [Action setup](https://github.com/GerMP21/Omnisnap/blob/0259ece50e0a6e652d2e5d8136bd2953171b0c38/docs/github-action-setup.md) |
| What a module **must** do (requirements, thresholds, success criteria) | The module's spec in [`specs/`](https://github.com/GerMP21/Omnisnap/blob/0259ece50e0a6e652d2e5d8136bd2953171b0c38/specs/CAPABILITY-MAP.md). Specs are normative. |
| How a module **does** it, and how the modules fit | This wiki |
| What was decided, measured, and what is left | [`tasks/plan.md`](https://github.com/GerMP21/Omnisnap/blob/0259ece50e0a6e652d2e5d8136bd2953171b0c38/tasks/plan.md), [`tasks/todo.md`](https://github.com/GerMP21/Omnisnap/blob/0259ece50e0a6e652d2e5d8136bd2953171b0c38/tasks/todo.md), [`tasks/backlog.md`](https://github.com/GerMP21/Omnisnap/blob/0259ece50e0a6e652d2e5d8136bd2953171b0c38/tasks/backlog.md), [`docs/status-2026-11-19.md`](https://github.com/GerMP21/Omnisnap/blob/0259ece50e0a6e652d2e5d8136bd2953171b0c38/docs/status-2026-11-19.md) |
| How to contribute (issues, PRs, rules) | [`CONTRIBUTING.md`](https://github.com/GerMP21/Omnisnap/blob/0259ece50e0a6e652d2e5d8136bd2953171b0c38/CONTRIBUTING.md) |

## How to read this wiki

1. [Architecture](https://github.com/GerMP21/Omnisnap/wiki/Architecture): one URL's path from discovery to the report, and the module graph.
2. [Data contracts](https://github.com/GerMP21/Omnisnap/wiki/Data-Contracts): the files that pass between the modules. Everything else reads or writes these.
3. The module pages, in pipeline order (sidebar). Each one has the same sections: role, inputs and outputs, how it works, key files and types, failure handling, tests, where the code differs from the spec, and the spec.
4. [Extending Omnisnap](https://github.com/GerMP21/Omnisnap/wiki/Extending-Omnisnap) when you are about to change something.

The [Glossary](https://github.com/GerMP21/Omnisnap/wiki/Glossary) defines the words the pages use (cause, consequence, tier, probe, lane…).

## How this wiki is kept

- Every page is written against one commit, named in the footer. Code links are pinned to that commit, so a line link stays correct; the commit's age tells you how far the page may have drifted.
- The wiki is not reviewed in pull requests and no CI job reads it. After a release, re-pin it and review the pages of the modules the release touched ([Release process](https://github.com/GerMP21/Omnisnap/wiki/Release-Process)).
- A statement here comes from reading the code at that commit. Where the code and a spec disagree, the page says so under "Where the code differs from the spec".

### Editing notes

These are the GitHub wiki conventions the pages rely on, with their sources:

- The wiki is a git repository: "Wikis are part of Git repositories, so you can make changes locally and push them to your repository using a Git workflow." Clone it with `git clone https://github.com/GerMP21/Omnisnap.wiki.git`; "only changes pushed to the default branch will be made live" ([adding or editing wiki pages](https://docs.github.com/en/communities/documenting-your-project-with-wikis/adding-or-editing-wiki-pages)).
- A page's title comes from its file name: "The filename determines the title of your wiki page, and the file extension determines how your wiki content is rendered" (same page). Pages here are `Title-With-Hyphens.md` at the root; `Home.md` is the landing page (the first page GitHub created).
- Sidebar and footer: "If you create a file named `_Footer.<extension>` or `_Sidebar.<extension>`, we'll use them to populate the footer and sidebar of your wiki" ([footer or sidebar](https://docs.github.com/en/communities/documenting-your-project-with-wikis/creating-a-footer-or-sidebar-for-your-wiki)).
- Links between pages are full URLs: "If your pages are rendered with Markdown, the link syntax is `[Link Text](full-URL-of-wiki-page)`" ([editing wiki content](https://docs.github.com/en/communities/documenting-your-project-with-wikis/editing-wiki-content)). Code links are full URLs pinned to the commit in the footer: a wiki is a separate repository, so a relative link cannot reach the code.
- Diagrams are Mermaid: "Diagram rendering is available in GitHub Issues, GitHub Discussions, pull requests, wikis, and Markdown files" ([creating diagrams](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/creating-diagrams)).
