Predict NYC yellow taxi trip duration (in minutes) given features like pickup/dropoff zone, time of day, distance, etc.

Data: NYC TLC Yellow Taxi trip records, all 12 months of 2025 (training) + Jan/Feb 2026 (test).
Target column: trip_duration (computed as dropoff − pickup).
Baseline to beat: duration ≈ distance × average NYC taxi speed. Your model must do better than this.
