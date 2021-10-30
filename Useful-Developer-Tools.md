### Official Docs
- Obsidian Docs: https://github.com/obsidianmd/obsidian-docs/tree/master/en
- Obsidian API: 
	- Formal code: https://github.com/obsidianmd/obsidian-api
        - Go [straight to editor](https://github.dev/obsidianmd/obsidian-api/blob/master/obsidian.d.ts) of the API's TS Code
- Obisidian's Sample Plugin:  https://github.com/obsidianmd/obsidian-sample-plugin
	- Readme (Plugin Dev guide): https://github.com/obsidianmd/obsidian-sample-plugin/blob/master/README.md


### 3rd Party Guides
- Marcus' Guide: https://marcus.se.net/obsidian-plugin-docs/getting-started/create-your-first-plugin
- Youtube video: https://www.youtube.com/watch?v=9lA-jaMNS0k
- Obsidian Community: https://github.com/obsidian-community/obsidian-community-lib
	- Include the "hub": https://github.com/obsidian-community
	- 

### Coding Plugins
- Hot Reload: https://forum.obsidian.md/t/plugin-release-for-developers-hot-reload-the-plugin-s-youre-developing/12185, https://github.com/pjeby/hot-reload
	- With esBuild:
		- [https://github.com/zaydek/esbuild-hot-reload](https://github.com/zaydek/esbuild-hot-reload)
		- [https://how-to.dev/how-to-add-live-reload-to-esbuild-server](https://how-to.dev/how-to-add-live-reload-to-esbuild-server)

- BRAT: Plugin for installing third party plugins before they become community ones.

- Dev Tools: 
	- https://github.com/KjellConnelly/obsidian-dev-tools
		- Displays a console window (great for mobile)
		- Run arbitrary code inside the text of a document
		- Displays a list of icons available


### Plugin Templates
- Obisidian's Sample Plugin:  https://github.com/obsidianmd/obsidian-sample-plugin
- Template to use with ReactJS: https://github.com/obsidian-community/obsidian-react-starter
- Alternative template (with rollup.js): https://github.com/THeK3nger/obsidian-plugin-template


### Dependencies
- CodeMirror (Obsidian's editor): https://codemirror.net/
- Moment.js: 
- obsidian-daily-notes-interface: 

### Important Conventions
- Commits 
	- Use "Conventional Commits" to formalize commit comments:
		- https://github.com/obsidian-community/obsidian-community-lib

- Code Documentation
	- Use TS Doc to document the code so that is readable by the editor with HoverOn tooltips
		- https://github.com/obsidian-community/obsidian-community-lib


### Code Snippets

#### General 
- Liam Cain - https://liamca.in/hello
- Python script to download ALL plugins for searching and browsing for examples
	-  https://pythonrepo.com/repo/claremacrae-obsidian-repos-downloader-python-downloader

#### React
- https://github.com/esm7/obsidian-map-view/blob/master/src/main.ts
