# Monte Carlo dice simulator
The simulation rolls and sums n pairs of six-sided dice, and compares with probabilities of each sum. This shows how Monte Carlo estimates converge and how fast error shrinks

Built with Python, numpy and matplotlib.

## Results
![Simulated vs exact](images/distribution.png)

Bar graph shows the simulated (for 100,000 rolls) probabilities vs exact probabilities for each sum from 2 to 12.

![Convergence](images/convergence.png)

The running estimate of P(7) across five independent runs. Each wobbles then settles on 1/6

![Error scaling](images/errorscale.png)

- Plot shows the largest gap between simulated and exact probabilities, averaged over 10 runs, from n=100 to 1,000,000
- On log-log axes the points form a straight line with slope ~ -1/2, parallel to 1/√n reference line.
- Count errors grow like √n, estimate error falls like 1/√n: from ~0.055 at n = 100 to ~0.00055 at n = 1,000,000. In practice, 100 times more rolls buys only 10 times more
accuracy.

## How to run
Run `pip install -r requirements.txt` to install packages, then open dice_simulator.ipynb and run all cells.

## What I learned
- Vectorising with numpy: Replacing a Python loop with array operations cut the time for 1,000,000 rolls from 413 ms ± 5.53 ms per loop to 29.1 ms ± 452 μs, about 13.5 times faster.
- Checking a sim against an exact answer
- 1/√n error scaling
