# GroupDNA — WhatsApp Group Chat Analyzer

A Python tool that reads a WhatsApp group chat export and generates a 
behavioral analytics report — message stats, activity heatmaps, word 
frequency, response patterns, and a personality archetype for every 
member. Built using **only Python fundamentals and NumPy** — no pandas, 
no matplotlib, no regex.

## What it does

- Parses raw WhatsApp .txt exports, handling system messages, deleted 
  messages, and media-omitted entries
- Computes group-wide and per-person statistics
- Builds a 6x24 NumPy matrix to visualize hourly activity as a text-based heatmap
- Extracts top group vocabulary using custom tokenization
- Calculates response time patterns and longest silent streaks per person
- Assigns one of 8 personality archetypes (+1 bonus archetype I designed myself) 
  to every participant based on quantitative behavioral rules

## Constraints (by design)

Allowed: Python fundamentals, lists/dicts/sets/tuples, NumPy, datetime, 
file I/O, string methods

Not used: pandas, matplotlib, regex, collections.Counter, any external 
chat-analysis libraries

This was a deliberate constraint — the goal was to prove that meaningful 
behavioral analytics can be done with fundamentals alone.

## Sample Output

<img width="615" height="686" alt="image" src="https://github.com/user-attachments/assets/c6944a39-2ed7-42ef-b6a1-9d30ea82bea5" />
<img width="602" height="529" alt="image" src="https://github.com/user-attachments/assets/de0652f7-1db7-4987-a959-f096d574dc64" />


## How to run it

1. Open the notebook in Google Colab
2. Upload `hostel_bois.txt` to the Colab session (folder icon → upload)
3. Runtime → Run all

## Dataset

`hostel_bois.txt` is a synthetic WhatsApp export simulating a 60-day 
hostel group chat with 6 members, used for testing and demonstration.
