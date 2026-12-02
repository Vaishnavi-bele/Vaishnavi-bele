# Vaishnavi Bele — GitHub Profile Setup

## Repository structure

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

## Why the Pac-Man image was broken

The README embeds SVG files from the `output` branch. Those files do not exist until the GitHub Actions workflow completes successfully for the first time. The broken-image icon is expected before that first successful run.

## Enable and run the workflow

1. Push `README.md` and `.github/workflows/pacman.yml` to the `main` branch.
2. Open the profile repository: `https://github.com/Vaishnavi-bele/Vaishnavi-bele`.
3. Go to **Settings → Actions → General**.
4. Under **Workflow permissions**, choose **Read and write permissions**, then save.
5. Open the **Actions** tab.
6. Select **Generate Pac-Man Contribution Graph**.
7. Click **Run workflow** and run it on `main`.
8. Wait for a green successful run. It creates or updates the `output` branch with:
   - `pacman-contribution-graph.svg`
   - `pacman-contribution-graph-dark.svg`
9. Refresh the GitHub profile README. If needed, hard-refresh with Ctrl+F5.

The workflow also regenerates daily and whenever code is pushed to `main`.

## Push from VS Code

```bash
git add README.md index.html SETUP.md assets/ .github/workflows/pacman.yml
git commit -m "Refresh AI ML profile and Pac-Man contribution animation"
git push origin main
```

The README displays the Pac-Man animation inline on GitHub. `index.html` remains the separate GitHub Pages portfolio with its playable Pac-Man maze game.


## Profile tech stack and stats

The README tech stack is based on the technologies named in the public project READMEs: Python, Pandas, NumPy, Matplotlib, Seaborn, SciPy, Scikit-learn, OpenCV, MediaPipe, FastAPI, Streamlit, Plotly, SQLite, HTML, CSS and JavaScript.

The profile snapshot currently shows 10 public repositories, 4 stars, 1 follower and 1 following. These badges are a snapshot and should be refreshed when the profile counts change. The GitHub Stats and Top Languages cards are live external cards.


## README content choices

The profile README intentionally omits the separate "Connect" section and excludes frontend technologies. The toolkit is limited to AI/ML, data analysis, computer vision and NLP tools/methods represented in the listed projects.
