# civics-test-practice

Practice app for the 2008 version of the U.S. naturalization civics test (N-400 filed before October 20, 2025).

- **Mock interview:** up to 10 random questions, 6 correct to pass.
- **All questions:** all 100 in random order.

## Run

Open `index.html` in a browser. There is no build step.

## Test

    node test.js

Checks the grading rules.

## Deploy

Each push to `main` runs the tests and publishes `index.html` to GitHub Pages at https://civics.gaunt.dev.

## Keeping answers current

State and district answers assume Berkeley, CA (12th district). Officials were checked on December 30, 2026. The Speaker and Governor switch by date on January 3 and 4, 2027; the Speaker answer after that assumes Hakeem Jeffries is elected. Confirm names at https://www.uscis.gov/citizenship/testupdates.
