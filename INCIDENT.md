## Fault 1: data type
Symptom: ValueError when run pytest
Cause: the parse_line() function had  "latency_ms": int(parts[3]), where part[3] is "12.5", can't be converted into integer.
Fix: replace int() with float()
prevent: always check data type

