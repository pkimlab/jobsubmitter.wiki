[[TOC]]


## General direction

- Try harder to make Python the executing shell.
- We could then specify MPI4PY logging, ping every 10 minutes  
- Have stats on memory and CPU usage...
- Maybe have multiple system commands per job... (in the case of short-lived jobs)

- `__init__.py` creates a qsub shell script on the server machine inside the working folder.
- Update the ELASPIC webserver code to use the new jobsubmitter.
