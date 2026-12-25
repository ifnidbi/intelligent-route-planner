# Intelligent Route Planner

Finds routes across a campus grid and compares three search algorithms: Uniform Cost Search, Greedy Best-First Search and A*. Built for SOFE 3720 (Introduction to AI) at Ontario Tech by Group 4.

![UCS, Greedy and A* on the same map](docs/route-comparison.svg)

_Same map, three algorithms. Pink is the route, blue is every cell the search checked._

## Results

100 x 100 grid, no walls, every step costs 1, average of 10 maps:

| Algorithm | Route cost | Cells expanded |
| --- | --- | --- |
| Uniform Cost Search | 75.5 | 5,276 |
| A* | 75.5 | 960 |
| Greedy | 75.5 | 77 |

A* finds the same cheapest route as UCS while expanding about 80% fewer cells. Greedy expands the fewest but once cells have different costs its routes get up to 40% more expensive. Run the experiments yourself to see every map size, wall density and cost setting.

## How it works

- The map is a grid. `.` costs 1, `2` to `9` are slower cells like stairs or crowds and `#` is a wall.
- You can move up, down, left and right. Entering a cell costs that cell's number.
- The heuristic is Manhattan distance times the cheapest move, so it never overestimates and A* stays optimal.
- "Cells expanded" counts each cell taken off the queue. Duplicate queue entries are skipped and not counted.

## Run it

Python 3.10 or newer, no packages needed. Run from the project folder.

```
python3 -m visualization.gui                 # window with dropdowns and an animated route
python3 main.py                              # text version
python3 -m unittest discover -v tests        # tests
python3 -m experiments.run_experiments       # 10 maps per setting
python3 -m experiments.run_experiments 100   # 100 maps per setting
```

Results are saved to `experiments/results.csv`.

## Layout

- `algorithms/` search algorithms and the heuristic
- `environment/` grid, map generator and costs
- `visualization/` text and window display
- `experiments/` experiment runner
- `tests/` correctness tests

## Team

Ates, Sam, Daphne, Nadia and Yumna. Algorithms, interface and code by Ates, Daphne and Sam. Testing by Nadia and Yumna.
