# D2 Project

A Halloween themed drawing program with undo and redo. Allows for custom pens (adjusting thickness and color) and includes Halloween stickers.

## How to Use

Use the thinner and thicker buttons to change your brush size. The undo and redo buttons will undo or redo your changes as far back as you want. However, the clear button not only clears your canvas but your drawing history. The black bar below the thinner button is a color picker which allows you to change your brush to be any color you want. Above the canvas are sticker brushes that allow you to paint with halloween themed emojis. Finally, the export button exports a higher resolution version of your drawing with a blank background.

[Try it here](https://rbutts06.github.io/Demo2/)

## How to run:

Clone the respository to your computer
Install Deno and run these commands in project directory:

```bash
deno task setup
deno task dev
```

The app should open in a tab on your default browser. If not, copy the ip given in console into a new tab.
Subsequent runs only require

```bash
deno task dev
```

## Adding a New Tool

New tools in this program must be a pen or sticker type. Pen tools can be any size and color while sticker tools can only be emojis.

In src/main.ts you can add a new pen tool button with your presets by making the button set tool.strokeSize and tool.color to your desired values. Sticker tools are even easier. Also in src/main.ts you can add an emoji to the stickers array and everything else will be automatically taken care of.

## Credits

Ray Butts and Jade Gardner

Recieved help from Adam Smith (amsmith@ucsc.edu) in office hours and based design of his "Quaint Paint" repo (https://github.com/rndmcnlly/cmpm-121-f25-quaint-paint). Discussed color picker code with Dylan Mcdermott (dpmcderm@ucsc.edu) and Anna Zhang (azhan134@ucsc.edu).

Tooling adapted from the [CMPM 121 Fall 2026 D1 starter](https://github.com/ucsc-cmpm-121-f26/d1-starter/tree/d949e744b0f9fb7c133a5316f86f2b7fe54529ad), derived from the [S01 starter](https://github.com/ucsc-cmpm-121-f26/s01-starter/tree/8974888efb6537be82e8eb069db139ea885039da). Those repositories have no explicit repository license; no new license is assigned to that material. The D2 scaffold was authored with OpenCode/OpenAI GPT-6.1 Sol assistance. Dependencies retain their respective licenses.
