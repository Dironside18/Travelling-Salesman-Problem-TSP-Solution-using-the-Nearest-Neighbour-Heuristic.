# Travelling Salesman Problem (TSP) – Nearest Neighbour Heuristic

This project solves the Travelling Salesman Problem (TSP) using the **Nearest Neighbour heuristic**. It was developed as part of the Principles of Artificial Intelligence module (PAI) for the MSc in Computer Science with Artificial Intelligence.

---

## Project Overview

The program:
- Randomly generates a set of cities/locations on a 100×100 grid  
- Calculates the pairwise Euclidean distances between all locations  
- Applies the **Nearest Neighbour algorithm** to build a route  
- Computes total path distance  
- Visualises the final route using Matplotlib

---

## Method Used

**Nearest Neighbour Heuristic:**
1. Start from a random city  
2. Move to the closest unvisited city  
3. Repeat until all cities are visited  
4. Return to the starting point  

This approach is efficient and simple but does not always produce an optimal solution.

---

## Technologies Used

- Python  
- NumPy  
- Matplotlib  
- Random (for location generation)  
- Math (distance calculation)

---

## Output

✔ Ordered list of cities visited  
✔ Total route distance  
✔ Visual plot of the TSP tour (cities and connecting path)

---

## Author

**Darren Ironside**  
MSc Computer Science with Artificial Intelligence  
University of Hertfordshire

---
