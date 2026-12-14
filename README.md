# StackOverflow as a Classroom: a #recursion Knowledge Network

COSC 329 term project (1-person option)  
Munkh-Orgil Tserendorj /75906057/


I downloaded about 1,500 questions tagged `recursion` from the Stack Exchange API, built a network of who answers whom, measured the users with degree centrality and HITS, and labelled every question with a Bloom's taxonomy level.

## How to run

The notebook uses the CSV files in `data/`, which give the exact numbers in the report. In Colab, upload the `data` folder first. Without it, the notebook downloads fresh data from the API (about 45 requests), and the numbers will be slightly different. The notebook is saved with its outputs, so you can also just read it on GitHub.

Open `analysis.ipynb` in Jupyter or Google Colab (I found easier) and choose **Run all**. It needs `pandas networkx matplotlib requests beautifulsoup4` (all already installed in Colab; otherwise `pip install -r requirements.txt`).


## Files

| File | What it is |
|---|---|
| `analysis.ipynb` | The whole project: download, network, scores, Bloom's labels, graphs and tests |
| `project_report.pdf` | Project report |
| `data/recursion_questions.csv` | 1,469 questions (asker, title, text, tags, date) |
| `data/recursion_answers.csv` | 3,731 answers (answerer, question, score, accepted) |
| `data/hand_labels.csv` | 30 random questions I labelled by hand, used to test the classifier |
| `results/` | The four figures and the network scores table (`metrics.csv`) |

## Status

All parts of the assignment are done: CSV data from the API, the answerer → asker network with node size and edge width, a 19-user view, in/out-degree centrality, hub and authority values, a Bloom's level for every question, and one network per Bloom's level. After the video I added HITS per group (to fix the bug), the accuracy check of the classifier, and a before/after ChatGPT comparison.

## Tests

Section 8 of the notebook. It checks one example question per Bloom's level, verb forms, code removal, edge direction and weights on a small hand-made network, and HITS on a two-group network. The classifier must also beat always guessing the most common level on the 30 hand labels: it scores 67% against 37%. All tests pass.

## Known bugs and limitations

- Debugging questions without an error word are often labelled Applying.
- HITS on the whole 19-user network gives one of its two groups all zeros. The notebook keeps that result and adds HITS per group, which fixes it.
- The `recursion` tag includes some questions that are not about learning recursion (for example SQL recursive queries).
