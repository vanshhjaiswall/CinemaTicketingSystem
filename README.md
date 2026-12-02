# 🎬 Cinema Ticketing System

A console-based **Cinema Ticketing System** developed using the C programming language. This project allows users to manage cinema seat bookings, check seat availability, calculate ticket prices, cancel reservations, and generate booking receipts.

## ✨ Features

- **Seating Arrangement:** Displays the complete cinema seating layout.
- **Seat Availability:** Shows available seats across different ticket categories.
- **Book Tickets:** Allows customers to book multiple seats.
- **Cancel Booking:** Cancels an existing reservation using its Booking ID.
- **Ticket Price Calculation:** Automatically calculates the total ticket cost.
- **Booking Management:** Displays all customer booking details.
- **Search Booking:** Find reservations using Booking ID or seat number.
- **Generate Ticket:** Generates a ticket/receipt containing booking information.
- **File Handling:** Saves booking information in a text file (`bookings.txt`).

## 🎟️ Cinema Details

| Detail | Information |
|---|---|
| Movie | Interstellar |
| Screen | Screen 1 |
| Show Time | 7:30 PM |
| Total Rows | 8 |
| Seats per Row | 10 |
| Total Seats | 80 |
| Maximum Tickets per Booking | 10 |

## 💰 Ticket Pricing

| Category | Rows | Ticket Price |
|---|---|---:|
| Silver | 1–3 | ₹150 |
| Gold | 4–7 | ₹350 |
| Platinum | 8 | ₹650 |

The total booking amount is calculated automatically based on the selected seats.

## 🛠️ Technologies Used

- **Language:** C
- **Header File:** `stdio.h`
- **Concepts Used:**
  - Structures (`struct`)
  - Two-dimensional arrays
  - Functions
  - Pointers
  - Conditional statements
  - Loops
  - File handling
  - Searching and data management

## 🚀 How to Run

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/your-repository-name.git
```

### 2. Navigate to the Project Folder

```bash
cd your-repository-name
```

### 3. Compile the Program

Using GCC:

```bash
gcc cinema.c -o cinema
```

### 4. Run the Program

**Windows:**
```bash
cinema.exe
```

**Linux / macOS:**
```bash
./cinema
```

## 📋 Menu Options

| Option | Function |
|---|---|
| 1 | Display seating arrangement |
| 2 | Display available seats |
| 3 | Book seat(s) |
| 4 | Cancel a booking |
| 5 | Calculate ticket cost |
| 6 | Display all booking details |
| 7 | Search booking by ID or seat number |
| 8 | Generate ticket / receipt |
| 9 | Save booking information to file |
| 0 | Exit |

## 📁 Project Structure

```text
Cinema-Ticketing-System/
│
├── cinema.c
├── bookings.txt
└── README.md
```

- `cinema.c` – Main source code.
- `bookings.txt` – Stores booking information when the save option is selected.
- `README.md` – Project documentation.

## ⚠️ Note

This is a console-based academic project. Booking information is maintained in memory while the program runs. The save option exports booking details to `bookings.txt`; previously saved bookings are not automatically loaded when the program restarts.

## 🎯 Learning Outcomes

Through this project, I practised:

- Implementing real-world problems using C.
- Working with structures and multidimensional arrays.
- Managing data using functions and pointers.
- Implementing basic searching and booking operations.
- Understanding file handling in C.

---

**Developed as a C Programming Project.**
