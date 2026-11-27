---
excalidraw-plugin: parsed
tags: ["excalidraw", "ecsi", "operators", "ox", "pmx", "gp"]
---
==⚠ Switch to EXCALIDRAW VIEW in the MORE OPTIONS menu of this document. ⚠==

# Excalidraw Data

## Text Elements
Permutation (OX / PMX) & GP Parse Tree Operators ^txt_968868

Order Crossover (OX)
P1: [1 2 | 3 4 5 | 6 7]
P2: [4 7 | 2 1 6 | 5 3]
Offspring: [7 2 | 3 4 5 | 1 6] ^txt_391146

PMX Mapping
Resolve duplicates in cut [3 4 5]
via P1 <-> P2 mapping pairs:
3<->2, 4<->1, 5<->6 ^txt_922187

GP Parse Tree Subtree Crossover

Parent 1: (+ x (* y 2))
Parent 2: (- (sin x) 1)

Swap selected subtrees ->
Valid new program trees! ^txt_154331

%%
## Drawing
```json
{
  "type": "excalidraw",
  "version": 2,
  "source": "https://excalidraw.com",
  "elements": [
    {
      "id": "txt_968868",
      "type": "text",
      "x": 130,
      "y": 15,
      "width": 556.8,
      "height": 25.0,
      "angle": 0,
      "strokeColor": "#1971c2",
      "backgroundColor": "transparent",
      "fillStyle": "solid",
      "strokeWidth": 1,
      "strokeStyle": "solid",
      "roughness": 1,
      "opacity": 100,
      "groupIds": [],
      "roundness": null,
      "seed": 8572,
      "version": 1,
      "versionNonce": 1,
      "isDeleted": false,
      "boundElements": null,
      "updated": 1,
      "link": null,
      "locked": false,
      "text": "Permutation (OX / PMX) & GP Parse Tree Operators",
      "fontSize": 20,
      "fontFamily": 1,
      "textAlign": "left",
      "verticalAlign": "top",
      "containerId": null,
      "originalText": "Permutation (OX / PMX) & GP Parse Tree Operators"
    },
    {
      "id": "rect_204423",
      "type": "rectangle",
      "x": 40,
      "y": 70,
      "width": 340,
      "height": 140,
      "angle": 0,
      "strokeColor": "#1971c2",
      "backgroundColor": "#e7f5ff",
      "fillStyle": "solid",
      "strokeWidth": 2,
      "strokeStyle": "solid",
      "roughness": 1,
      "opacity": 100,
      "groupIds": [],
      "roundness": {
        "type": 3
      },
      "seed": 68534,
      "version": 1,
      "versionNonce": 1,
      "isDeleted": false,
      "boundElements": [
        {
          "id": "txt_391146",
          "type": "text"
        }
      ],
      "updated": 1,
      "link": null,
      "locked": false
    },
    {
      "id": "txt_391146",
      "type": "text",
      "x": 94.49999999999999,
      "y": 105.0,
      "width": 231.00000000000003,
      "height": 70.0,
      "angle": 0,
      "strokeColor": "#1e1e1e",
      "backgroundColor": "transparent",
      "fillStyle": "solid",
      "strokeWidth": 1,
      "strokeStyle": "solid",
      "roughness": 1,
      "opacity": 100,
      "groupIds": [],
      "roundness": null,
      "seed": 79586,
      "version": 1,
      "versionNonce": 1,
      "isDeleted": false,
      "boundElements": null,
      "updated": 1,
      "link": null,
      "locked": false,
      "text": "Order Crossover (OX)\nP1: [1 2 | 3 4 5 | 6 7]\nP2: [4 7 | 2 1 6 | 5 3]\nOffspring: [7 2 | 3 4 5 | 1 6]",
      "fontSize": 14,
      "fontFamily": 1,
      "textAlign": "center",
      "verticalAlign": "middle",
      "containerId": "rect_204423",
      "originalText": "Order Crossover (OX)\nP1: [1 2 | 3 4 5 | 6 7]\nP2: [4 7 | 2 1 6 | 5 3]\nOffspring: [7 2 | 3 4 5 | 1 6]"
    },
    {
      "id": "rect_897932",
      "type": "rectangle",
      "x": 40,
      "y": 230,
      "width": 340,
      "height": 130,
      "angle": 0,
      "strokeColor": "#f08c00",
      "backgroundColor": "#fff9db",
      "fillStyle": "solid",
      "strokeWidth": 2,
      "strokeStyle": "solid",
      "roughness": 1,
      "opacity": 100,
      "groupIds": [],
      "roundness": {
        "type": 3
      },
      "seed": 56415,
      "version": 1,
      "versionNonce": 1,
      "isDeleted": false,
      "boundElements": [
        {
          "id": "txt_922187",
          "type": "text"
        }
      ],
      "updated": 1,
      "link": null,
      "locked": false
    },
    {
      "id": "txt_922187",
      "type": "text",
      "x": 82.94999999999999,
      "y": 260.0,
      "width": 254.10000000000002,
      "height": 70.0,
      "angle": 0,
      "strokeColor": "#1e1e1e",
      "backgroundColor": "transparent",
      "fillStyle": "solid",
      "strokeWidth": 1,
      "strokeStyle": "solid",
      "roughness": 1,
      "opacity": 100,
      "groupIds": [],
      "roundness": null,
      "seed": 50064,
      "version": 1,
      "versionNonce": 1,
      "isDeleted": false,
      "boundElements": null,
      "updated": 1,
      "link": null,
      "locked": false,
      "text": "PMX Mapping\nResolve duplicates in cut [3 4 5]\nvia P1 <-> P2 mapping pairs:\n3<->2, 4<->1, 5<->6",
      "fontSize": 14,
      "fontFamily": 1,
      "textAlign": "center",
      "verticalAlign": "middle",
      "containerId": "rect_897932",
      "originalText": "PMX Mapping\nResolve duplicates in cut [3 4 5]\nvia P1 <-> P2 mapping pairs:\n3<->2, 4<->1, 5<->6"
    },
    {
      "id": "rect_900906",
      "type": "rectangle",
      "x": 430,
      "y": 70,
      "width": 330,
      "height": 290,
      "angle": 0,
      "strokeColor": "#2f9e44",
      "backgroundColor": "#ebfbee",
      "fillStyle": "solid",
      "strokeWidth": 2,
      "strokeStyle": "solid",
      "roughness": 1,
      "opacity": 100,
      "groupIds": [],
      "roundness": {
        "type": 3
      },
      "seed": 3574,
      "version": 1,
      "versionNonce": 1,
      "isDeleted": false,
      "boundElements": [
        {
          "id": "txt_154331",
          "type": "text"
        }
      ],
      "updated": 1,
      "link": null,
      "locked": false
    },
    {
      "id": "txt_154331",
      "type": "text",
      "x": 475.65,
      "y": 153.75,
      "width": 238.70000000000005,
      "height": 122.5,
      "angle": 0,
      "strokeColor": "#1e1e1e",
      "backgroundColor": "transparent",
      "fillStyle": "solid",
      "strokeWidth": 1,
      "strokeStyle": "solid",
      "roughness": 1,
      "opacity": 100,
      "groupIds": [],
      "roundness": null,
      "seed": 27901,
      "version": 1,
      "versionNonce": 1,
      "isDeleted": false,
      "boundElements": null,
      "updated": 1,
      "link": null,
      "locked": false,
      "text": "GP Parse Tree Subtree Crossover\n\nParent 1: (+ x (* y 2))\nParent 2: (- (sin x) 1)\n\nSwap selected subtrees ->\nValid new program trees!",
      "fontSize": 14,
      "fontFamily": 1,
      "textAlign": "center",
      "verticalAlign": "middle",
      "containerId": "rect_900906",
      "originalText": "GP Parse Tree Subtree Crossover\n\nParent 1: (+ x (* y 2))\nParent 2: (- (sin x) 1)\n\nSwap selected subtrees ->\nValid new program trees!"
    }
  ],
  "appState": {
    "gridSize": null,
    "viewBackgroundColor": "#ffffff"
  },
  "files": {}
}
```
%%
