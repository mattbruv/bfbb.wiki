Create an automatic progress tracker

- Inspired by OOT progress page https://zelda64.dev/progress.html
- Shows much more detailed analysis in a noob-friendly way.
    - High level overview of entire project
    - File level overview, percentage done
    - shows who decompiled each function. can be figured out by finding who removed the assembly from the file.
- sort files by length, difficulty to decomp, decomp percentage, etc.
- apexcharts https://apexcharts.com/javascript-chart-demos/
- nice design, spongebob with 🆗 graphic
- Maybe include FAQ page on this website too?
- Made with vue.js or some other reactive web design tool.
- Show history by each commit. Time travelling document.

Calculate which assembly functions are done by taking all the `func_xxxx` in assembly text before they were renamed.
Find their offsets, which are always in the first comment of their assembly code. Search for this offset over the span of every commit.

- This data processing tool can be written in Python which outputs the files needed by the website.
- Can be run automatically on a push to the master branch and launched to github pages.