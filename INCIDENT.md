## Fault 1: data type
symptom: ValueError when run pytest
cause: the parse_line() function had  "latency_ms": int(parts[3]), where part[3] is "12.5", can't be converted into integer.
fix: replace int() with float()
prevent: always check data type

## Fault 2: unsorted down list
symptom: the down list shows a wrong order
cause: down list wasn't sort
fix: add a new line down = sorted(down) to sort down list
prevent: use sorted() for the list that needs to be sorted