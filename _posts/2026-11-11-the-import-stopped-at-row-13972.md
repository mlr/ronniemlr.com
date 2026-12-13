---
title: The import stopped at row 13,972 and recorded success
date: 2026-11-11
summary: 'One vehicle with no make name raised inside a 166,823-row import. The rescue wrapped the download, not the row, so the rest of the file never saved, and the run was filed as `success` with 13,972 rows.'
topics: [Integrations, Ruby and Rails]
---

A support ticket said one customer's vehicle was missing from search. The customer was there. The vehicle was not, and the store's import log said the download had worked.

The record looked like this:

```
started=21:08:33 completed=21:13:54 result=success rows=13972
```

A full vehicle download for that store was 166,823 rows. The rerun of the same download, after the fix, took 38 minutes. This one ran for five. It had stopped at row 13,972 of 166,823 and written the result `success`.

The row that stopped it was a vehicle with no make name:

```
Validation failed: Make name can't be blank
```

The importer rescued the whole download, not the row. One bad record raised, the rescue caught it, and the loop that writes the remaining rows never ran again. The run still closed out with `success` and the row count from the front of the file.

The fix moved the rescue inside the loop, counted the rows it could not save, and kept the first few errors for the log. A run that skips rows is now `partial`. Nothing else in the code read the `result` value, so that was safe.

The rerun saved 166,820 of 166,823 rows, 299 new and 152,535 updated. It skipped 3 rows with no make name, and the log said `partial`.

A rescue is a decision about scope. Put it where the work can continue, and make the record say what actually happened.
