# Week 5 Day 5: Give Hermes Agent a Memory of You

Yesterday Hermes knew nothing about me. Today I taught it who I am with a small text file called `USER.md`.

**My setup:** Hermes v0.23.6 on my Hostinger VPS (Ubuntu), free Nous tier.

## Result

| | My question | Hermes' answer |
|---|---|---|
| **Before** | Who am I? | It said it did not know who I am |
| **After** | Who am I? | "You're Dev, a student learning Generative AI." |

## Steps (do them in this order)

### 1. Ask BEFORE and take a screenshot
```bash
hermes
```
Ask `Introduce yourself in 3 lines.` and `Who am I?`. Screenshot both. Exit.

### 2. Write USER.md in the right place
This is the part that surprised me. In my version (v0.23.6) a file at `~/.hermes/USER.md` was **not** read. It worked when the file was inside the **`memories`** folder:
```bash
mkdir -p ~/.hermes/memories
nano ~/.hermes/memories/USER.md
```
Put in a few short lines:
```
Name: Dev
Role: Student learning Generative AI
Answer style: Answer in short bullet points. No preamble.
```
Save with `Ctrl+O`, `Enter`, then `Ctrl+X`.

> If your Hermes does not pick up `~/.hermes/USER.md`, copy the file into `~/.hermes/memories/` like I did:
> `cp ~/.hermes/USER.md ~/.hermes/memories/USER.md`

### 3. Restart Hermes fully
The file is read when Hermes **starts**, so an already-open session will not see it. Exit and run `hermes` again.

### 4. Ask AFTER and take a screenshot
```
Who am I?
```
Hermes answered: **"You're Dev, a student learning Generative AI."**
If the answer is still generic, check the file location with `cat ~/.hermes/memories/USER.md` and make sure you restarted.

## What to submit
- Screenshot of the 3-line introduction (before)
- Screenshot of the "Who am I?" reply after the restart
- A screen recording of the before and after, posted in the community
- No keys or private files in the screenshots

## What I learned
- Hermes only loads its memory file at startup, so the restart matters.
- The file location matters too. Checking where Hermes actually looks (here `memories/`) fixed it.
- Short, clear lines in the file work better than a long page.
