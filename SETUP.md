# Vaishnavi's GitHub Profile — Pac-Man Contribution Animation

## Files to keep in the profile repository

```text
Vaishnavi-bele/
├── README.md
├── index.html
├── SETUP.md
├── assets/
│   └── vaishnavi-arcade-animated.gif
└── .github/
    └── workflows/
        └── pacman.yml
```

## What the Pac-Man section does

The profile README embeds an animated SVG of Pac-Man moving across your GitHub contribution calendar. It is an animation, not a playable game. GitHub Actions generates the SVG from your contribution data and publishes it to the `output` branch.

## One-time GitHub setup

1. Upload the updated `README.md` and the `.github/workflows/pacman.yml` file to the `main` branch.
2. Open the repository's **Settings → Actions → General**.
3. Under **Workflow permissions**, select **Read and write permissions**, then save.
4. Open the **Actions** tab.
5. Select **Generate Pac-Man Contribution Graph** and click **Run workflow**.
6. Wait for the workflow to finish successfully. It creates/updates the `output` branch with the Pac-Man SVG.
7. Refresh your GitHub profile README.

The workflow also runs daily and after pushes to `main`.

## Push from VS Code

```bash
git add README.md .github/workflows/pacman.yml
git commit -m "Add animated Pac-Man contribution graph"
git push origin main
```

The existing `index.html` portfolio and animated room GIF are retained. The contribution animation appears directly in the GitHub profile README.
