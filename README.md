# Autonomous Disaster Response AI Robots

A C++-based disaster-response simulation that models autonomous rescue robots operating in a dynamic disaster environment.

## Project Overview

This project simulates autonomous robots performing disaster-response operations. It uses custom data structures and algorithms to manage the environment, robots, rescue requests, and simulation events.

## Compilation

### Prerequisites
- Visual Studio Code
- G++ compiler installed and accessible through the terminal

### Steps

1. Download and extract the project ZIP file.
2. Open the extracted project's `src` folder in Visual Studio Code.
3. Open a new terminal.
4. Compile the program using:

```bash
g++ main.cpp environment.cpp robot.cpp rescue_request.cpp scenario.cpp simulation.cpp -o simulation
```

5. Run the executable:

```bash
./simulation
```

**Note:** The program must be executed from the `src` directory.

## Usage

When `main.cpp` is executed, the program performs the following operations:

1. Automatically runs the mandatory `scenario_provided.txt` scenario.
2. Saves its results in the `output/` folder.
3. Prompts the user to enter an integer between `0` and `5` to select another scenario.
4. Runs the selected scenario and saves its results in the `output/` folder.

## Input Files

The project includes six scenario input files:

- `scenario_provided.txt`
- `scenario_1.txt`
- `scenario_2.txt`
- `scenario_3.txt`
- `scenario_4.txt`
- `scenario_5.txt`

Each scenario file follows the same section format and order:

1. `PARAM`
2. `LOCATIONS`
3. `CONNECTIONS`
4. `ROBOTS`
5. `REQUESTS`
6. `EVENTS`
7. `END`

## Output Files

The project generates two simulation result files:

| File | Description |
|---|---|
| `scenario_provided_output.txt` | Results of the mandatory provided scenario |
| `scenario_log.txt` | Results of the user-selected scenario |

## Project Report

The complete project report is included in the ZIP file as `Report.pdf`.
