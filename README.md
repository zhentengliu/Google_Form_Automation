# PyFormFiller

This project uses Selenium to fill and submit a multi-page Google Form using
randomly selected answers.

## Work in Progress — Incomplete Disclaimer

**This is not the complete or final version of the project.** Many form-specific
validation and answer-selection rules are intentionally omitted or simplified.
For example:

- Random dates are generated within December using the configured year and day
  bounds; the script does not enforce additional date-range rules or chronological
  relationships between submissions.
- Names and feedback are picked randomly and may repeat. There are no uniqueness,
  filtering, or content-validation rules.
- Some option handling and edge cases are simplified. The script assumes the
  question types, labels, and page flow match its configured selectors and answer
  mappings.

Review and adapt the script for your own form before running it. Only use it with
forms you own or are authorized to test. Submissions are real and may not be
undoable; start with a small submission count.

## Limitations & Platform Compatibility

- **Google Forms Only:** The script relies on Google Forms-specific DOM attributes
  and XPaths (such as `div[@role='listitem']`, `div[@role='radio']`,
  `div[@role='checkbox']`, `[role='heading']`, `.M7eMe`, and Google Forms
  navigation/submit buttons). It will not work out of the box on Microsoft Forms,
  Typeform, Jotform, or standard HTML web forms without rewriting the selectors
  and input handlers.
- **Public Forms Only (No Login or CAPTCHA Handling):** The script does not
  automate Google account sign-in, organizational SSO authentication, or CAPTCHA
  challenges. Target forms must allow open responder access without requiring
  login or sign-in restrictions.
- **Static Question & Flow Assumptions:** There is no automatic form discovery.
  Question text fragments, option labels, question types, and page transitions
  must match `main.py` manually; mismatched labels or extra pages will raise
  `LookupError` or element timeouts.
- **Simplified Answer & Validation Logic:** Random dates (December bounds),
  names, and feedback pools do not enforce uniqueness, cross-field dependencies,
  or custom regex/length validation rules configured on a form.
- **Browser & Environment Dependency:** Requires Google Chrome to be installed
  locally alongside compatible Python dependencies (`selenium`, `webdriver-manager`).

## Setup and Usage

1. Install Python and Google Chrome.
2. From this project directory, install the Python dependencies:

   ```powershell
   py -m pip install -r requirements.txt
   ```

3. Open `main.py` and edit the **Manual Configuration Section** near the top:
   - Set `FORM_URL` to your Google Form responder URL.
   - Set `TOTAL_SUBMISSIONS` to the number of submissions you intend to make.
   - Set `DATE_YEAR`, `DEC_START_DAY`, and `DEC_END_DAY` for the December dates
     to generate.
   - Replace `NAMES` and `FEEDBACK_NOTES` with appropriate answer pools.
   - Update `REGIONS`, `EXPERIENCE_LEVELS`, `BROWSERS`, and the matrix column
     lists so each value matches an option in your form exactly.
   - Add any desired Chrome command-line arguments to `CHROME_ARGUMENTS`; for
     example, `"--headless"` runs Chrome without displaying its window.
4. Adapt the question fragments, answer mappings, and page transitions in the
   main execution section of `main.py` to match your form's question text, types,
   and flow. The current question mappings are examples, not automatic form
   discovery.
5. Run the script:

   ```powershell
   py main.py
   ```

The script uses `webdriver-manager` to obtain ChromeDriver. Keep the form URL,
answer data, and submission count under your control; do not commit private or
sensitive answer data.

## Architecture

- **Configuration & Data Layer:** Constants at the top of `main.py` hold the
  form URL, submission count, date settings, answer pools, matrix columns, and
  Chrome arguments.
- **WebDriver Setup:** `selenium` starts Chrome with its driver installed or
  managed by `webdriver-manager`.
- **Multi-Page Navigation & Question Locator:** `click_next` advances pages;
  `question_container` matches heading/title elements first, then falls back
  to full container text.
- **Universal Question & Radio Dispatcher:** `answer_question` handles supported
  question types, and `_radio_label_text` gathers option text from wrapper,
  ancestor, sibling, and `aria-labelledby` sources.
- **Execution Loop & Timing Summary:** A `try/finally`-protected loop selects
  answers, logs chosen names and dates, submits responses, and prints completion
  and execution-time statistics.

## Evidence / Proof (`assets/`)

For genuine, authorized test evidence, use these files in `assets/`:

- [`terminal_output.png`](assets/terminal_output.png) — a screenshot showing
  submission logs and timing statistics. Names have been redacted in this copy.
- `responses_proof.pdf` — PDF proof of the corresponding test responses.

The response PDF is present locally but is excluded by `.gitignore` until it has
been reviewed and irreversibly redacted as needed. The unredacted source terminal
capture is also excluded. Only add the PDF to a public repository after confirming
you have permission to publish it and that it contains no personal or sensitive
details, account information, live form URLs, or unwanted local paths. See
[`assets/README.md`](assets/README.md) for the evidence checklist.

## License

This repository includes an MIT License template in [`LICENSE`](LICENSE).
Replace its copyright year and holder placeholders with the appropriate details
before publishing it as an MIT-licensed project.

## Problems Faced & Solutions

- **Radio option labels were missing on `div[@role='radio']`.** Google Forms may
  render labels in wrapper, ancestor, or sibling elements, or reference them
  through `aria-labelledby`. `_radio_label_text` reads these sources rather
  than relying only on the radio element's own text or `aria-label`.
- **Question detection failed on short fragments.** Lookup checks question
  heading/title elements (`[role='heading']` and `.M7eMe`) first, then falls
  back to full container text. On `LookupError`, detected titles are printed to
  help diagnose mismatched question text.
- **Uniqueness limits and extra "Other" input handling added friction.** Name
  and feedback pools are selected randomly without uniqueness restrictions, so
  values can repeat. Standard radio options can be selected without requiring
  an "Other" text-box workflow when it is not needed.

## Prompt for Adapting Questions with Any AI

Copy and paste the prompt below into any AI assistant along with your own form
questions, page-flow notes, and `main.py` (remove private or sensitive data
first):

```text
I have a Python Selenium script that fills a Google Form. Please help me adapt
it to my own form using only the details I provide below.

My form questions, exact option labels, question types, and page order:
[PASTE OR DESCRIBE YOUR FORM HERE]

My current script:
[PASTE OR ATTACH main.py HERE]

Please:
1. Map each provided question to the appropriate answer handler and page.
2. Update the question fragments, answer pools, and page transitions to match
   the exact labels and flow I supplied.
3. Preserve the script's existing behavior where it remains applicable.
4. Point out missing details or unsupported question types instead of guessing;
   ask me for clarification when needed.
5. Keep answer data configurable, explain which values I must edit, and avoid
   adding uniqueness, validation, or other rules unless I request them.
6. Show the proposed code changes and explain how I can test them with a small
   submission count on a form I own or am authorized to test.

Do not invent form questions, answer choices, or page behavior.
```
