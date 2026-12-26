# ECE 564 paper template (Winter 2027)

Your paper for ECE 564 lives in a private GitHub repository that you create from this template. You write it on your own computer or in the browser, and every push builds the PDF for you. I grade what is in your repository at each deadline.

## Set up your repository (W1)

1. Click **Use this template**, then **Create a new repository**. Name it `ece564-paper-<lastname>` (for example `ece564-paper-hawkins`), and choose **Private**.
2. In the new repository, go to **Settings, Collaborators**, and add `christofteuscher` and your research advisor.
3. Paste the repository URL into your W1 submission on Canvas.

## Write

You have two ways to work, and you can switch between them.

**In the browser (nothing to install).** Click **Code, Codespaces, Create codespace on main**. After a few minutes you get VS Code in the browser with LaTeX installed. Open `main.tex`; the paper compiles every time you save, and the PDF opens in a tab. Stop the codespace when you are done (it stops by itself after 30 minutes idle). The free hours GitHub gives students are far more than a paper needs.

**On your computer.** Install a LaTeX distribution (TeX Live, or MacTeX on a Mac) and an editor such as VS Code with LaTeX Workshop, or TeXstudio. Clone the repository, and compile with `latexmk -pdf main.tex`.

## Save your work: commit and push

A commit is a saved version with a short message; a push sends it to GitHub. Commit whenever you finish a piece of work, with a message that says what changed ("W4: methods draft from my bullets", "W5: results table updated"). Push at least before every deadline. In VS Code, both are in the Source Control panel: type the message, click **Commit**, then **Sync Changes**.

Your commit history is part of your process evidence, so commit often. Do not rewrite history (no force pushes).

## The PDF

Every push to `main` builds the paper on GitHub. The latest PDF is on the `pdf` branch, at `https://github.com/<you>/ece564-paper-<lastname>/blob/pdf/main.pdf`; send that link to your advisor. A green check next to a commit means it compiled; a red X means it did not, and the build log (click the X) says why.

## Tracked edits

Before you edit an AI draft, save it unchanged as `sections/NAME_ai_v0.tex` and commit it. If you draft without AI, save your own first draft as `sections/NAME_v0.tex`. Every compile compares the saved draft with `sections/NAME.tex`, and `\trackededits{NAME_ai_v0}` (or `\trackededits{NAME_v0}`) prints the comparison in the Tracked Edits appendix.

## References

Export the Zotero collection for this paper with Better BibTeX as `references.bib` in this repository. On your own computer, choose **Keep updated** and export straight into your clone, so the file follows your library; in a codespace, upload the exported file (drag it into the file list) whenever the collection changes. Commit it like any other file.

## Who can see your paper

Your repository is private: only you, your advisor, and I can see it. GitHub states that it does not use the content of private repositories to train AI models. Copilot is different: if you use Copilot, GitHub uses your prompts and its suggestions, which can contain your text, for training by default on personal accounts. If you use Copilot on your paper, turn this off in your GitHub settings ("Allow GitHub to use my data for AI model training"). The same rule applies as for any AI tool: check its data settings before you give it unpublished work. If you would rather not keep unpublished text on GitHub between deadlines, write on your own computer and push before each deadline.

## What not to put here

Nothing export-controlled, nothing under an NDA, and no data you are not allowed to share with your advisor and me. Keep large data sets and code in your research repository and link to them.

The Recipe and My bullets boxes in the section files are adapted, with permission, from John Lipor's research paper template (Portland State University).
