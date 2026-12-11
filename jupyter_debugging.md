# What are the most common debugging techniques in notebooks?

print() / display(): fastest for quick checks, especially df.head() or shapes, but clutters cells.
%debug (post-mortem): best when something has already crashed. You land at the error and can inspect variables without re-running.
JupyterLab debugger: best for stepping through logic visually with breakpoints and a variable panel. Unlike pdb/ipdb, which are text commands (n, s, p var), it needs no commands to learn.
icecream / snoop: smarter prints. ic(x) prints the expression and its value; %%snoop logs every line and variable change in a cell.

# Which tools and magics are most effective for the typical notebook workflow?
%debug and %pdb on: in long-running kernels, they let you inspect the failure without re-running expensive cells.
%xmode Verbose: shows variable values in tracebacks, which helps when state has changed since a cell was written.
%who / %whos: list the variables currently in memory to spot stale ones.
Restart Kernel & Run All: the only reliable test that the notebook works top to bottom, regardless of the order cells were run in.
%timeit / %prun: find slow steps before optimising.

# How do you debug harder notebook-specific issues?
Kernel hangs: interrupt the kernel (I, I) to get a traceback showing where it was stuck. Test on a small sample of the data first, and use tqdm progress bars to see whether a loop is still moving.
Memory leaks across cells: watch memory with %memit. Remove large objects with del and gc.collect(). IPython also keeps references in Out and _, so end lines with ; to stop storing big outputs, or clear them with %reset -f out.
Hidden state from re-running cells: watch for gaps or out-of-order execution counts. Avoid modifying variables in place across cells (e.g. df = df.drop(...) run twice), and do Restart & Run All regularly.
Code imported from .py modules: use %load_ext autoreload and %autoreload 2 so edits reload without restarting the kernel. Put breakpoint() inside the module function, or use the JupyterLab debugger, which can step into external files.
