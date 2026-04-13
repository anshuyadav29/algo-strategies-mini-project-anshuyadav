# algo-strategies-mini-project-anshuyadav
Overview

This project demonstrates the implementation and analysis of four major algorithmic paradigms:

* Divide and Conquer
* Sorting Algorithms Comparison
* Greedy Algorithms
* Dynamic Programming

Each task includes implementation, performance measurement, visualization, and observations.

 Problem Context

Efficient problem-solving in computer science relies on choosing the right algorithmic approach. This assignment explores how different strategies perform under varying input sizes and problem constraints.

The goal is to:

* Understand algorithm design techniques
* Compare performance and scalability
* Visualize execution time
* Draw meaningful conclusions

 Algorithmic Strategies
1. Divide and Conquer

* **Algorithm Used:** Merge Sort
* **Concept:** Break problem into smaller subproblems, solve recursively, and merge results
* **Time Complexity:** O(n log n)

2. Sorting Performance Comparison
**Algorithms Compared:**

  * Bubble Sort → O(n²)
  * Insertion Sort → O(n²)
  * Merge Sort → O(n log n)

**Goal:** Analyze how different sorting algorithms scale with input size

3. Greedy Algorithms

 **Problem:** Activity Selection
 **Strategy:** Always choose the next activity with the earliest finish time
 **Complexity:** O(n log n) (due to sorting)

4. Dynamic Programming

**Problem:** Fibonacci Sequence

**Approaches Compared:**

  * Recursive (Exponential)
  * Dynamic Programming (O(n))

**Key Idea:** Store previously computed results to avoid recomputation

 
 Setup Instructions

### Prerequisites

* Python 3.x installed
* Required libraries:

  ```
  pip install matplotlib
  ```

### Optional (Recommended)

* Jupyter Notebook:

  ```
  pip install notebook
  ```

---

## Usage Instructions

### Running the Code

#### Option 1: Python Script

1. Save the code in a file:

   ```
   algorithms_lab.py
   ```
2. Run:

   ```
   python algorithms_lab.py
   ```

#### Option 2: Jupyter Notebook

1. Open notebook:

   ```
   jupyter notebook
   ```
2. Copy code into cells
3. Run all cells sequentially



##  Output Description

### Task 1

* Graph showing Merge Sort performance vs input size

### Task 2

* Comparison graph of:

  * Bubble Sort
  * Insertion Sort
  * Merge Sort

### Task 3

* Printed selected activities (Greedy solution)

### Task 4

* Execution time comparison:

  * Recursive vs DP Fibonacci
* DP table output



##  Observations & Insights

* Merge Sort performs efficiently for large datasets due to O(n log n) complexity
* Bubble Sort is the slowest due to quadratic time complexity
* Insertion Sort performs well for small or nearly sorted inputs
* Greedy algorithms provide optimal solutions for specific problems like activity selection
* Dynamic Programming significantly reduces execution time by avoiding redundant computations



##  Conclusion

This assignment highlights the importance of:

* Choosing the right algorithm
* Understanding time complexity
* Using optimization techniques like Greedy and Dynamic Programming

Efficient algorithms lead to better performance, especially for large-scale problems.



##  Code Quality Notes

* Modular functions used for clarity
* Comments added for readability
* Graphs labeled properly for interpretation



##  Author

* Name: Anshu Yadav



