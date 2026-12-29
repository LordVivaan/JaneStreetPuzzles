This is **Jane Street’s December 2026 puzzle, “Shadowboxing.”** I've located the original five-page PDF and verified that your photograph matches it.

The key discovery is that this is a meta-puzzle, not five unrelated number puzzles. Four grids reuse older Jane Street puzzle formats, and their solutions feed into the fifth, yellow grid. The final extraction uses shadows and Morse code.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://www.janestreet.com\&sz=32)

janestreet.com+1



The blue grid is identifiable as **Spiral Region (September 2018)**. Its rule is to shade a connected region with 90-degree rotational symmetry, using equal numbers of shaded cells in each outlined region.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://www.janestreet.com\&sz=32)

janestreet.com+1



Solution found

# **GOOD-BYE, LEADERBOARD!**

The proposed answer to Shadowboxing

## **1. Identify the four older puzzles**

The colours identify four previous Jane Street puzzles:

| Sheet  | Original puzzle                                                                                                   | What its rules require                                                                                             |
| ------ | ----------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------ |
| Blue   | [Spiral Region – September 2018](https://www.janestreet.com/puzzles/spiral-region-index/?utm_source=chatgpt.com)  | Connected shading, 90° rotational symmetry, equal shaded-cell counts in every outlined region.                     |
| Green  | [It's Symmetric 2 – July 2021](https://www.janestreet.com/puzzles/it-s-symmetric-2-index/?utm_source=chatgpt.com) | A connected, symmetric shaded region; numerical clues are products of visible shaded runs.                         |
| Pink   | [Choco Banana – July 2023](https://www.janestreet.com/puzzles/choco-banana-index/?utm_source=chatgpt.com)         | Shaded regions are rectangles, unshaded regions are not, and numbers specify region areas.                         |
| Orange | [Shut the Box – November 2025](https://www.janestreet.com/puzzles/shut-the-box-index/?utm_source=chatgpt.com)     | Remove cells so the remaining grid folds into a rectangular box, obeying its arrow, number and marker constraints. |

These are confirmed matches to the original puzzle rules.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://www.janestreet.com\&sz=32)

janestreet.com+3



## **2. Assemble the sheets**

The word **crop** in the orange notes is important. You don't overlay the entire four grids.

Take the appropriate corners of their completed solutions and place them over the yellow grid:

[Shut the Box :: Jane Street](https://images.openai.com/static-rsc-4/0OqIeia9mVzT6ftJmGRKNDtErkGMzvjuPL7iFB-nuKjIzjZJm-6X9Z4oqBpHpWvC9VVdaJRDKo0Ry8g0PE-G6Nhe5oINGTangEODbhG3m4jKLbJkz-0XC8mfwNjOc2kkdR6CtwHiXd7qmzYdXbnt_aZqjEWW9JyhN-BW4vX4xI4?purpose=inline)

[janestreet.com](https://www.janestreet.com/puzzles/shut-the-box-solution/?utm_source=chatgpt.com)

The arrangement is:

- Upper-left: green
- Upper-right: blue
- Lower-left: pink
- Lower-right: orange

Keep all four sheets in their original orientations. Their shaded cells cover the marks underneath on the yellow sheet.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://github.com\&sz=32)

GitHub+1



[See the completed four-sheet overlay](https://trading-website-five-lime.vercel.app/research/jane-street-shadowboxing-proposed-solution/four-solved-sheets-around-the-fifth-grid.png?utm_source=chatgpt.com).

## **3. Decode the yellow grid**

The remaining marks are Morse code, read in two directions.

Each shape has two possible readings:

| Shape               | Horizontal reading | Vertical reading |
| ------------------- | ------------------ | ---------------- |
| Long horizontal bar | Dash (−)           | Dot (·)          |
| Long vertical bar   | Dot (·)            | Dash (−)         |
| Black square        | Dash (−)           | Dash (−)         |
| Small dot           | Dot (·)            | Dot (·)          |

Reading across the rows gives:

| Row | Morse  | Letter |
| --- | ------ | ------ |
| 1   | `--.`  | G      |
| 2   | `---`  | O      |
| 3   | `---`  | O      |
| 4   | `-..`  | D      |
| 5   | `-`    | -      |
| 6   | `-...` | B      |
| 7   | `-.--` | Y      |
| 8   | `.`    | E      |
| 9   | `,`    | ,      |
| 10  | Empty  | Space  |
| 11  | `.-..` | L      |

This gives:

**GOOD-BYE, L**

Reading down the first ten columns gives:

`E · A · D · E · R · B · O · A · R · D`

This completes the phrase:

**GOOD-BYE, LEADERBOARD**

[See the completed yellow grid with the Morse readings](https://trading-website-five-lime.vercel.app/research/jane-street-shadowboxing-proposed-solution/fifth-grid-overlay-read-as-morse.png?utm_source=chatgpt.com).

## **4. One subtle ambiguity**

The final column contains a vertical line and a small, unusually low-positioned dot. Strict Morse decoding would interpret these as `-.`, or **N**.

However, their placement makes them resemble an exclamation mark. The independent solver argues that this is intentional punctuation, rather than another Morse letter.

There is additional support: the notes deliberately omit three letters:

- `puzzle...` omits S, Morse `...`.
- `-here's` omits T, Morse `-`.
- `phras.` omits E, Morse `.`.

Those missing letters reinforce the Morse interpretation.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://github.com\&sz=32)

GitHub+1



## **5. How strong is the verification?**

This is not just a phrase guessed from the clues.

An independent solver published Python and OR-Tools verification code. Its layout checker examines:

\\[ 4!\times 8^4 = 98,304 \\]

possible arrangements of the four sheets, accounting for their order, rotations and reflections.

After checking the yellow-grid number and punctuation positions, 56 distinct candidate overlays remain. Only one produces both **GOOD-BYE** and **LEADERBOARD**. The four original grids also have independent uniqueness checks in that repository.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://github.com\&sz=32)

GitHub+1



**Verification resources:**

- [Complete independent solution and Python code](https://github.com/nancy123-zhangjing/jane-street-shadowboxing-2026?utm_source=chatgpt.com)
- [Another solver's detailed explanation](https://trading-website-five-lime.vercel.app/en/research/jane-street-shadowboxing-proposed-solution?utm_source=chatgpt.com)

One qualification: Jane Street's official page has not yet published its solution, so the phrase remains an independently verified proposed answer, not an official confirmation. Also, the phrase itself does not prove that Jane Street is actually discontinuing its leaderboard.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://www.janestreet.com\&sz=32)

janestreet.com+1



**My conclusion: GOOD-BYE, LEADERBOARD!**
