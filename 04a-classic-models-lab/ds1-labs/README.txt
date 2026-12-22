DS1 lab: 04a-classic-models

First time on this laptop? Follow the Laptop setup page on the course site first.

1. Open a terminal in this folder (Windows: Git Bash):   cd ds1-labs/04a-classic-models/code
2. Create and turn on a virtual environment:
     python -m venv .venv
     source .venv/bin/activate        (Windows, Git Bash: source .venv/Scripts/activate)
3. Install what the lab needs:   pip install -r requirements.txt
4. Run the core tests:   python -m pytest test_lab.py -k core
     The list 'Not written yet' is your to-do list. Open lab.py and follow the steps at its top.
5. Save your work with Git, not the browser upload. Keep ONE course repository (for example ds1-labs) shared
     with the instructor account aothman-lab, and copy this whole ds1-labs folder into it as it is, so the
     repository has one folder per lab (01-.../code, 04a-classic-models/code, ...) and one per assignment.
     Start the lab on its own branch:   git switch main && git pull && git switch -c lab-04a
     At each COMMIT HERE in lab.py:     git add . && git commit -m "04a: <function> passes its test"
     At PUSH HERE, and before you leave: git push -u origin lab-04a   (later: git push)
     When the lab works:                open a pull request lab-04a -> main, merge it, then git switch main && git pull
     Run git from the lab's code folder so git add . stages only this lab. The .gitignore here keeps caches
     and the virtual environment out of the repository.
6. AI rule: AI may explain an error or an idea. The core functions and the EXPLAIN answers are yours.
     If you used AI, add one line per use to AI_USE.md (what you asked, what you kept). Honest use is fine;
     your instructor may ask you to explain any line you submit.
