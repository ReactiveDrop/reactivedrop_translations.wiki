# Working with Github
## Forking

## Merging

# Visual Studio Code
[vscode](https://code.visualstudio.com/) is an modern, open-source and free texteditor with tons of extensions, I use 3 of them for this translation project:
![vscode extensions](https://i.imgur.com/rIiNq2L.png)
* DeepL for Visual Studio Code - to work with the DeepL API inside vscode
* Go - to execute helpful scripts in utils folder
* Valve KeyValue Files Support - for colored code in vdf-files

Visual Studio Code has an native UI/UX for git, but you still need to install the [GIT CLI](https://git-scm.com/downloads) to use it.

# Translation API
[DeepL](https://www.deepl.com/) is a translation service which doesn't cost anything (as long as you aren't translating more than 500.000 characters per month).  
You just need an account and an API-Key, you'll find one [here](https://www.deepl.com/account/summary) after you created your account.  
There are for sure other services like DeepL but I'll use this one as my example here.
## Auto-translate using DeepL

## Configuring DeepL

# Search and Replace using Regular Expressions
## General instructions
Ctrl+Shift+L - Selects the found regex
F1 -> Enter - Translates (regex) selected text

## Useful examples
GET GERMAN LINES  
`(?<=german": ).*$` - finds with lookbehind 'german": ' then any character (.) in any repetition (*) then: end of line  
`(?<= )"(.*?)"(?=,)` - match any "string" which is predecessed by a space and has an , ahead  
`(?<=german": )(?<= )"(.*?)"(?=,)` - same with german only in its key  
`(?<=german": )(?<=\s)"(.*?)"(?=,)` - slash s for any whitespace char  
`(?<=german": ")(.*?)(?=",)` - same selection but without quotation marks  
`(?<=".*")\S(.*?)(?=")` - lookbehind for a key in a string, filter out \S (non-witespace chars), lookahead > find end of value  
`(?<!".*english.*")(?<=".*")\S(.*?)(?=")` - filter out lines with the english helper strings

REMOVE ENGLISH LINES  
`\s*(?="\[english)(.*?)\n\s*` - replace with - `\n` (the \s* in the end removes all whitespace chars until hitting the next key)

REMOVE COMMENT LINES  
`// .*\n` - replace with nothing

REMOVE EMPTY LINES  
`\n\n` - replace with - `\n`

### MARK KEYS ONLY (for comparisions)
`^\s*"(.*?)"`

### CLEAR OUT TABS IN THE BEGINNING OF THE LINE
`^\t` - replace with nothing

# Useful vscode extensions
[DeepL](https://marketplace.visualstudio.com/items?itemName=soerenuhrbach.vscode-deepl)  
[Sync Scroll](https://marketplace.visualstudio.com/items?itemName=dqisme.sync-scroll)  
[Valve Keyvalues File Suppport](https://marketplace.visualstudio.com/items?itemName=GEEKiDoS.vdf)  
[Go](https://marketplace.visualstudio.com/items?itemName=golang.Go)  
[GitLens — Git supercharged](https://marketplace.visualstudio.com/items?itemName=eamodio.gitlens)