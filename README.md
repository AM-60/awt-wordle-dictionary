# Arabic Wordle word list

`arabic-wordle-words.txt` — 36,106 five-letter Arabic words, one per line, sorted (ordinal / by character code),
UTF-8 without BOM, `\n` line endings. Used by the Arab West Town Wordle board as the list of **allowed guesses**
(answers are built into the world). The board loads it at runtime from this file's raw GitHub link.

Rules used to make it:
- أ إ آ ٱ written as ا; harakat and tatweel removed (same as the board's keyboard).
- Only the board's 34 letters; ة and ى only at the end; no word starting with ء ؤ ئ; no letter three times in a row.
- Seen at least 2,000 times in the corpus.

Keep the file sorted the same way if you edit it (the board uses binary search).

## Credit / license

Derived from the **CAMeL Arabic Frequency Lists** (MSA list) by CAMeL Lab, New York University Abu Dhabi:
https://github.com/CAMeL-Lab/Camel_Arabic_Frequency_Lists — licensed under
[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). This filtered list is shared under the same license.

Citation: Go Inoue, Bashar Alhafni, Nurpeiis Baimukan, Houda Bouamor, Nizar Habash. 2021.
"The Interplay of Variant, Size, and Task Type in Arabic Pre-trained Language Models." WANLP 2021.
