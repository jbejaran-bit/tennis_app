# Baseline · Racket Lab

Build, tune and compare tennis racket setups, then record how they feel on court. Baseline also includes a match log, training plans and a local video journal.

[Open the production demo](https://tennis-app-phi.vercel.app/dashboard), deployed from `main`. No account is needed; records stay in your browser.

The **Racket Lab screenshots** GitHub Actions run attaches a `racket-lab-screenshots` artifact with desktop and mobile PNGs from the production build.

## Features

- Estimate weight, balance and swingweight after adding mass, and solve for added mass that reaches a target weight and balance (plus swingweight, when the starting swingweight is known).
- Save and compare setups, review sourced pro references and log court tests against the exact configuration tested.
- Track matches and practice, plan training sessions and keep local video clips.
- Export or import JSON backups. Download video clips separately from the journal.

## How the racket estimates work

The calculation code is [`lib/baseline/racquet.ts`](lib/baseline/racquet.ts). Positions are centimetres from the butt cap and `L` is the racket length. Each addition is approximated as a point mass at a fixed position:

| Addition | Modeled position |
| --- | --- |
| Lead at 12 o'clock | `L − 0.6 cm` |
| Lead at 3 + 9 o'clock (combined mass) | `L − 14.5 cm` |
| Throat | `0.48 × L` |
| Butt cap | `2 cm` |
| Overgrips (5.5 g each, approximate) and grip replacement (net change) | `10 cm` |
| Strings (mass you enter; 16 g by default) | `L − 16 cm` |

- **Weight** is the starting weight plus the added mass, in grams.
- **Balance** is the mass-weighted average position, `(starting weight × starting balance + Σ added mass × position) ÷ total weight`, in centimetres from the butt. Head-light points are `(L ÷ 2 − balance) ÷ 0.3175` (one point is 1/8 inch).
- **Swingweight change** is `Σ added mass (kg) × (position − 10 cm)²`, in kg·cm² around the standard 10 cm axis. A total swingweight is shown only when you supply a starting swingweight measured in the same condition (strung or unstrung) as the starting weight and balance; otherwise it stays unknown rather than being guessed.
- Starter catalog values for the listed frames are unstrung estimates; model years and individual frames vary, so measured starting specs give better estimates.
- Court tests store a snapshot of the exact setup tested (specs, strings and tension) with your ratings and notes. Feedback is grouped by those exact inputs, so renaming a setup keeps its tests, while changing a specification, string or tension starts a separate configuration that needs its own test.

These are estimates, not measurements: strings and grips are distributed mass in reality, and twistweight, stiffness, power and comfort are not modeled.

## Run locally

Use Node.js 24 and npm. The app requires no account or environment variables.

```sh
npm ci
npm run dev
```

Open [localhost:3000](http://localhost:3000). To validate a change, run `npm test`, `npm run typecheck` and `npm run build`.

## Technology and data

Next.js App Router, React, TypeScript and CSS/Tailwind. Records stay in browser storage. Video clips use IndexedDB. See [architecture](ARCHITECTURE.md) for the data flow and [changelog](CHANGELOG.md) for release notes.

| Player | Report year | Source |
| --- | --- | --- |
| Carlos Alcaraz | 2025 | [Tennisnerd](https://www.tennisnerd.net/gear/racquets/pro-player-racquets/carlos-alcaraz-racquet/26903) |
| Roger Federer | 2018 | [Tennisnerd](https://www.tennisnerd.net/gear/racquets/pro-player-racquets/roger-federers-racquet-2/3065) |
| Novak Djokovic | 2022 | [Tennisnerd](https://www.tennisnerd.net/gear/racquets/pro-player-racquets/does-the-best-player-use-the-best-racquet/27743) |
| Rafael Nadal | 2026 | [Tennisnerd](https://www.tennisnerd.net/gear/racquets/pro-player-racquets/rafa-nadals-racquet-player-profile/66028) |
| Jannik Sinner | 2026 | [Tennisnerd](https://www.tennisnerd.net/gear/racquets/pro-player-racquets/jannik-sinners-racquet/23204) |
| Aryna Sabalenka | 2026 | [Tennisnerd](https://www.tennisnerd.net/gear/racquets/pro-player-racquets/aryna-sabalenkas-racquet/24697) |

The table uses report years. Playing seasons and specifications are not independently verified. Baseline has no affiliation with any brand. The [Tennis Warehouse University customization worksheet](https://twu.tennis-warehouse.com/learning_center/customizationReverse.php) describes the point mass approach used for customization estimates.

## Limitations

- Estimates depend on your starting measurements and where you place the added mass. Unknown starting swingweight stays unknown. Comparisons flag setups whose measurement conditions differ (one strung, one unstrung) instead of treating them as matched.
- Data stays in the current browser and site origin. Clearing site data removes it. Backups do not include video files or synchronize between devices.
- Setup links include the name and specs. Anyone with a link can read that information.
- Video playback and recording depend on browser support.

[MIT License](LICENSE)
