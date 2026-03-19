# Stock Trading System (C, Client–Server)
A multi-threaded client–server application in C that simulates a basic stock trading system.  
Clients submit buy/sell commands, which the server stores in queues and processes using a matching mechanism.

## Architecture

**Server**
- Accepts multiple TCP client connections
- Maintains two queues:
  - Buy orders
  - Sell orders
- Spawns threads for:
  - Client handling (`socket_thread`)
  - Order matching (`matching_sell_and_buy`)

**Client**
- CLI-based interface
- Sends commands to the server
- Supports manual input and file-based input

---

Basic Features:
- Multi-client support via `pthread`
- Queue-based order storage
- Real-time command processing
- Automatic buy/sell matching
- Command validation
- File input support
- Order removal

Data Model Order:
- `user_id`
- `company_id`
- `command_type`
- `stocks`
- `price` (optional)
- `timestamp`

Company:
- `company_id`
- `stocks`
- `price`

User:
- List of users
- Associated company data

Command Types:

| Code | Action |
|------|--------|
| 1 | Sell at target price |
| 2 | Sell if price increases (≈5%) |
| 3 | Buy at given price |
| 4 | Buy if price decreases (≈5%) |


## Command Format

<user_id> <company_id> <command_type> <stocks> [price]



## Workflow

1. Client connects to server
2. User selects action:
   - Enter command
   - Load from file
   - Remove command
3. Server validates input
4. Order is added to:
   - Buy queue or Sell queue
5. Matching thread compares queues:
   - Matches based on company, price, and stock amount
   - Updates or removes orders accordingly

---

## Networking

- Protocol: TCP
- Address: `127.0.0.1`
- Port: `4444`

---

## Build & Run

### Compile
```bash
gcc server.c -o server -lpthread
gcc client.c -o client -lpthread
```

### Run
```bash
./server
./client
```

---

