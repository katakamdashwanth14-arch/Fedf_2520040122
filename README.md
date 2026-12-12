# Student Attendance and DOM Updates

The page starts with 50 sample students marked absent. It provides functions to add, update and delete records.

## Code walkthrough

Compare `updateDOM` with `updateVDOM` in `script.js`. The latter uses a virtual representation, computes differences and applies patches.

## Preview

From the repository root, run the following and open http://localhost:8000 in your browser.

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```
