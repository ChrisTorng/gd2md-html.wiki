This repo is a fork of [Docs to Markdown](https://github.com/evbacher/gd2md-html). Reference to [original docs](https://github.com/evbacher/gd2md-html/wiki) for existing features and trouble shooting.

This project is working on my account, and published it for me, through a lengthy procedure. But still can't figure out how to share this testing add-on to anyone who wish to test it. See this issue [How to publish it for anyone who wants to test and help?](https://github.com/ChrisTorng/gd2md-html/discussions/6) for details.

## Manually setup for your account

1. In your Google Docs page (that you have edit permission), "Extensions - Apps Script"
2. Go to "Project Settings" by clicking leftside gear icon
3. Uncheck "Enable Chrome V8 runtime", Check "Show "appsscript.json" manifest file in editor"
4. Go to "Editor" by clicking leftside "<>" icon
5. Create [`addon.gs`](https://raw.githubusercontent.com/ChrisTorng/gd2md-html/master/addon/addon.gs.js),[ `gdc.gs`](https://raw.githubusercontent.com/ChrisTorng/gd2md-html/master/addon/gdc.gs.js), [`html.gs`](https://raw.githubusercontent.com/ChrisTorng/gd2md-html/master/addon/html.gs.js) and [`sidebar.html`](https://raw.githubusercontent.com/ChrisTorng/gd2md-html/master/addon/sidebar.html) and fill with raw content
6. "Save project"
6. Click on top right "Deploy - Test Deployment"
7. "Select type (gear) - Editor Add-on - + Add test - on Test document - select your testing doc - Insert - Save Test - select the saved test - Execute"
8. It opens the selected doc, "Extension - Docs to HTML Converter - Convert"
9. Click on "HTML" button at the sidebar, the converted HTML will be copied to clipboard

## Update script

1. Update 3 `.gs` and 1 `.html` manually
2. Go through previous step 6-9.