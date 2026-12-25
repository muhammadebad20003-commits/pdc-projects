# Smart E-Commerce Warehouse & Order Processing System (Multiprocessing)

This project demonstrates Python's `multiprocessing` module (Chapter 3: Process-Based Parallelism) by organizing **12 standalone scripts** around a single real-world scenario: a **Smart E-Commerce Warehouse & Order Processing System**.

## Project Structure & File Roles

| \# | File Name | Scenario Role (Warehouse Metaphor) | 
| ----- | ----- | ----- | 
| 1 | `myFunc.py` | **Worker Rulebook:** A reusable helper module imported by other scripts. | 
| 2 | `spawning_processes.py` | **Basic Workers:** Spawns 6 worker processes to handle tasks when the warehouse opens. | 
| 3 | `spawning_processes_namespace.py` | **Modular Workers:** Imports `myFunc.py` and spawns 6 workers using clean, modular code. | 
| 4 | `process_in_subclass.py` | **Custom Workers:** Subclasses `multiprocessing.Process` to create specialized `MyProcess` workers. | 
| 5 | `naming_processes.py` | **Worker Naming:** Assigns a custom name to one worker and leaves another with the default system name. | 
| 6 | `run_background_processes.py` | **Daemon vs. Non-Daemon:** A background CCTV/logging process (`daemon=True`) that stops automatically when the main operations process (`daemon=False`) finishes. | 
| 7 | `run_background_processes_no_daemons.py` | **All Non-Daemon:** Both processes run with `daemon=False`, ensuring both complete their work before exiting. | 
| 8 | `communicating_with_pipe.py` | **Conveyor Belt (Pipe):** Worker 1 generates items (`0–9`), and Worker 2 receives, squares, and forwards them to the main process. | 
| 9 | `communicating_with_queue.py` | **Order Counter (Queue):** A `producer` adds random orders to a shared queue while a `consumer` retrieves and processes them. | 
| 10 | `processes_barrier.py` | **Truck Dispatch (Barrier & Lock):** Trucks `p1` and `p2` wait for each other at a `Barrier(2)` before dispatching and use a `Lock` for clean output, while `p3` and `p4` dispatch immediately. | 
| 11 | `process_pool.py` | **Bulk Processing (Pool):** Uses a pool of 4 workers to process 100 parcels in parallel. | 
| 12 | `killing_processes.py` | **Emergency Stop (Terminate):** Terminates a stuck or long-running worker using `terminate()`, cleans up with `join()`, and checks its `exitcode`. | 

## How to Run

Each script can be run independently from your terminal (Python 3 required):

```
python spawning_processes.py
python spawning_processes_namespace.py
python process_in_subclass.py
python naming_processes.py
python run_background_processes.py
python run_background_processes_no_daemons.py
python communicating_with_pipe.py
python communicating_with_queue.py
python processes_barrier.py
python process_pool.py
python killing_processes.py

```
