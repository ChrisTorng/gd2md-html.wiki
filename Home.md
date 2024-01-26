This repo is a fork of [Docs to Markdown](https://github.com/evbacher/gd2md-html). Reference to [original docs](https://github.com/evbacher/gd2md-html/wiki) for existing features and trouble shooting.

This project is working on my account, and published it for me, through a lengthy procedure. But still can't figure out how to share this testing add-on to anyone who wish to test it. See this issue [How to publish it for anyone who wants to test and help?](https://github.com/ChrisTorng/gd2md-html/discussions/6) for details.

## Manually setup for one doc

1. In your Google Docs page (that you have edit permission), "Extensions - Apps Script"
2. Go to "Project Settings" by clicking left side gear icon
3. Uncheck "Enable Chrome V8 runtime", Check "Show "appsscript.json" manifest file in editor"
4. Go to "Editor" by clicking left side "<>" icon
5. Create [`addon.gs`](https://raw.githubusercontent.com/ChrisTorng/gd2md-html/master/addon/addon.gs.js),[ `gdc.gs`](https://raw.githubusercontent.com/ChrisTorng/gd2md-html/master/addon/gdc.gs.js), [`html.gs`](https://raw.githubusercontent.com/ChrisTorng/gd2md-html/master/addon/html.gs.js) and [`sidebar.html`](https://raw.githubusercontent.com/ChrisTorng/gd2md-html/master/addon/sidebar.html) and fill with raw content
6. "Save project", it will been applied to the from doc
7. Go back to the from doc, "Extension - Docs to HTML Converter - Convert"
8. Click on "HTML" button at the sidebar, the converted HTML will be copied to clipboard

# Test on other doc

1. On the "Apps Script" tab, click on top right "Deploy - Test Deployment"
2. "Select type (gear) - Editor Add-on - + Add test - on Test document - select your target doc - Insert - Save Test - select the saved test - Execute"
3. It opens the target doc, then go through previous 7-8 steps

## Update script

1. Update 3 `.gs` and 1 `.html` manually
2. "Save project" for the from doc, "Test Deployment" and "Execute" for the other docs