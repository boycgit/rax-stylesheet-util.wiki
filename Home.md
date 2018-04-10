
## 首先解析 css

```js
 css.parse('body { font-size: 16px; }'); 
/** 以下是解析出来的结果
 {
        "type": "stylesheet",
        "stylesheet": {
            "rules": [
                {
                    "type": "rule",
                    "selectors": [
                        "body"
                    ],
                    "declarations": [
                        {
                            "type": "declaration",
                            "property": "font-size",
                            "value": "16px",
                            "position": {
                                "start": {
                                    "line": 1,
                                    "column": 8
                                },
                                "end": {
                                    "line": 1,
                                    "column": 23
                                }
                            }
                        }
                    ],
                    "position": {
                        "start": {
                            "line": 1,
                            "column": 1
                        },
                        "end": {
                            "line": 1,
                            "column": 26
                        }
                    }
                }
            ],
            "parsingErrors": []
        }
    }
**/
```
