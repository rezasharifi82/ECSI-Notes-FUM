---
excalidraw-plugin: parsed
tags: ["excalidraw", "ecsi", "case-studies"]
---
==⚠ Switch to EXCALIDRAW VIEW in the MORE OPTIONS menu of this document. ⚠==

# Excalidraw Data

## Text Elements
Real-World EA Modeling: Three Industrial Case Studies ^txt_465706

1. Freight Train Loading

Genes: x(t,i) binary
+ Y(j,t) wagon index

Goal: Min Rent +
Switching Cost
s.t. Capacity C_i ^txt_530840

2. 2D Leather Cutting

Genes: [x_i, y_i, theta_i]
continuous positions

Goal: Max count &
Min bounding box
s.t. Zero overlap ^txt_386112

3. Workshop Scheduling

Genes: Machine IDs
for N parts

Goal: Min Energy Cost
& Min Makespan
(Multi-Objective) ^txt_591785

%%
## Drawing
```json
{
  "type": "excalidraw",
  "version": 2,
  "source": "https://excalidraw.com",
  "elements": [
    {
      "id": "txt_465706",
      "type": "text",
      "x": 150,
      "y": 15,
      "width": 614.8,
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
      "seed": 54219,
      "version": 1,
      "versionNonce": 1,
      "isDeleted": false,
      "boundElements": null,
      "updated": 1,
      "link": null,
      "locked": false,
      "text": "Real-World EA Modeling: Three Industrial Case Studies",
      "fontSize": 20,
      "fontFamily": 1,
      "textAlign": "left",
      "verticalAlign": "top",
      "containerId": null,
      "originalText": "Real-World EA Modeling: Three Industrial Case Studies"
    },
    {
      "id": "rect_870768",
      "type": "rectangle",
      "x": 40,
      "y": 80,
      "width": 220,
      "height": 240,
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
      "seed": 63105,
      "version": 1,
      "versionNonce": 1,
      "isDeleted": false,
      "boundElements": [
        {
          "id": "txt_530840",
          "type": "text"
        }
      ],
      "updated": 1,
      "link": null,
      "locked": false
    },
    {
      "id": "txt_530840",
      "type": "text",
      "x": 64.19999999999999,
      "y": 135.0,
      "width": 171.60000000000002,
      "height": 130.0,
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
      "seed": 50964,
      "version": 1,
      "versionNonce": 1,
      "isDeleted": false,
      "boundElements": null,
      "updated": 1,
      "link": null,
      "locked": false,
      "text": "1. Freight Train Loading\n\nGenes: x(t,i) binary\n+ Y(j,t) wagon index\n\nGoal: Min Rent +\nSwitching Cost\ns.t. Capacity C_i",
      "fontSize": 13,
      "fontFamily": 1,
      "textAlign": "center",
      "verticalAlign": "middle",
      "containerId": "rect_870768",
      "originalText": "1. Freight Train Loading\n\nGenes: x(t,i) binary\n+ Y(j,t) wagon index\n\nGoal: Min Rent +\nSwitching Cost\ns.t. Capacity C_i"
    },
    {
      "id": "rect_606901",
      "type": "rectangle",
      "x": 280,
      "y": 80,
      "width": 220,
      "height": 240,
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
      "seed": 64086,
      "version": 1,
      "versionNonce": 1,
      "isDeleted": false,
      "boundElements": [
        {
          "id": "txt_386112",
          "type": "text"
        }
      ],
      "updated": 1,
      "link": null,
      "locked": false
    },
    {
      "id": "txt_386112",
      "type": "text",
      "x": 297.05,
      "y": 135.0,
      "width": 185.9,
      "height": 130.0,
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
      "seed": 81327,
      "version": 1,
      "versionNonce": 1,
      "isDeleted": false,
      "boundElements": null,
      "updated": 1,
      "link": null,
      "locked": false,
      "text": "2. 2D Leather Cutting\n\nGenes: [x_i, y_i, theta_i]\ncontinuous positions\n\nGoal: Max count &\nMin bounding box\ns.t. Zero overlap",
      "fontSize": 13,
      "fontFamily": 1,
      "textAlign": "center",
      "verticalAlign": "middle",
      "containerId": "rect_606901",
      "originalText": "2. 2D Leather Cutting\n\nGenes: [x_i, y_i, theta_i]\ncontinuous positions\n\nGoal: Max count &\nMin bounding box\ns.t. Zero overlap"
    },
    {
      "id": "rect_417872",
      "type": "rectangle",
      "x": 520,
      "y": 80,
      "width": 220,
      "height": 240,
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
      "seed": 44358,
      "version": 1,
      "versionNonce": 1,
      "isDeleted": false,
      "boundElements": [
        {
          "id": "txt_591785",
          "type": "text"
        }
      ],
      "updated": 1,
      "link": null,
      "locked": false
    },
    {
      "id": "txt_591785",
      "type": "text",
      "x": 551.35,
      "y": 135.0,
      "width": 157.3,
      "height": 130.0,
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
      "seed": 52784,
      "version": 1,
      "versionNonce": 1,
      "isDeleted": false,
      "boundElements": null,
      "updated": 1,
      "link": null,
      "locked": false,
      "text": "3. Workshop Scheduling\n\nGenes: Machine IDs\nfor N parts\n\nGoal: Min Energy Cost\n& Min Makespan\n(Multi-Objective)",
      "fontSize": 13,
      "fontFamily": 1,
      "textAlign": "center",
      "verticalAlign": "middle",
      "containerId": "rect_417872",
      "originalText": "3. Workshop Scheduling\n\nGenes: Machine IDs\nfor N parts\n\nGoal: Min Energy Cost\n& Min Makespan\n(Multi-Objective)"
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
