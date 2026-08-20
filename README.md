# Salary Tracker

A small Python example that models an employee's career level and salary. It demonstrates encapsulation with properties, input validation, and promotion rules.

## Features

- Supports four employee levels: `trainee`, `junior`, `mid-level`, and `senior`
- Assigns each level a minimum base salary
- Validates employee names, levels, and salaries
- Prevents demotions and selecting the current level again
- Prevents salaries below the minimum for the employee's current level
- Prints updates when an employee's name, level, or salary changes

## Requirements

- Python 3

No external packages are required.

## Run the example

From the repository root, run:

```bash
python3 "Salart tracking/salary_tracker.py"
```

The included example creates **Charlie Brown** as a trainee, displays the employee and base salary, then promotes them to junior.

## Usage

```python
from salary_tracker import Employee

employee = Employee("Ada Lovelace", "junior")
print(employee.salary)  # 2000

employee.salary = 2500
employee.level = "mid-level"  # Salary becomes the new level's base salary: 3000
```

Available base salaries:

| Level | Base salary |
| --- | ---: |
| `trainee` | $1,000 |
| `junior` | $2,000 |
| `mid-level` | $3,000 |
| `senior` | $4,000 |

## Rules

- `name` and `level` must be strings.
- The level must be one of the supported levels.
- A level can only change upward; demotions are rejected.
- A salary must be numeric and cannot be below the current level's base salary.
- Promoting an employee resets their salary to the base salary for the new level.

## Project structure

```text
.
├── README.md
└── Salart tracking/
    └── salary_tracker.py
```

> The source directory is currently named `Salart tracking`; the command above preserves that existing name.
