# Laboratory 4, Part 6: convergence history from Aspen Plus

Do this on a lab PC with Aspen Plus V14. It takes about 30 minutes.

## Steps

1. Open the Laboratory 3 flowsheet and run it once with the default settings, so that you know it converges.
2. Find the convergence block that converges the tear stream: *Convergence | Convergence*, or the system-generated block (for example `$OLVER01`) named in the Control Panel.
3. Set that block's method to **Direct**. Change nothing else.
4. *Reinitialize*, then *Run*. In the Control Panel, find the lines that report the iterations of that block and the error relative to its tolerance (Err/Tol). Record the iteration number and the error/tolerance ratio for every iteration, until the block converges or stops at its iteration limit.
5. Repeat steps 3 and 4 with **Wegstein**, **Broyden** and **Newton**. Reinitialize before every run, so that all four start from the same point.
6. Copy `aspen_history_template.csv`, delete the example rows, and enter your numbers: one row per iteration, with the columns

   | column | content |
   |---|---|
   | `method` | Direct, Wegstein, Broyden or Newton |
   | `iteration` | 1, 2, 3, … |
   | `err_tol` | error divided by tolerance, as reported by Aspen Plus |

7. Save the file as `aspen_history.csv` and upload it in the last part of `lab04_convergence.ipynb`.

## What to note while you run

- How many iterations each method needs, and whether any method stops at the iteration limit.
- Whether Wegstein begins with direct-substitution steps (the *Wait* parameter).
- Any warning about the convergence of blocks inside the loop. Inner tolerances limit how far the outer error can fall, which shows up in the estimated order.

The example rows in the template are made up and show only the format.
