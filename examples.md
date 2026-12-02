# Examples

## Simple example

```jsonc
"highlight.regex.regexes": [
    {
        "name": "Simple example",
        "regexes": [
            {
                "regex": "simple (?<example>example) with (groups)",
                "regexFlag": "gmi",
                "regexLimit": 10000,
                "decorations": [
                    {
                        "index": "example",
                        "color": "#F0F"
                    },
                    {
                        "index": 2, // groups
                        "color": "#0FF"
                    }
                ]
            }
        ]
    }
]
```

<p align="center">
  <img src="images/simpleExample.png" >
</p>

## Simple example with hoverMessage

```jsonc
"highlight.regex.regexes": [
    {
        "name": "Simple hover message example",
        "regexes": [
            {
                "regex": "simple (?<example>example) with (?<groups>groups)",
                "regexFlag": "gmi",
                "regexLimit": 10000,
                "decorations": [
                    {
                        "index": "example",
                        "color": "#F0F",
                        "hoverMessage": [
                            "## Example\n",
                            "It's a example of hover ",
                            "with <span style=\"color:#F0F;\">**color**</span>"
                        ]
                    },
                    {
                        "index": "groups",
                        "color": "#0FF",
                        "hoverMessage": "Matched **$<groups>** after *$<example>* in \"$0\""
                    }
                ]
            }
        ]
    }
]
```

`hoverMessage` can use `$0..$n`, `$<name>` (capture groups) and `$$`; the matched text is escaped.

<p align="center">
  <img src="images/hoverMessage.png" >
</p>

## Example with problem

`message` can use `$0..$n`, `$<name>` (capture groups) and `$$`.

```jsonc
"highlight.regex.regexes": [
    {
        "name": "TODO/FIXME problems",
        "regexes": [
            {
                "regex": "\\b(?<tag>TODO|FIXME)\\b:?\\s*(?<text>.*)",
                "decorations": [
                    {
                        "index": "tag",
                        "color": "#FA0",
                        "problem": {
                            "message": "$<tag>: $<text>",
                            "severity": "warning",
                            "source": "todo",
                            "code": "T001",
                            "codeUrl": "https://example.com/todo"
                        }
                    }
                ]
            }
        ]
    }
]
```

<p align="center">
  <img src="images/problem.png" >
</p>

## Highlight extra space end fo line
```jsonc
"highlight.regex.regexes": [
    {
        "name": "Extra Space",
        "description": "Show the extra space(s) end of line",
        "regexes": [
            {
                "regex": "([ \t]+)$",
                "regexFlag": "gm",
                "regexLimit": 1000,
                "decorations": [
                    {
                        "index": 1,
                        "overviewRulerColor": "#FF0000AA",
                        "overviewRulerLane": 4,
                        "borderRadius": "4px",
                        "light": {
                            "backgroundColor": "#FF000090",
                            "border": "1px solid #FF000060"
                        },
                        "dark": {
                            "backgroundColor": "#FF000060",
                            "border": "1px solid #FF000090"
                        }
                    }
                ]
            }
        ]
    }
]
```

<p align="center">
  <img src="images/extraSpace.png" >
</p>

## Highlight member variables in cpp and keyword this
```jsonc
"highlight.regex.regexes": [
    {
        "name": "Member variable (c,cpp)",
        "description": "Show member variable for c or cpp language",
        "languageIds": [ "c", "cpp" ],
        "regexes": [
            {
                "regex": [
                    "(?:",
                        "'(?:[^'\\\\]*(?:\\\\.[^'\\\\]*)*)'",
                        "|",
                        "\"(?:[^\"\\\\]*(?:\\\\.[^\"\\\\]*)*)\"",
                        "|",
                        "\\/\\*[^]*?\\*\\/",
                        "|",
                        "//[^]*?(?:(?<!\\\\)$)",
                        "|",
                        "#[^]*?(?:(?<!\\\\)$)",
                    ")",
                    "|",
                    "(?<var>\\b\\w+_(?<!__+)\\b)",
                    "|",
                    "\\b(?!__)(?<oldvar>_\\w+(?:_)?)\\b",
                    "|",
                    "(?<this>\\bthis\\b)"
                ], // not in string or comment or define
                "regexFlag": "gm",
                "regexLimit": 10000,
                "decorations": [
                    {
                        "index": "var", // \w+_
                        "fontWeight": "bold; text-shadow: 0px 0px 10px", // custom css
                        "fontStyle": "italic"
                    },
                    {
                        "index": "oldvar",
                        "overviewRulerColor": "#FF80FFFF",
                        "overviewRulerLane": 4,
                        "textDecoration": "underline wavy #FF80FF",
                        "hoverMessage": "Old syntax"
                    },
                    {
                        "index": "this", // this
                        "fontWeight": "bold",
                        "fontStyle": "italic"
                    }
                ]
            }
        ]
    }
]
```

<p align="center">
  <img src="images/memberVariableThis.png" >
</p>

