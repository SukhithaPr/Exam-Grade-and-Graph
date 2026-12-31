# Exam Grade and Graph

A Python coursework project that predicts a student's progression from their credits, then draws a histogram of the results.

## How it works

Enter the pass, defer and fail credits for each student. They must add up to 120. The program gives one of four outcomes:

- Progress
- Progress (module trailer)
- Do not progress (module retriever)
- Exclude

When you quit, it draws a histogram of the outcomes, lists every entry and saves the results to a text file.

## Files

| File | What it does |
|---|---|
| `w2051669.py` | Main version |
| `w2051669().py` | Alternative version that writes each result to the file as it goes |
| `w2051669 (Student and Staff).py` | Adds separate student and staff modes |
| `graphics.py` | Third-party graphics library used to draw the histogram |

## Run it

You need Python 3 with Tkinter.

```bash
python w2051669.py
```
