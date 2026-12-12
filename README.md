# Equation Stitcher

Design cross-stitch patterns from LaTeX equations, then download a printable PDF chart.

## Running it

1. Unzip this folder anywhere on your computer.
2. Double-click `index.html`. It opens in your web browser (Chrome, Firefox, Safari or Edge).

That's all. There is nothing to install.

## Good to know

- **An internet connection is needed.** The page loads the LaTeX engine (MathJax), the PDF maker (jsPDF) and its fonts from the web when it opens.
- **Your work is remembered** in that browser: the equation, settings, thread choices and hand edits come back next time you open the file. They don't carry over to another browser or computer.
- **Downloads** (the PDF pattern and the chart PNG) go to your browser's usual downloads folder.
- To put it on a website, upload `index.html` as it is; it is one self-contained page.

## Using it

- Type LaTeX in the Equation box, or start from a preset. The "Online editor" link opens the CodeCogs equation editor if you'd rather build the equation with buttons.
- **Stitch font** sets the equation in a compact cross-stitch font (5×7, with 3×5 exponents). **Scale** makes it bigger with smooth curves; **Line weight** sets how thick the lines are in stitches.
- **Smooth outline** traces the real LaTeX typeface instead; it suits large pieces.
- Click or drag on the preview to add stitches in the selected thread; use **Unpick** or right-click to remove them. You can stitch into the blank border to extend the design. **+ Add thread** adds a new colour for borders and decorations.
- Use `\color{red}{...}` in the LaTeX to give parts of the equation their own thread.
- Choose paper size and chart style, then **Download PDF pattern**. Print the PDF.
