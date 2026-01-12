

# Car Trip Analysis

A Spring Boot application that analyzes the vertical displacement of vehicles due to road bumps. This tool calculates displacement characteristics and provides parametric analysis by varying vehicle mass and velocity to understand their effects on suspension response.

## Features

- **Displacement Calculation**: Computes vertical displacement for each bump encountered during a trip
- **Mass Analysis**: Evaluates how vehicle mass affects displacement response
- **Velocity Analysis**: Determines the impact of velocity on displacement characteristics
- **Data Persistence**: Reads input data from files and exports analysis results

## Core Functions

| Function | Purpose |
|----------|---------|
| `ReadData()` | Load input data from file |
| `CalculateDisplacement()` | Compute vertical displacement for a single bump |
| `CarTripDisplacement()` | Calculate displacement for entire trip |
| `WriteData()` | Export results to output file |
| `MassEffectAnalysis()` | Analyze mass impact on displacement |
| `VelocityEffectAnalysis()` | Analyze velocity impact on displacement |
| `PrintData()` | Display file contents in console |

## Workflow

1. Load vehicle and trip data from input file
2. Calculate vertical displacement for each bump
3. Save displacement data to output file
4. Select analysis type from menu (mass or velocity)
5. Run parametric analysis and display results
6. Option to run another analysis or exit

## Getting Started

### Requirements
- Java 11+
- Spring Boot 2.0+

### Running the Application

```bash
./gradlew bootRun
```

Follow the on-screen menu to choose between mass or velocity analysis modes.