## Todo and Critical for python
```jsonc
"highlight.regex.regexes": [
    {
        "languageIds": [ "python" ],
        "regexes": [
            {
                "regex": "(\"\"\"[^]*?\"\"\")|(#[^]*?(?:(?<!\\\\)$))",
                "regexFlag": "gm",
                "regexes": [
                    {
                        "index": 0,
                        "regex": "(\\bTODO\\b)|(\\bCRITICAL\\b)",
                        "regexFlag": "gmi",
                        "decorations": [
                            {
                                "index": 1,
                                "borderRadius": "4px",
                                "fontWeight": "bold",
                                "overviewRulerColor": "#FF9900FF",
                                "overviewRulerLane": 4,
                                "light": {
                                    "color": "#000000",
                                    "backgroundColor": "#FF990050",
                                    "border": "1px solid #FF990090",
                                },
                                "dark": {
                                    "color": "#FFFFFF",
                                    "backgroundColor": "#FF990090",
                                    "border": "1px solid #FF990050",
                                }
                            },
                            {
                                "index": 2,
                                "borderRadius": "4px",
                                "fontWeight": "bold",
                                "overviewRulerColor": "#FF0000FF",
                                "overviewRulerLane": 4,
                                "light": {
                                    "color": "#000000",
                                    "backgroundColor": "#FF000050",
                                    "border": "1px solid #FF000090",
                                },
                                "dark": {
                                    "color": "#FFFFFF",
                                    "backgroundColor": "#FF000090",
                                    "border": "1px solid #FF000050",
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
  <img src="images/pythonTodoCritical.png" >
</p>

## CMake variable in string
```jsonc
"highlight.regex.regexes": [
    {
        "languageIds": ["cmake"],
        "regexes": [
            {
                "regex": [
                    "(?:",
                        "#\\[\\[[^]*?\\]\\]",
                        "|",
                        "#[^]*?(?:(?<!\\\\)$))",
                        "|",
                        "(?<string>\"[^]*?(?:(?<!\\\\))\"",
                    ")"
                ],
                "regexFlag": "gm",
                "regexes": [
                    {
                        "index": "string",
                        "regex": "[\\$](?:ENV)?[{]\\w+[}]",
                        "decorations": [
                            {
                                "color": "#569CD6"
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
  <img src="images/cmakeStringVariable.png" >
</p>

## Easy read big number
```jsonc
"highlight.regex.regexes": [
    {
        "regexes": [
            {
                "regex": "(?:[#][0-9a-zA-Z]*|((?<![.,][0-9]*)[0-9]{4,}))",
                "regexes": [
                    {
                        "index": 1,
                        "regex": "^\\d?\\d?(\\d{3})?(\\d{3})?(\\d{3})?(\\d{3})?(\\d{3})?$",
                        "regexFlag": "g",
                        "decorations": [
                            {
                                "index": 1,
                                "before": {
                                    "contentText": ".",
                                    "margin": "0px; font-size: 3px"
                                }
                            },
                            {
                                "index": 2,
                                "before": {
                                    "contentText": ".",
                                    "margin": "0px; font-size: 3px"
                                }
                            },
                            {
                                "index": 3,
                                "before": {
                                    "contentText": ".",
                                    "margin": "0px; font-size: 3px"
                                }
                            },
                            {
                                "index": 4,
                                "before": {
                                    "contentText": ".",
                                    "margin": "0px; font-size: 3px"
                                }
                            },
                            {
                                "index": 5,
                                "before": {
                                    "contentText": ".",
                                    "margin": "0px; font-size: 3px"
                                }
                            }
                        ]
                    }
                ]
            },
            {
                "regex": "(?:[#][0-9a-zA-Z.]*|((?:(?<![.])[.,])[0-9]{4,}))",
                "regexes": [
                    {
                        "index": 1,
                        "regex": "^[.,](\\d{3})?(\\d{3})?(\\d{3})?(\\d{3})?(\\d{3})?\\d?\\d?$",
                        "regexFlag": "g",
                        "decorations": [
                            {
                                "index": 1,
                                "after": {
                                    "contentText": ".",
                                    "margin": "0px; font-size: 3px"
                                }
                            },
                            {
                                "index": 2,
                                "after": {
                                    "contentText": ".",
                                    "margin": "0px; font-size: 3px"
                                }
                            },
                            {
                                "index": 3,
                                "after": {
                                    "contentText": ".",
                                    "margin": "0px; font-size: 3px"
                                }
                            },
                            {
                                "index": 4,
                                "after": {
                                    "contentText": ".",
                                    "margin": "0px; font-size: 3px"
                                }
                            },
                            {
                                "index": 5,
                                "after": {
                                    "contentText": ".",
                                    "margin": "0px; font-size: 3px"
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
  <img src="images/bigNumber.png" >
</p>

## Code block
```jsonc
"highlight.regex.regexes": [
    {
        "languageIds": [
            "cpp"
        ],
        "regexes": [
            {
                "regex": "/\\* start user code \\*/[^]*?(?:/\\* end user code \\*/)",
                "decorations": [
                    {
                        "backgroundColor": "#FFFFFF10",
                        "overviewRulerColor": "#FFFFFF50",
                        "overviewRulerLane": 4,
                        "isWholeLine": true
                    }
                ]
            }
        ]
    }
]
```

<p align="center">
  <img src="images/codeBlock.png" >
</p>
