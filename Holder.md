Users can "hodl" (lock) their purpose, and receive (mint) UBI.
There are three options: (3, 6, 12) which translates to (1%, 2%, 4%) of purpose will become the value that is minted.

***

The amount that will be minted is calculated like this:

* P = purpose user has provided
* m = months user has provided
* U = ubi that will be minted

(P * (m / 3)) / 100 = U

Solving for months: (used in tests)

(100 * U * 3) / P = m