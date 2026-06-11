# Restaurant Order Management System
**DSA 102: Computer Programming — Spring 2026**
Mudasser Qaharoghlu | 250221021104 | Gebze Teknik Üniversitesi

---

## Overview

A command-line restaurant management application written in Python 3 with **no external dependencies**. The core data structure is a custom FIFO queue built from a singly linked list — no `collections.deque` or `queue` module used.

**Features:**
- Seat guests at numbered tables and assign a waiter
- Take orders by item name from a CSV-driven menu
- Route orders to a kitchen queue (FIFO, linked-list implementation)
- Serve orders and print itemised receipts with VAT
- Generate a final bill and free the table

---

## Project Structure

```
restaurant-oms/
├── src/
│   └── main.py            # All application code (6 classes)
├── files.data/
│   ├── menu.csv           # 22 menu items (name, category, price)
│   └── config.txt         # Restaurant name, table count, VAT rate
└── README.md
```

---

## Requirements

- **Python 3.7 or higher**
- No external libraries required — standard library only (`csv`, `os`, `datetime`)

Check your Python version:
```bash
python --version
# or
python3 --version
```

---

## Setup & Run

**1. Clone the repository**
```bash
git clone https://github.com/YOUR_USERNAME/restaurant-oms.git
cd restaurant-oms
```

**2. Verify the directory structure**

Make sure `files.data/` sits one level above `src/`:
```
restaurant-oms/
├── src/main.py
└── files.data/
    ├── menu.csv
    └── config.txt
```

**3. Run the application**
```bash
python src/main.py
# or if your system uses python3
python3 src/main.py
```

---

## Data File Format

### `files.data/config.txt`
Plain key=value format, one entry per line:
```
restaurant_name = The Golden Fork
num_tables = 6
vat_rate = 0.10
```

### `files.data/menu.csv`
CSV with header row — three columns required:
```csv
name,category,price
Beef Burger,main,11.50
Cola,beverage,2.50
Caesar Salad,starter,7.00
Chocolate Cake,dessert,5.50
```

---

## Usage Walkthrough

Once running, you will see the main menu:

```
========================================
  The Golden Fork — Main Menu
========================================
  1. View Tables
  2. Seat Guests at Table
  3. Take Order
  4. View Kitchen Queue
  5. Serve Next Order
  6. Print Bill & Clear Table
  7. View Full Menu
  0. Exit
========================================
```

**Typical order flow:**
1. Select `2` → enter table number → enter waiter name
2. Select `3` → enter table number → type item names one by one → type `done`
3. Select `4` → confirm order appears in kitchen queue
4. Select `5` → serve the next order (prints receipt)
5. Select `6` → enter table number → prints final bill and frees the table

---

## Class Structure

| Class | Role |
|---|---|
| `MenuItem` | Stores name, category, price of one menu item |
| `Menu` | Loads `menu.csv`; supports search and display |
| `Table` | Tracks occupancy state and assigned waiter |
| `Order` | Holds ordered items; computes subtotal, VAT, total |
| `Node` | Single node in the linked-list queue |
| `OrderQueue` | Custom FIFO queue — enqueue O(1), dequeue O(1) |
| `Restaurant` | Top-level controller; runs the CLI loop |

---

## Known Limitations

- **Re-seated table billing:** If a table is cleared and re-seated in the same session, the final bill may include items from the previous sitting. Fix: assign a session ID to each seating.
- **No persistent storage:** Order history is lost when the program exits. Future improvement: append to `daily_log.csv`.
- **No quantity field:** To order two of the same item, the item must be entered twice.

---

## Author

Mudasser Qaharoghlu — [250221021104]
DSA 102, Spring 2026, Gebze Teknik Üniversitesi
