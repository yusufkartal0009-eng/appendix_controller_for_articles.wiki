# Dashboard guide

The dashboard runs only on your own computer (`127.0.0.1`). A saved copy of its pages is at https://yusufkartal0009-eng.github.io/appendix_controller_for_articles/ (no search or sorting there).

| Step | What to do |
|---|---|
| Start | In the project folder run `python -m src.web --demo`. It builds the demo database and opens the page. |
| Find a paper | Type a word of the title or venue in the search box, pick a status, press Apply. Click a paper ID to open it. |
| Read the label | Verified, Partially Verified, Needs Review or Failed, with one line of reason. A grey score is a failed run: it is not a measure of reproducibility. |
| Open a paper | The score of each tier, why this label, the claimed and the measured value, the run log, and a download of the report (Markdown or PDF). |
| See the failures | The link Failure statistics at the top counts why runs failed: missing library, data, memory. |

Options: `--port 8191` changes the port; `--no-browser` does not open the page; `--demo` cannot be combined with `--db-url`.

The labels mean: **Needs Review** also covers a run that built cleanly but where no accepted claim was compared with a number of the run, so a person has to look at it.
