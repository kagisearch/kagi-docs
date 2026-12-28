# Community Add-ons

Members of the Kagi community have brought Kagi to their favorite tools!
You can find a list below of integrations that our users have contributed to other products, or built themselves.

If you created or found a Kagi integration with other products or tools, we would happily welcome a [pull request to this page](https://github.com/kagisearch/kagi-docs/edit/main/docs/kagi/community-addons/index.md)!

## Raycast

[Raycast](https://www.raycast.com/) is an extendable launcher application for macOS.

- [FastGPT for Raycast](https://www.raycast.com/http.james/kagi-fastgpt): Bring the power of our [FastGPT API](../api/fastgpt.md) right to your desktop.
- [Kagi Search](https://www.raycast.com/fearoffish/kagi-search): Instant search using the Kagi Search API, with autosuggestions, bang support and access to FastGPT.
- [Kagi News](https://www.raycast.com/mickaphd/kagi-news): Browse [news](https://news.kagi.com/) across 80+ categories with quick summaries featuring key points, source references, and availability in 25+ languages.

## Alfred

[Alfred](https://www.alfredapp.com/) is a macOS utility for adding custom hotkeys, actions, and more.

- [Kagi Alfred Workflow](https://github.com/david-ros/kagi-alfred-workflow): Collection of custom keywords to instantly open Kagi
- [FastGPT Alfred Workflow](https://github.com/david-ros/fastgpt-alfred-workflow): Access our [FastGPT API](../api/fastgpt.md) from your desktop using Alfred.
- [Kagi for Alfred](https://github.com/ljuillerat/alfred-kagi): A powerful Alfred workflow to interact with Kagi Search services

## PopClip

[PopClip](https://www.popclip.app) is a macOS utility tool that pops up with a menu of actions when you select text on your screen.

- [Kagi search extension for PopClip](https://www.popclip.app/extensions/x/1e35e): Search Kagi from anywhere using PopClip.

## Bookmarklets

You can drag one of the following links to the bookmarks bar in your browser to immediately access a specific function of Kagi for the page in your current tab. You may rename the bookmarks however you want afterwards.

<a href="javascript:(function(){var selectedText=window.getSelection().toString().trim();window.location.href='https://kagi.com/search?q=%21ai%20Please%20Critique%3A%20'+(selectedText?encodeURIComponent(selectedText):encodeURIComponent(window.location.href));})();">Critique with !ai bang (same window)</a><br>
<a href="javascript:(function(){var selectedText=window.getSelection().toString().trim();window.open('https://kagi.com/search?q=%21ai%20Please%20Critique%3A%20'+(selectedText?encodeURIComponent(selectedText):encodeURIComponent(location)));})();">Critique with !ai bang (new window/tab)</a><br>
<a href="javascript:location='https://kagi.com/discussdoc?url='+encodeURIComponent(location)">Discuss Document (same window)</a><br>
<a href="javascript:(function(){window.open('https://kagi.com/discussdoc?url='+encodeURIComponent(location))})()">Discuss Document (new window/tab)</a><br>
<a href="javascript:location='https://kagi.com/summarizer/index.html?url='+encodeURIComponent(location)">Summarize (same window)</a><br>
<a href="javascript:(function(){window.open('https://kagi.com/summarizer/index.html?url='+encodeURIComponent(location))})()">Summarize (new window/tab)</a><br>
<a href="javascript:location='https://translate.kagi.com/'+encodeURIComponent(location)">Translate (same window)</a><br>
<a href="javascript:(function(){window.open('https://translate.kagi.com/'+encodeURIComponent(location))})()">Translate (new window/tab)</a><br>

## Apple Shortcuts

- [Summarize URL](https://www.icloud.com/shortcuts/8d2668c84ad34203b47c519e066ce205): Summarize any URL using the Share Sheet or your Clipboard on your iPhone, iPad or Mac - Credits to [Sean Chou](https://twitter.com/sychou)

- [Ask Kagi](https://www.icloud.com/shortcuts/c92d096f37984fe4b756a6ff2eafc795): Ask Kagi's FastGPT AI questions, Siri will read out the result. Great for idle questions in the car! You must insert your own API key, get your API key [here](https://help.kagi.com/kagi/api/fastgpt.html#quick-start) - Credits to [Alex Schuldberg](https://bsky.app/profile/schuldberg.com)

- [Talk to Kagi](https://www.dropbox.com/scl/fi/3v7pv92cold4zwfikn0bi/Talk-to-Kagi.shortcut?rlkey=yp3yjoukdpdspa5nmr4rjsig0&e=1&dl=0): an enhanced version of Alex Schuldberg's Ask Kagi that makes use of Siri's native Text-to-Speech, as well as a conversational loop with a limited memory of previous questions for context. Credits to [Jesse Garrison](https://nightlight.io)

## Script Kit

- [FastGPT for Script Kit](https://scriptkit.com/api/new?name=kagi-fastgpt&url=https://gist.githubusercontent.com/awakenedhaggis/bd9dbf2421325117f7e5c20f62e1c99f/raw/9ab7d843fdfb2bf3b1e3c65e5c4774fe896abc91/kagi-fastgpt.ts): Access our [FastGPT API](../api/fastgpt.md) directly from your desktop using Script Kit.

## Chrome Extension

[FastGPT to Markdown](https://chromewebstore.google.com/detail/kagi-fastgpt-to-markdown/bamhebecdlhhkedgncapjoofbohgiogc): Copy Kagi FastGPT question and answer to your clipboard, nicely formatted in Markdown.

## Emacs
- [kagi.el](https://codeberg.org/bram85/kagi.el): Emacs package that provides access to the Kagi FastGPT and Universal Summarizer API.

## Third party apps

- [Lensai](https://github.com/FaFre/lensai) browser has **[Kagi Integration](https://github.com/FaFre/lensai/wiki/Kagi-Tools)** integrating Kagi's search, assistant, and summarizer tools within a user-friendly interface.

## Kagi FastGPT CLI

- [Kagi FastGPT CLI](https://github.com/0xgingi/kagi-fastgpt-cli) is an interactive CLI written in rust for the FastGPT API.

## Kagi FastGPT Sidebar

- [Kagi FastGPT Sidebar](https://github.com/0xgingi/kagi-fastgpt-sidebar) is a Chrome/Firefox extension that lets you ask questions about a web page using the FastGPT API.

## Playdate

- [Cranky News:](https://github.com/remysucre/cranky-news) Mirror of [Kagi News](https://news.kagi.com/) for Playdate devices.

## TRMNL

- [Kagi News plugin](https://trmnl.com/recipes/45842/) for TRMNL devices.
- [Kagi Small Web plugin](https://trmnl.com/recipes/280932/) for TRMNL devices.

## Pebble
- [Kagi News app](https://apps.rebble.io/en_US/application/692b3f0549be450009b545ce) for Pebble watches

## Terminal reader for Kagi News
- [Kite TUI](https://github.com/KernelFreeze/kite-tui) is a terminal reader for Kagi News. It loads the public category index, fetches category RSS feeds, and lets you browse the latest Kagi summaries without leaving the terminal.

## Omarchy

[Omarchy](https://omarchy.org/) is an Arch Linux-based desktop built on Hyprland.

- [Kagi News for Omarchy](https://github.com/codefriendly/omarchy-kagi-news): Read [Kagi News](https://news.kagi.com/) by category from the Omarchy bar, with summaries, highlights, timelines, and numbered source links.
