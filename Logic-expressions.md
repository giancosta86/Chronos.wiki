Boolean expressions can be mixed via the usual *logic operators*, which in Chronos are
called **and**, **or** and **not**:

  ```
  alpha := true;
  beta := false;
  gamma := alpha and (beta or not (7 < 5));
  ```

Logic operators have the same priority as in Java - but it is always best to employ parentheses for clarity.