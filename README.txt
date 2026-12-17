ChessRange Research site
Static page (index.html) + data/*.json. No server code, no dependencies.
Data is built by ~/work/chessrange-videos/research/packaging/tools/site_build.py from the
research data in that repo, and pushed here by tools/weekly_run.sh every Monday.
Do not edit data/ by hand. Local preview: python3 -m http.server 8765, open localhost:8765.
This is Yoav's own research site. It is separate from Thomas's sites (outlier-research,
outlier-review) and never reads or writes them.
