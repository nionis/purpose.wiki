Users can "hodl" (lock) their purpose, and receive (mint) DUBI.

There are three options: (3, 6, 12) which translates to (1%, 2%, 4%) of purpose will become the value that is minted for the user.

The contract owner also receives DUBI, **not from users DUBI** but minted DUBI for the owner, the percentages are (0.05%, 0.1%, 0.2%).

***

* P = purpose
* M = months
* U = ubi
* precision = 100

### User formula

(P * M * 1) / (3 * 100) = U

Solving for months: (used in tests)

(3 * 100 * U) / (P * 1) = M

### Owner formula

(P * M * 0.05 * precision) / (3 * 100 * precision)

Solving for months: (used in tests)

(3 * 100 * precision * U) / (P * 0.05 * precision)