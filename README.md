# Contest Rating Simulation System

## Overview
This project simulates a dynamic rating system for programming contest participants. The system calculates participant ratings based on their performance in various contests, applies penalties for missed events, and tracks rating changes over time.

## Features
- **Dynamic Rating Calculation**: Adjusts participant ratings based on performance in each contest
- **Difficulty-Based Expectations**: Different difficulty levels (1-3) with corresponding rating benchmarks
- **Performance Simulation**: Realistic problem-solving simulation based on participant skill levels
- **Penalty System**: Applies rating penalties for missed contests
- **Progress Tracking**: Maintains rating history across all contests

## Input Files

### Participant_details.csv
Contains participant information with the following columns:
- `Participant Number`: Unique identifier for each participant
- `Events Participated`: List of contest numbers the participant attended

### event_weights.csv
Contains contest information with the following columns:
- Contest weight/importance factor
- Contest difficulty level (1-3)

## Core Functions

### Rating Calculation
- `expected_number(diff, R)`: Calculates expected problems solved based on difficulty and current rating
- `actual_solved(R)`: Simulates actual problems solved using weighted random distributions
- `rating_formula(R, diff, V, S, U, A)`: Updates rating based on performance

### Penalty System
- `penalty_rating(R, V, ratings_current, ratings_prev)`: Applies penalties for missed contests
- `check_contest_missed(contests_arr)`: Identifies contests where participants were absent

## Output Files
The system generates CSV files for each contest showing participant ratings:
- `contest_1.csv` to `contest_9.csv`: Individual contest ratings
- `contests_overall_standings.csv`: Final ratings after all contests

## Rating System Mechanics

### Difficulty Levels
- **Level 1**: Benchmark rating 1400
- **Level 2**: Benchmark rating 1500  
- **Level 3**: Benchmark rating 1600

### Performance Tiers
- **1000-1300**: Beginner level performance weights
- **1300-1500**: Intermediate level performance weights  
- **1500-1800**: Advanced level performance weights
- **1800+**: Expert level performance weights

### Learning Factors
- **First 3 contests**: Higher learning factor (30) for rapid adjustment
- **Subsequent contests**: Standard learning factor (15) for fine-tuning

## Usage
1. Prepare input CSV files with participant and contest data
2. Run the simulation script
3. Check output CSV files for rating progression
4. Analyze final standings in `contests_overall_standings.csv`

## Dependencies
- numpy
- pandas
- random
- csv
- ast
- os

## Code Structure
```python
main.py
├── expected_number(diff, R)
├── actual_solved(R)
├── rating_formula(R, diff, V, S, U, A)
├── avg_inc_each_contest()
├── penalty_rating()
├── check_contest_missed()
└── Main execution flow
