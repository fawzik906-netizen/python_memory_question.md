# How Much Memory Does Python Allocate for Each Data Type?

This document explains how much memory Python typically allocates for
common built-in data types.\
Values may vary based on the Python version and whether your system is
32-bit or 64-bit (numbers below assume CPython 64-bit).

------------------------------------------------------------------------

## 🧠 Memory Usage of Common Python Data Types

  -----------------------------------------------------------------------
  Data Type       Approx. Memory Usage               Explanation
  --------------- ---------------------------------- --------------------
  **int**         \~28 bytes                         Python stores
                                                     integers as full
                                                     objects with
                                                     metadata. Size
                                                     increases with very
                                                     large integers.

  **float**       \~24 bytes                         Stored internally as
                                                     a C double (8
                                                     bytes) + Python
                                                     object overhead.

  **complex**     \~32 bytes                         Contains real +
                                                     imaginary parts
                                                     stored as floats.

  **bool**        \~24 bytes                         Technically behaves
                                                     like a tiny integer
                                                     object.

  **str**         \~49 bytes + per character         An empty string uses
                                                     \~49 bytes. Each
                                                     character adds extra
                                                     space.

  **list**        \~64 bytes + 8 bytes per item      Stores pointers to
                                                     elements, not the
                                                     elements themselves.

  **tuple**       \~48 bytes + 8 bytes per item      More
                                                     memory-efficient
                                                     than lists because
                                                     they are immutable.

  **dict**        \~240 bytes (empty)                Needs a large
                                                     internal hash table;
                                                     grows when
                                                     keys/values added.

  **set**         \~224 bytes (empty)                Requires hashing
                                                     structure similar to
                                                     dictionaries.
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 📝 Why Does Python Use More Memory?

Python prioritizes:

-   Flexibility\
-   Dynamic typing\
-   Extra metadata for objects\
-   Garbage collection & reference counts

This means every variable is a full object, not just raw bytes like in
C.

------------------------------------------------------------------------

## 🧪 Check Memory Usage in Your Code

``` python
import sys

x = [1, 2, 3]
print(sys.getsizeof(x))  # Memory of the list object (not including elements)
```

------------------------------------------------------------------------

## ✔ Summary

Python objects use more memory because they store extra information
about type, structure, and memory management --- giving Python its power
and flexibility.
