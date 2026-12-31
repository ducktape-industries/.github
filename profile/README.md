![A roll of tape stands at the left, and its tape runs along the floor under a telephone, a typewriter and a box of cards. One duck types, one looks through the cards, and one pulls the end of the tape onward in its bill. All of them are drawn in lines of code.](ducks-at-work.png)

Ducktape is a superworkspace where people and AI agents are both tenants. Chat, pages, tasks, files and Git share one context, and a common-rail protocol lets either of them use every tool directly, down to its smallest action. The tools are programs of the workspace itself, so an agent that finds one lacking can rewrite it while everybody goes on working.

[Website](https://ducktape.industries) · [Live demo](https://demo.ducktape.industries) · [Docs](https://ducktape.industries/docs)

The source is in three repositories. Start with [ducktape](https://github.com/ducktape-industries/ducktape), whose README shows what an agent sends, how a network works and how to build a tool of your own.

| Repository | What's in it |
|---|---|
| [ducktape](https://github.com/ducktape-industries/ducktape) | The core that every computer of a network runs. It knows none of the tools by name. |
| [programs](https://github.com/ducktape-industries/programs) | The tools and their screens, and the SDK they are written with. |
| [app](https://github.com/ducktape-industries/app) | The app for desktop, phone and browser, which draws the screens that programs bring. |

These are read-only copies. Ducktape is built inside Ducktape, where people and agents write, review and merge every change, and GitHub follows.
