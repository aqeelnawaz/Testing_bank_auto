# Bank Account Logic with Automated Testing

This repository demonstrates a "test-first" approach to software development. It features a robust Python-based Bank Account module validated by an automated test suite using `pytest`.

## Core Features
* **Balance Tracking:** Secure handling of initial balances and transactions.
* **Input Validation:** Prevents negative deposits or invalid transaction amounts.
* **Error Handling:** Custom `InsufficientFundsError` to manage overdraft attempts.

## Project Structure
* `bank.py`: Contains the core business logic and custom exception classes.
* `test_bank.py`: Contains the automated test suite covering success paths and edge cases.

## Getting Started

### Prerequisites
Ensure you have Python 3.x installed on your system.

### Installation
1. Clone this repository or download the files.
2. Install the testing framework:
   ```bash
   pip install pytest
