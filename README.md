# Cash Register Lab (OOP Python)

A simple object‑oriented programming exercise that models a cash register
for an e‑commerce application. This repository contains a `CashRegister`
class with methods for adding items, applying discounts, and voiding
transactions along with a small pytest test suite.

---

## Project Overview

The `CashRegister` class maintains a running total, a list of items added,
and a history of transactions. It supports:

- Adding an item with a specified quantity
- Applying a percentage discount to the current total
- Voiding the last transaction and updating the total/items accordingly

Edge cases such as invalid discounts or empty transaction histories are
handled gracefully.

## Installation

### Prerequisites

- Python 3.6 or newer
- [pipenv](https://pypi.org/project/pipenv/) (optional, or any venv manager)
- Node.js and npm (used by the curriculum tooling)

### Setup

```bash
# clone your fork and enter the directory
git clone https://github.com/<your‑username>/oop-py-cash-register-lab.git
cd oop-py-cash-register-lab

# install JavaScript dependencies (for the lab environment)
npm install

# create and activate a Python virtual environment
pipenv install      # or use pip, venv, poetry, etc.
pipenv shell        # if using pipenv
```

## Usage

```python
from lib.cash_register import CashRegister

register = CashRegister(discount=20)
register.add_item("MacBook Air", 1000)
register.add_item("Eggs", 0.98, quantity=2)

register.apply_discount()          # prints updated total
register.void_last_transaction()   # removes last entry
```

Refer to `lib/cash_register.py` for full documentation of the class and
its methods.

## Testing

Execute the pytest suite to verify functionality:

```bash
# run all tests
python -m pytest lib/testing/cash_register_test.py -v

# run a single test case
python -m pytest lib/testing/cash_register_test.py::TestCashRegister::test_add_item -v
```

All tests should pass before final submission.

## Development Workflow

1. Create a feature branch (`git checkout -b feature/cash-register`).
2. Implement and test your code locally.
3. Commit changes with descriptive messages.
4. Push to your fork and open a pull request against your main branch.
5. Merge the PR after review and delete any stale branches.

## Contributing

This repository is intended for instructional use. If you add features or
fix bugs, document your changes and update this README accordingly. Keep
the code clean and avoid committing sensitive information.

## License

MIT © [Your Name]

