# Highlight regex

Highlight (*decorate*) what you want with Regex in VS Code

**Examples** available at [examples.md](examples.md)

![demo](images/demo.gif)

## Choose by name(s)

**Highlight Regex: Choose by name(s)** (*highlight.regex.choose.names*) command.

![demo choose by name](images/demoChooseByName.gif)

## Tree manager

### Select

Choose from tree your regexes.

![tree select workspace](images/treeSelectWorkspace.gif)

### Edit

Edit key(s) within workspace json settings.

![tree edit workspace](images/treeEditItemWorkspace.gif)

### Priority

Change the order of regexes to adjust their priority.

![tree priority workspace](images/treePriorityWorkspace.gif)

### Delete

Delete with contectual menu.

![tree delete workspace](images/treeDeleteWorkspace.gif)

### Navigate

Navigate through regex matches in the active, visible or custom trees.

![tree active search](images/treeActiveSearch.gif)
![tree visible search](images/treeVisibleSearch.gif)
![tree custom search](images/treeCustomSearch.gif)

Use the zoom button in the view title to show the matches by regex, capture group and child regex (labels are the regex or the capture group source).

## Commands

|Name|Command|Description|
|---|---|---|
|**Highlight Regex: Choose by name(s)**|*highlight.regex.choose.names*|Activate/Desactivate specific regexes|
|**Highlight Regex: Clear Cache**|*highlight.regex.clear.cache*|Remove the cache and refresh all scopes regexes|
|**Highlight Regex: Refresh**|*highlight.regex.refresh*|Refresh all scopes regexes at visible(s) editor(s)|
|**Highlight Regex: Toggle**|*highlight.regex.toggle*|Activate/Desactivate all scopes regexes|
|**Highlight Regex: Global Toggle**|*highlight.regex.global.toggle*|Activate/Desactivate all regexes of global scope|
|**Highlight Regex: Workspace Toggle**|*highlight.regex.workspace.toggle*|Activate/Desactivate all regexes of workspace scope|

## Basic Settings

|Name|Description|Default|
|---|---|---|
|**highlight.regex.cacheLimit**|Limit of cache|1000|
|**highlight.regex.defaultRegexLimit**|Default limit of search regex|50000|
|**highlight.regex.defaultRegexFlag**|Default regex flag|gm|
|**highlight.regex.delay**|Delay to applicate decorations after update events (in milliseconds)|200|

## Regexes Settings

The **highlight.regex.regexes** and **highlight.regex.workspace.regexes** properties take a list of objects.  
The first object level can include the following properties:

|Name|Description|
|---|---|
|**name**|A name of regexes|
|**description**|A description of regexes|
|**active**|Set to false for disable these regexes|
|**languageIds**|A list of language IDs used to apply child decorations|
|**languageRegex**|If languageIds not define, A regex pattern that, when matched with the language ID, applies child decorations|
|**filenameRegex**|A regex pattern that, when matched with the file path, applies child decorations|
|**regexes**|A list of objects with the [Regexes child settings](#regexes-child-settings) properties|

### Regexes child settings

|Name|Description|
|---|---|
|**index**|The index or name of the matched regex group (default is 0)|
|**regex**|The regex pattern to be applied (string or strings list)|
|**regexFlag**|The flag for the regex (default is **highlight.regex.defaultRegexFlag**)|
|**regexLimit**|The limit on how many matches the regex can find (default is **highlight.regex.defaultRegexLimit**)|
|**decorations**|A list of [VS Code decorations](https://code.visualstudio.com/api/references/vscode-api#DecorationRenderOptions)<br>- Optionnal **index** property to indicate the index or name of the matched regex group.<br>- Optionnal **hoverMessage** property to add a message when hovering over a match group (supports `$0..$n`, `$<name>`, `$$`)<br>- Optionnal **problem** property to report a match group in the Problems panel (`message`, `severity`, `source`, `code`, `codeUrl`, `tags`)|
|**regexes**|A list of child [Regexes child settings](#regexes-child-settings)|

### Default "highlight.regex.regexes" setting
```jsonc
"highlight.regex.regexes": [
  {
    "name": "TODO/CRITICAL",
    "description": "Show todo and critical keyword on comment(s)",
    "languageRegex": "\\b(c|cpp|go|java|javascript|php|rust|typescript)\\b",
    "regexes": [
      {
        // string and comment
        "regex": [
          "\"(?:[^\"\\\\]*(?:\\\\.[^\"\\\\]*)*)\"", // double quote string
          "|",
          "'(?:[^'\\\\]*(?:\\\\.[^'\\\\]*)*)'", // simple quote string
          "|",
          "(?<comment>", // "comment" named group
            "(?:/\\*[^]*?\\*/)", // block comment
            "|",
            "(?://[^]*?(?:(?<!\\\\)$))", // inline comment
          ")"
        ],
        "regexFlag": "gm",
        "regexLimit": 25000,
        "regexes": [
          {
            "index": "comment", // use "comment" named group
            "regex": [
              "\\b(?<todo>TODO)\\b", // "todo" named group
              "|",
              "\\b(?<critical>CRITICAL)\\b" // "critical" named group
            ],
            "regexFlag": "gmi", // case insensitive
            "regexLimit": 25000,
            "decorations": [
              {
                "index": "todo", // use "todo" named group
                "borderRadius": "4px",
                "fontWeight": "bold",
                "overviewRulerColor": "#FF9900FF",
                "overviewRulerLane": 4, // right position on ruler
                "light": {
                  "color": "#000000",
                  "backgroundColor": "#FF990050",
                  "border": "1px solid #FF990090"
                },
                "dark": {
                  "color": "#FFFFFF",
                  "backgroundColor": "#FF990090",
                  "border": "1px solid #FF990050"
                }
              },
              {
                "index": "critical", // use "critical" named group
                "borderRadius": "4px",
                "fontWeight": "bold",
                "overviewRulerColor": "#FF0000FF",
                "overviewRulerLane": 4, // right position on ruler
                "light": {
                  "color": "#000000",
                  "backgroundColor": "#FF000050",
                  "border": "1px solid #FF000090"
                },
                "dark": {
                  "color": "#FFFFFF",
                  "backgroundColor": "#FF990090",
                  "border": "1px solid #FF990050"
                }
              }
            ]
          }
        ]
      }
    ]
  }
]
```

<p align="center">
  <img src="images/settingRegexes.png" >
</p>