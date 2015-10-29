A few predefined functions provide checked, meaningful type conversions:

* **toDouble**(*expression*): converts *expression* to *Double*, if possible
* **toInt**(*expression*): converts *expression* to *Int*, if possible
* **toBool**(*expression*): converts *expression* to *Bool*, if possible
* **toString**(*expression*): converts *expression* to *String* (always possible)

A failed conversion will crash the program - therefore, it is important to ensure that input data is correctly typed - which is why the language provides dedicated input statements.