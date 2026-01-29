# AI Coding Agent Instructions for Frugal Testing

## Project Overview
This is a **Selenium-based quiz automation testing project** that automates interaction with an HTML quiz application (`quiz.html`). The primary automation script logs actions and captures screenshots throughout the quiz execution.

**Key Technologies**: Java 24, Selenium 4.23.0, WebDriverManager 5.9.2, Maven

## Architecture & Critical Components

### Main Automation Script (`src/main/java/QuizzAutomation.java`)
- **Single entry point**: `main()` method orchestrates the entire test flow
- **WebDriver lifecycle**: Initialized via `WebDriverManager.chromedriver().setup()`, maximized window, then quit at completion
- **Core workflow**: 
  1. Load local HTML file (`quiz.html`) 
  2. Click start button (`#startBtn`)
  3. Loop through 5 quiz questions, selecting the 3rd choice option
  4. Submit quiz (`#submitBtn`)
  5. Extract and log results (score, correct count, wrong count)

### HTML Test Target (`quiz.html`)
- Interactive quiz UI with Chart.js visualization
- Key DOM elements: `#startBtn`, `#nextBtn`, `#submitBtn`, `.choice` divs, `#scoreText`, `#correctCount`, `#wrongCount`
- Multi-page quiz progression from landing → questions → results

### Logging & Artifacts
- **Text logs**: Written to `selenium-log.txt` (overwritten on each run, not appended)
- **Screenshots**: Captured to `screenshots/` directory after key actions (landing page, quiz start, each question, results)
- Pattern: Timestamped filenames like `01_Landing_Page.png`, `Question_1.png`, `06_Result_Page.png`

## Build & Execution

**Build**: 
```bash
mvn clean package
```

**Run**: 
```bash
mvn exec:java -Dexec.mainClass="QuizzAutomation"
```

**Dependencies auto-managed by Maven** — WebDriverManager automatically downloads appropriate ChromeDriver version for installed Chrome browser.

## Project Conventions & Patterns

### Error Handling
- Exceptions caught silently in `takeScreenshot()` and `log()` methods with `e.printStackTrace()`
- No explicit test assertions — success determined by script completion without exceptions

### Timing Strategy
- Hard-coded `Thread.sleep()` delays throughout (1000ms for page load, 1500ms post-quiz start, 800-1200ms between question interactions)
- **Note**: Not ideal for production; consider Selenium waits for robustness

### File Paths
- Quiz HTML loaded as `file:///` protocol (hardcoded user path in original code)
- Screenshots and logs created relative to working directory

## Important Workflows

- **GitHub CI**: Maven-based Gradle workflow exists (`gradle.yml`) but project uses Maven — may need alignment
- **Maven Compiler**: Targets Java 24 (check system JDK version if build fails)

## Common Modification Points

When extending this project, focus on:
- **XPath/locator changes**: If quiz HTML structure updates, modify element selectors in `driver.findElement()` calls
- **New question logic**: The 5-question loop is hardcoded; parameterize if quiz grows
- **Wait times**: Replace `Thread.sleep()` with Selenium `WebDriverWait` for reliability
- **Logging strategy**: Current implementation overwrites `selenium-log.txt` — switch to append mode for test suites

## Testing Philosophy

This is a **record-and-playback automation** focused on demonstrating Selenium capabilities rather than following testing best practices. Focus on maintainability of XPath selectors and screenshot organization when making changes.
