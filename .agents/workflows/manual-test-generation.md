---
description: How to generate manual test cases from automated test cases. Run with `/manual-test-generation <TestCaseMethodName> <FileName>`
---

# Workflow: Generating Manual Test Cases from Automated Tests

This workflow describes the process for reverse-engineering automated test code (like Selenium/Java with Page Object Model) to produce detailed, step-by-step manual test cases in a tabular format.

## Overview

The goal is to translate high-level automated test steps into granular manual steps that a human tester can follow. This includes identifying specific UI elements, interactions (clicks, inputs), and expected outcomes based on the underlying Page Object methods.

## How to use this workflow

To use this workflow, type the following command into the chat, replacing the placeholders with your actual test method name and file name:

`/manual-test-generation <TestCaseMethodName> <FileName>`

**Example:**
`/manual-test-generation generatePFLT_Fund_Base_File Generate_BaseFile_Validation.java`

---

## AI Execution Steps

### Step 1: Identify the Target Automated Test

1. The AI will extract the `<TestCaseMethodName>` and `<FileName>` provided by the user in the prompt.
2. Locate the file `<FileName>` (e.g., `Generate_BaseFile_Validation.java`).
3. Identify the specific test method name `<TestCaseMethodName>` within that file (e.g., `public void generatePFLT_Fund_Base_File()`).
3. Note the high-level scenario description provided in the test's description annotation.

### Step 2: Trace the Test Method Execution

1. Open the test method and examine each line of code.
2. Typically, these lines will be calls to methods within Page Object classes (e.g., `ExtractNewBaseData.enter_Fund_and_Date_Date("PFLT");`).
3. For each method call, identify the corresponding Page Object class.

### Step 3: Deconstruct Page Object Methods

1. Open the identified Page Object class (e.g., `ExtractNewBaseData.java`).
2. Locate the definition of the method called in the test (e.g., `enter_Fund_and_Date_Date(String fundtype)`).
3. Expand this method to see the individual actions it performs. Note that this method might call other, more granular methods within the same class (e.g., calling `select_Fund(fundtype)`, `selectReportDate()`, and `click_NextBtn()`).

### Step 4: Extract Locators and Actions

1. Drill down into the most atomic methods (those interacting directly with WebDriver).
2. For each atomic action:
    - **Identify the Action:** Is it a click, sendKeys, selection from a dropdown, waiting for an element, etc.?
    - **Identify the Web Element Locator:** Look at the `@FindBy` annotations or `driver.findElement` calls to find the XPath, ID, CSS Selector, etc.
    - **Identify the Data:** What data is being used for this action (e.g., the string "PFLT" passed to a method)?

### Step 5: Draft the Manual Test Steps

1. Translate the extracted actions and locators into human-readable steps.
2. For each step, explicitly state:
    - The action to be performed (e.g., "Click on", "Select value", "Enter text").
    - The target element, including its locator for clarity (e.g., "`<WebElement: //span[contains(text(),'Select Fund')]>`").
    - Any test data required.
    - The expected outcome of that specific action (e.g., "Dropdown should open").

#### Example Translation Structure:

- **Automated Code:** `selectFundDropdown.click();` where `selectFundDropdown` is `@FindBy(xpath = "//span[contains(text(),'Select Fund')]")`
- **Manual Step:** Click on 'Select Fund' Dropdown (`<WebElement: //span[contains(text(),'Select Fund')]>`).
- **Expected Result:** Dropdown should open.

### Step 6: Format into Tabular Structure

Assemble the drafted steps into the required tabular format.

**Standard Columns:**
- **Test Step No.:** Sequential numbering.
- **Test Case Name/Action:** The detailed action described in Step 5.
- **Test Data:** Specific values to input or select.
- **Expected Result:** The expected outcome of the action.
- **Actual Result:** (Left blank for execution).
- **Status:** (Left blank or set to 'Pass' if generating a record of a successful run).
- **BUG Id:** (Left blank).

### Step 7: Review and Refine

1. Read through the generated manual test case to ensure logical flow.
2. Verify that high-level abstract steps (like "upload files") have been broken down into their constituent parts (clicking 'upload' button, dropping file, clicking 'proceed', etc.) if those details are present in the underlying code.
3. Ensure the test case is standalone and can be executed by someone unfamiliar with the automated code.

## Example Application (Summary)

**Source Test:** `Generate_BaseFile_Validation.java` -> `generatePFLT_Fund_Base_File()`
**Underlying Page Object:** `ExtractNewBaseData.java`

**Translation snippet:**
The test calls `ExtractNewBaseData.selectSourceFileforPFLT()`.
By examining `ExtractNewBaseData.java`, we find this translates to clicking specific checkboxes: `master_Comp_SourceFile`, `Ratings_SourceFile`, and `cash_SourceFile`, followed by clicking a 'Next' button. We extract the XPath for each of these WebElements and create corresponding manual steps in the table.
