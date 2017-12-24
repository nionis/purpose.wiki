Used to burn suppliers (athene's) purpose.

We are planning on burning 20% of suppliers balance each year.

Anybody can call "burn" function to burn the purpose.

***

The amount that will be burned is calculated like this:

* B = suppliers balance
* s = seconds since last burn
* Y = one year in seconds
* A = amount that will be burned

(B * ((20 * s) / Y)) / 100 = A

Solving for seconds: (used in tests)

(100 * A * Y) / (B * 20) = s