# Anki MCQ Cards (NO PLUGINS)

Custom Anki card format for interactive multiple-choice questions that works on both desktop and AnkiDroid.

## License

Free to use and modify for your studies! I'll try and keep up with any issues and pull requests.

## Features

- Interactive multiple choice interface with working buttons.
- **Randomized answer order** - Options are shuffled differently on each review to prevent pattern memorization.
- Instant "check answer" feedback on answer selection.
- Visual highlighting of correct/incorrect answers.
- Complete answer explanations on the back (in the same shuffled order as front).
- Works on desktop Anki AND AnkiDroid (no addons required).
- Mobile-responsive design.

## Setup Instructions

### Step 1: Create Custom Note Type in Anki

1. Open Anki Desktop.
2. Go to **Tools -> Manage Note Types**.
3. Click **Add**.
4. Select **Add: Basic** and name it "Gleim MCQ" (or your preferred name).
5. Click **OK**, then select your new note type and click **Cards...**.

### Step 2: Add Fields

1. In the Note Type window, click **Fields...**.
2. Add the following fields (in this exact order):
   - Question Number
   - Question Source
   - Question Text
   - Option A
   - Option B
   - Option C
   - Option D
   - Answer Letter
   - Explanation A
   - Explanation B
   - Explanation C
   - Explanation D

3. Click **Save**

### Step 3: Add Card Templates

1. In the Cards window, replace the **Front Template** with the content from `front_template.html`.
2. Replace the **Back Template** with the content from `back_template.html`.
3. Replace the **Styling** section with the content from `styling.css`.
4. Click **Save** and close all windows.

## How to Use

### On Desktop:
1. Review cards as normal.
2. Read the question and click a radio button to select your answer.
3. Click "Check Answer" to see if you're correct.
4. The correct answer will highlight in green, incorrect in red.
5. Press "Show Answer" or spacebar to flip the card and see full explanations.
6. Rate the card using Anki's normal rating buttons.

### On AnkiDroid:
1. Same process as desktop!
2. Tap to select options, tap "Check Answer".
3. Tap "Show Answer" to see the back.
4. Rate as normal.

## Customization

### Colors
Edit `styling.css` to change:
- `.option.correct` - green highlighting for correct answers.
- `.option.incorrect` - red highlighting for wrong answers.
- `.check-btn` - button colors.
- `.correct-answer-box` - correct answer box on back.

### Layout
Modify the HTML templates to:
- Change question/option arrangement.
- Add/remove fields.
- Adjust spacing and sizing.

### Behavior
Edit the JavaScript in `front_template.html` to:
- Change feedback messages.
- Modify interaction behavior.
- Add additional features.

## Troubleshooting

**JavaScript not working on AnkiDroid?**
- Ensure you're using a recent version of AnkiDroid (2.15+).
- Check that JavaScript is enabled in AnkiDroid settings.

**Fields not mapping correctly?**
- Ensure fields are in the exact order listed in Step 2.
- Check that field names match exactly (case-sensitive).

**Questions not displaying correctly?**
- Verify "Allow HTML in fields" is checked during import.
- Check for special characters in your CSV that might need escaping.

**Correct answer not highlighting?**
- The script looks for "is correct" in the answer explanations.
- Verify your CSV has this text in the correct answer field.

## File Structure

```
Anki/
├── README.md                 # This file
├── front_template.html       # Card front with interactive MCQ
├── back_template.html        # Card back with explanations
├── styling.css              # All styling for the cards
├── convert_to_anki.py       # CSV conversion script
└── anki_import.csv          # Generated import file (after running script)
```

## Notes

- The **Answer Letter** field (A, B, C, or D) refers to the **original position** in your CSV, not the displayed position after shuffling.
- The correct answer letter is automatically extracted from whichever answer explanation contains "is correct".
- The shuffling is random on each review. The JavaScript state resets between reviews, ensuring each review is fresh with new randomization.
- Question information (number, source, and text) appears in a styled bubble at the top of each card.
- This template was created with the help of Claude Sonnet 4.5. It was mannually reviewed and customized.
