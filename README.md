# Interactive Finance Practice

Learn how financial statements fit together by assembling them yourself. Choose an exercise, drag an item into place, and use the feedback to work through the statement or ratio.

**[Try the live app](https://hakin2.github.io/EducationTool/)**

<p align="center">
  <a href="https://hakin2.github.io/EducationTool/"><img src="src/assets/finance-drag-drop-hero.png" alt="Financial statement cards being arranged in a drag-and-drop exercise" width="400"></a>
</p>

| Exercise | What you practice |
| --- | --- |
| [Income statement](https://hakin2.github.io/EducationTool/#/income-statement) | Arrange income statement items and values in sequence. |
| [Balance sheet](https://hakin2.github.io/EducationTool/#/balance-sheet) | Place items into the appropriate balance sheet sections. |
| [Profitability ratios](https://hakin2.github.io/EducationTool/#/profitability-ratios) | Choose the numerator and denominator from financial statement values. |

## How it works

The React interface uses dnd-kit for drag-and-drop input. The app checks each placement against the exercise data and updates feedback as the learner works. The exercises share financial data and use separate components for the statement and ratio activities. [Interaction logic](src/App.jsx) · [Exercise components](src/components) · [Exercise data](src/data)

## Run locally

With Node.js and npm installed, run these commands from the repository root.

```sh
npm ci
npm run dev
```

Open the local URL printed by Vite. Use `npm run lint` for the lint check, `npm run build` for the production build, and `npm run preview` to preview that build locally.
