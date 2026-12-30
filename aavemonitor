# script.py
from datetime import datetime, timezone
import platform

now = datetime.now(timezone.utc)
print(f"Hello from GitHub Actions!")
print(f"Run time (UTC): {now:%Y-%m-%d %H:%M:%S}")
print(f"Python version: {platform.python_version()}")

with open("last_run.txt", "w") as f:
    f.write(f"Last run: {now.isoformat()}\n")
print("Wrote last_run.txt")
