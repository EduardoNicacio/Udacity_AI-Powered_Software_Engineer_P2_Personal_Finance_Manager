# Personal Finance Manager - Design Patterns Project

This project is a hands-on exercise in applying Object-Oriented Design Patterns to build a simplified personal finance manager.
You will implement and extend starter code to add functionality such as tracking transactions, adapting external data, observing balance changes, and ensuring proper architectural patterns.

## Getting Started

### Dependencies

Make sure you have python version >= 3.10.x installed on your computer.

### Installation

1. Clone the repo:

    ```bash
    git clone https://github.com/udacity/cd14600-project-starter.git
    cd cd14600-project-starter/starter
    ```

2. Run the Program:

    ```bash
    python main.py
    ```

## Project Structure

```txt
starter/
├── main.py                          # Entry point and composition root
├── balance/
│   ├── balance.py                   # Singleton Balance class
│   ├── balance_observer.py          # Observer interface + PrintObserver, LowBalanceAlertObserver
│   ├── test_balance.py              # Tests for Balance
│   └── test_balance_observer.py     # Tests for observers
├── transaction/
│   ├── transaction.py               # Transaction domain model
│   ├── transaction_category.py      # TransactionCategory enum (INCOME, EXPENSE)
│   ├── transaction_adapter.py       # Adapter for external transactions
│   ├── external_income_transaction.py  # External data source
│   ├── test_transaction.py          # Tests for Transaction
│   └── test_transaction_adapter.py  # Tests for Adapter
└── strategy/
    ├── budget_strategy.py           # Strategy pattern (IBudgetStrategy + implementations)
    └── test_budget_strategy.py      # Tests for strategies
```

## Testing

This project uses Python's built-in unittest framework. All tests run from the `starter/` directory.

To run all tests (20 tests):

```bash
python -m unittest discover
```

To run a single test file:

```bash
python -m unittest balance.test_balance_observer
```

### Break Down Tests

- test_balance.py → Verifies correct implementation of the Singleton Balance class.
- test_transaction.py → Confirms Transaction construction, string representation, equality, and hashability.
- test_transaction_adapter.py → Ensures external income data is correctly adapted into Transaction objects.
- test_balance_observer.py → Validates that low-balance alerts trigger at the correct threshold and that PrintObserver outputs the expected message.
- test_budget_strategy.py → Validates budget allocation math and strategy interchangeability.

## Project Instructions

1. Implement Singleton Balance Class – Ensure only one balance object exists throughout the app.
2. Complete Transaction Class – Handle income and expense transactions.
3. Implement Adapter Pattern – Adapt external freelance income data into internal Transaction objects.
4. Implement Observer Pattern – Create a low balance observer that triggers an alert when funds drop too low.
5. Add Unit Tests – Write tests for all implemented functionality.
6. Choose and Implement a Fourth Pattern – Pick one additional design pattern (e.g., Strategy, Command, Decorator, etc.) and integrate it into your project.
7. Provide a Reflection – Add a short write-up in your repo (README or separate file) explaining your design choices.

## Design Reflection

Each pattern below addresses a problem that came up while building the app. The
examples are drawn from the code and tests in `starter/`.

### Singleton — one shared balance

Every transaction must update the same net-worth number, so `Balance`
(`balance/balance.py`) guarantees a single instance via `__new__`. The trade-off
is global state, which can leak between tests. `Balance.reset()` clears both the
balance and the registered observers, and `test_balance.py` calls it in `setUp`
so each test starts from a clean baseline.

### Adapter — insulating the domain from external data

The freelance platform exposes `ExternalFreelanceIncome`, a shape the rest of the
app should never see. `TransactionAdapter`
(`transaction/transaction_adapter.py`) maps it onto the native `Transaction`
model. The first version dropped the source context, so `Transaction` gained
optional `invoice_id` and `description` fields, and
`test_transaction_adapter.py` asserts the invoice ID and project description
survive the conversion. The adapter handles one source today; multiple vendors
would call for a family of adapters behind a common interface.

### Observer — reactions without touching `Balance`

Alerting and printing are reactions to balance changes, not balance logic, so
`Balance` publishes updates to registered observers
(`balance/balance_observer.py`). Adding a new reaction such as email or push
requires no change to `Balance`, and `main.py` registers
`LowBalanceAlertObserver` and `PrintObserver` from outside the class. The
subtlety was flag semantics: `LowBalanceAlertObserver.update()` assigns the
current result (`balance < threshold`) instead of latching, so the alert turns
off again when the balance recovers — verified by the threshold-crossing tests
in `test_balance_observer.py`. Notifications are synchronous, so a slow observer
would block the update; acceptable at this scale.

### Strategy — interchangeable budgeting rules

Budget planning is a behavior that varies, so it lives behind
`IBudgetStrategy.execute()` (`strategy/budget_strategy.py`). `main.py` selects
`FiftyThirtyTwentyStrategy`. Both it and `ZeroBasedBudgetStrategy` receive the
current balance and return a dictionary mapping category names to allocated
amounts. Because the rules share one interface, switching to the zero-based rule
changes only the budgeting policy while the transaction and balance logic stays
the same, and `test_strategy_interchangeability` validates both implementations
through that shared contract. The demo's $687.50 needs / $412.50 wants /
$275.00 savings split comes from the 50/30/20 strategy applied to the final
$1,375 balance, while the zero-based alternative is exercised in the tests.

## Built With

- [Python](https://www.python.org/) – Main programming language
- [unittest](https://docs.python.org/3/library/unittest.html) – Testing framework
- [PEP8](https://peps.python.org/pep-0008/) – Style guide for Python code

## License

[License](LICENSE.md)
