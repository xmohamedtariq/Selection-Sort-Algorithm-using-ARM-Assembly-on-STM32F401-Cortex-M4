# Selection Sort in ARM Assembly

A Proteus simulation project for a selection-sort implementation on the STM32F401 Cortex-M4.

## Open the project

Download [Selection Sort.pdsprj](Selection%20Sort.pdsprj) and open it in Proteus. Inspect the microcontroller component and any firmware path configured in the project before starting the simulation. The repository contains the Proteus project and its [license](LICENSE). An assembly source file and a compiled firmware image are not published as separate files here.

## How selection sort works

The algorithm scans the unsorted part of an array for its smallest value, then swaps that value into the first unsorted position. It repeats until the array is sorted. A small example to inspect in a compatible simulator is `[5, 2, 4, 1]`, which should finish as `[1, 2, 4, 5]` for an ascending sort. This is an illustrative test vector.
