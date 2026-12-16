# CHN Review

Practice site for BSCN 3602 Community Health Nursing. Plain HTML, CSS and JavaScript. There is nothing to install or build.

## Files
- `index.html`: the site
- `questions.js`: all questions, slide questions and review notes
- `.nojekyll`: tells GitHub Pages to serve the files as they are

## Put it on GitHub Pages
1. Create a new repository, for example `chn-review`.
2. Choose **Add file > Upload files**. Drag in everything from inside this folder, not the folder itself. Commit.
3. Open **Settings > Pages**. Under **Branch**, choose `main` and `/ (root)`. Save.
4. After a minute or two the site is at `https://YOUR-USERNAME.github.io/chn-review/`.

`.nojekyll` is hidden on some computers. The site also works without it.

## Add a question
Add a line to the list in `questions.js`:

`{"k":"q","w":3,"s":"Source","c":"","q":"Question?","o":["A","B","C","D"],"a":[1],"r":"Rationale","n":"NCLEX tip","id":"new001"},`

- `w` is the week: 1, 2, 3, 4, 6, 7, 8, 10, 11, 12 or 13.
- `a` lists the correct options, counted from 0. Two or more make it select-all.
- `id` must be unique.
- For a multiple-multiple question, add `"l":["Statement one","Statement two"]` and write options such as `"i and ii"`.
- For a matching question, add `"m":["Item one","Item two"]`. `o` holds the choices and `a` gives the correct choice for each item, in order.

- `t` (optional) is the topic number used by My mistakes. It is the position in the `"k":"t"` list, counted from 0. Copy it from a similar question.

## Saved progress
Progress, mistakes and personal notes are saved in each visitor's own browser. Nothing is sent to a server. To move to another device or address, use **My progress > Copy progress code**.

When you upload a new version, keep the same question `id` values so saved progress still matches.

## Note
Personal study tool. Not an official Humber or NCLEX product. Check answers against your textbook and professor.
