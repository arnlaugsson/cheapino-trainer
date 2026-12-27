<div align="center">

<img src="docs/screenshot.png" alt="Cheapino Trainer: a split 36-key keyboard on screen with the first typing exercise below it" width="880">

# Cheapino Trainer

**Learn to type on a 36-key split keyboard, one stage at a time.**

Switching to a split keyboard is disorienting: column stagger, thumb keys and layers all
arrive at once. This trainer for the [Cheapino](https://github.com/tompi/cheapino) breaks
the learning curve into eight short stages.

![React](https://img.shields.io/badge/React-19-3fbf86?style=flat-square)
![TypeScript](https://img.shields.io/badge/TypeScript-5-6e8ff0?style=flat-square)
![Runs in the browser](https://img.shields.io/badge/runs%20in-the%20browser-6e8ff0?style=flat-square)
![No account needed](https://img.shields.io/badge/account-not%20needed-3fbf86?style=flat-square)

### [Start training →](https://arnlaugsson.github.io/cheapino-trainer/)

</div>

---

## The stages

| | Stage | What you practise |
| --- | --- | --- |
| 1 | **Home Position** | Finding your resting fingers on the split layout |
| 2 | **All Letters** | Full QWERTY on the base layer |
| 3 | **Modifiers** | Shift, capitals and CamelCase |
| 4 | **Numbers** | Digits, dates and addresses |
| 5 | **Symbols** | Brackets, operators and code snippets |
| 6 | **Navigation** | Arrow keys, Home, End, Page Up and Page Down |
| 7 | **Full Integration** | Prose, code and terminal commands across all layers |
| 8 | **Function Keys** | F1 to F12, on layouts with a function layer |

Each stage has an accuracy target, and most have a speed target too. Hit them and the next
stage unlocks. Your progress is saved in your browser.

## What's in it

- **An on-screen keyboard** with the Cheapino's column stagger, and a tab for each layer
- **Two layouts:** Peter Xjang's [36-key layout](https://peterxjang.com/blog/designing-a-36-key-custom-keyboard-layout.html)
  and the original Cheapino one. The exercises tell you which thumb key to hold for each.
- **Live feedback** on every character, with words per minute and accuracy
- **A falling-words game** for when you want a break from the exercises

## Match your keyboard

The trainer checks the characters your keyboard produces, so your keymap should match the
layout you pick. The Cheapino runs [QMK](https://qmk.fm/) firmware, and you can remap it
with [Vial](https://get.vial.today/) without reflashing:

1. Download Vial and plug in your Cheapino.
2. Set your keys to match one of the trainer's layouts.
3. Prefer your own layout? Add it to `src/data/layouts.ts`.

## Development

```sh
pnpm install
pnpm dev          # http://localhost:5173
pnpm test:run     # run the tests once
pnpm build        # production build
```

Built with React, TypeScript, Vite and Tailwind CSS. Every push to `main` deploys to
GitHub Pages.

## License

[MIT](LICENSE)
