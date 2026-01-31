
 Project Overview
A professional automation framework built with **Playwright** and **TypeScript** to validate phonetic Singlish-to-Sinhala translations on the [Swift Translator](https://www.swifttranslator.com/) platform.

 Key Features
* **Human-Like Typing**: Uses character delays (150ms) to ensure the translation engine triggers correctly.
* **Smart Waiting**: Implements **Unicode Regex** assertions to wait until Sinhala characters (`[\u0D80-\u0DFF]`) appear.
* **Data-Driven**: Uses an external `testData.json` file for easy test management and scalability.
* **Error Tracking**: Configured for automatic **Screenshots** and **Tracing** on test failure.

 Folder Structure
* `tests/`: Contains the core automation logic (`singlish_test.spec.ts`).
* `testData.json`: Stores all phonetic test cases (Positive/Negative).
* `playwright.config.ts`: Optimized configuration for browsers and reporting.

 Quick Start
1.  **Install**: `npm install`
2.  **Run Tests**: `npx playwright test`
3.  **View Report**: `npx playwright show-report`
