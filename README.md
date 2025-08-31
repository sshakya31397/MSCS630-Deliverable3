# Custom Java Shell – Deliverable 3: Memory Management and Synchronization

## Overview
This phase extends the shell with simulations of memory management and process synchronization.  
New components include:
- **Paging system** with FIFO and LRU replacement.
- **Process synchronization** with semaphores, demonstrated using the Producer-Consumer problem.

## Requirements
- Java 11 or newer

## Compilation
```bash
javac MyShell.java
```

## Running the Shell
```bash
java MyShell
```

## New Commands
### Memory Management
```bash
mem fifo [frames]
mem lru [frames]
```
Simulates paging with FIFO or LRU replacement using the given number of frames.

### Process Synchronization
```bash
pc [producers] [consumers] [items_each] [buffer_size]
```
Runs a Producer-Consumer simulation using semaphores.  
Example:
```bash
pc 2 2 5 4
```

## Example Outputs
- **Memory Simulation**: Shows page requests, hits, faults, and replacements, ending with summary stats.
- **Producer-Consumer**: Shows interleaved producer/consumer actions, ensuring no race conditions.

## Screenshots to Provide
- FIFO and LRU simulations with page faults and replacements.
- Producer-Consumer demo with synchronized output.

## Known Limitations
- Paging simulation does not use actual OS memory; it models frames and pages in software.
- Only Producer-Consumer problem is implemented; Dining Philosophers can be added as an extension.

## Author
Sauhard Shakya
