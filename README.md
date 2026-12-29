# Gridlock: Visual Deadlock Simulator
A 5th semester CSE mini project. A road junction shows how operating systems handle deadlock.

**Tech:** HTML, CSS, JavaScript, SVG. No server or libraries.

## Idea
Trucks = processes. Road blocks R0-R3 = single-instance resources. A truck keeps every block it takes until it has crossed.

## Algorithms
- **No protection:** all four Coffman conditions can hold (mutual exclusion, hold and wait, no preemption, circular wait).
- **Banker's avoidance:** grant a request only if a safe sequence still exists.
- **Detection and recovery:** find a cycle in the wait-for graph, preempt the truck holding the fewest blocks.

## Demo (2 minutes)
1. No protection > Rush hour > Play: deadlock, red cycle in the graph.
2. Banker's > Rush hour > Play: a request is refused, all four cross.
3. Detect and recover > Rush hour > Play: one truck reverses, all cross.

## Likely viva questions
- *Why does Banker's need the route in advance?* It needs each process's maximum claim.
- *Why not always use it?* Real processes rarely know their maximum, and checking every request costs time.
- *Why can't left turns alone deadlock?* A truck needing one block never holds one while waiting for another.

## Future scope
Multi-instance resources, more junctions, starvation statistics.
