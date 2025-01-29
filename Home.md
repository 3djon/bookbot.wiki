**Word and Character Report Generator**

**Overview**  
This Python program generates a detailed word and character analysis of a provided text file, particularly from an online source, by utilizing multiple libraries such as `requests`, `re`, `datetime`, and `tabulate`.

### Features:
- **Tabulate**: Beautifies the output, presenting data in a well-organized table format.
- **Datetime**: Automatically records and displays the date and time when the report is generated.
- **Regex**: Uses regular expressions to efficiently find and count specific words while removing punctuation for accurate word matching.
- **Requests**: Allows fetching a `.txt` file from a URL, such as Project Gutenberg, for analysis.

### Functions:
- `count_words(text)`: Counts the total number of words in the provided text.
- `count_specific_words(text)`: Finds and counts occurrences of specific words like "america," "government," etc.
- `count_characters(text)`: Counts the frequency of each letter (a-z) in the text, ignoring non-alphabetical characters.
- `sort_report(text)`: Generates a detailed report, including total word count, specific word occurrences, and character frequency analysis, sorted by the most common characters.
- `create_table()`: Converts character count data into a table format, showing occurrences and percentage frequency.

### Example Output:
```
--- Begin report of Common Sense by Thomas Paine ---

25034 words found in the document

Unique Word Counts:
------------------------------
america      :    50
britain      :    51
government   :    70
liberty      :     9
tyranny      :     7
------------------------------

Character Counts:
+------------+-------------+------------+
| Character | Occurrences | Percentage |
+------------+-------------+------------+
| e          |       14617 |     12.74% |
| t          |       11069 |      9.65% |
| a          |        8513 |      7.42% |
| ...        |         ... |        ... |
+------------+-------------+------------+

Stats
------------------------------
Most common character: 'e' (14617 times)
Least common character: 'x' (4 time)

--- End report ---
Report generated on: 2025-01-28 14:45:32
```

### Usage:
1. The program fetches a `.txt` file from a specified URL (e.g., Project Gutenberg).
2. It counts words and identifies the frequency of specific words related to liberty and governance.
3. It analyzes character counts, presenting them in a table with percentages of occurrences.
4. The report is timestamped for reference.

### Dependencies:
- `requests` (for fetching online text files)
- `re` (for regex operations)
- `tabulate` (for neat table formatting)
- `datetime` (for generating time-stamped reports)

To execute, simply run the program. It will automatically fetch the content from the specified URL, perform the analysis, and display the formatted report.

---  
This script is ideal for text analysis, helping to identify word and character frequency, with a focus on specific terms related to freedom and governance, making it suitable for literature and historical document analysis.