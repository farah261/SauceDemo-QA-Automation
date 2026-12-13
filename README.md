# Sauce Demo – QA & Test Automation Project

Manual and automated QA project for **Sauce Demo**, a live online clothing store built on Shopify (https://sauce-demo.myshopify.com). Completed as a 5-day sprint in the QA training program at AXSOS Academy, in a team of three testers.

The goal was to test the whole public website against its Software Requirements Specification (SRS), automate the core flows with Selenium, find defects, and report the results against clear exit criteria.

## 👥 Team

| Tester | Responsibility |
| --- | --- |
| Farah Talalweh | Home & Product, Cart & Checkout (TC_CHK_01 – TC_CHK_22), Test Plan author, bugs BUG-007 – BUG-010 |
| Ibrahim Daralqorna | Login, Sign Up, My Account, SRS author, bugs BUG-001 – BUG-004 |
| Samir | Search & Remove, Navigation, Links, Traceability Matrix (RTM), bugs BUG-005 – BUG-006 |

## 👩‍💻 Farah's Contribution

- **Scope:** Home page, product pages, Add to Cart, Cart, and Checkout (up to payment), covering requirements FR-18 – FR-24, FR-26 – FR-28, FR-44 and FR-45
- **Test Plan:** wrote the Test Plan (scope, approach, tools, entry/exit criteria, schedule, risks, execution status)
- **Test design:** 22 test cases (positive and negative) using equivalence partitioning, boundary values and error guessing, for example negative and very large cart quantities, empty and invalid checkout fields, and symbols in name fields
- **Automation:** 21 of the 22 cases are automated with Selenium + TestNG (20 test methods in `HomeTests`, `ProductTests`, `CartTests`, `CheckoutTests`), using the page classes `HomePage`, `ProductPage`, `CartPage` and `CheckoutPage` and data providers for test data
- **Defects:** found and reported 4 bugs (BUG-007 – BUG-010)
- **Results:** 18 of 22 passed (81.8%)

## 🎯 Objectives

- Verify that the website works as specified in the SRS (46 requirements)
- Check the main user flow: browse, add to cart, check out, sign up, log in
- Automate the core flows with Selenium and the Page Object Model
- Detect and document defects, and measure the results against the exit criteria

## 🧪 Testing Performed

- Functional testing (positive and negative scenarios)
- Input validation testing (empty fields, invalid email, symbols, negative and very large quantities)
- Navigation, content and link testing
- Security-minded checks (access to My Account without login, Back button after logout, script text in search)
- Automated regression with Selenium + TestNG

**Out of scope:** real payment, the store admin area, content of external sites (Facebook, Twitter, ...), load and penetration testing.

## 🛠️ Tools

- Java 17, Selenium WebDriver 4.20.0, TestNG 7.11.0, Maven
- Page Object Model (POM) with `WebDriverWait` and `ExpectedConditions` in the page classes
- Microsoft Excel – test cases, bug report, RTM, test summary
- Microsoft Word – SRS and Test Plan
- Trello – task assignment and sprint tracking
- Google Chrome (latest) on Windows 11

## 📊 Results at a Glance

| Metric | Value |
| --- | --- |
| Test cases executed | 77 |
| Passed | 65 (84.4%) |
| Failed | 12 (15.6%) |
| Automated test cases | 55 |
| Defects logged | 10 (2 High, 4 Medium, 4 Low) |
| Requirements traced (RTM) | 46 of 46 |

### Results by tester

| Tester | Scenarios | Total | Pass | Fail | Pass rate |
| --- | --- | --- | --- | --- | --- |
| Ibrahim | Sign Up, Login & My Account | 29 | 24 | 5 | 82.8% |
| Farah | Home, Product, Cart & Checkout | 22 | 18 | 4 | 81.8% |
| Samir | Search, Remove, Navigation & Content | 26 | 23 | 3 | 88.5% |

### Farah's results by module

| Module | Total | Pass | Fail | Pass rate |
| --- | --- | --- | --- | --- |
| Home & Product | 6 | 6 | 0 | 100% |
| Cart & Checkout | 16 | 12 | 4 | 75% |

## 🐞 Key Findings

| Bug | Summary | Severity | Reported by |
| --- | --- | --- | --- |
| BUG-001 | No error message after a failed login | Medium | Ibrahim |
| BUG-002 | No eye button to show the password | Low | Ibrahim |
| BUG-003 | "Too many attempts" page is unclear and blocks correct logins | Medium | Ibrahim |
| BUG-004 | Login still blocked after waiting | High | Ibrahim |
| BUG-005 | Search "jacket" also shows products that are not jackets | Medium | Samir |
| BUG-006 | Wish list and Refer a friend do nothing | Medium | Samir |
| BUG-007 | Very large cart quantity (999999999) crashes with a generic error page | High | Farah |
| BUG-008 | Checkout accepts symbols in First Name | Low | Farah |
| BUG-009 | Checkout accepts symbols in Last Name | Low | Farah |
| BUG-010 | Cart keeps loading after adding a product (Severity Low, Priority High) | Low | Farah |

Also noted: First Name is optional at checkout (TC_CHK_11 passes). We recommend making it required.

## 🚦 Quality Gate Decision

**Exit criteria not met.** The criteria are: all High-priority cases executed, pass rate of at least 90%, and no open Critical bugs. All cases were executed and there are no Critical bugs, but the pass rate is 84.4%, below the 90% target, and 2 High-severity bugs are still open (BUG-004 and BUG-007).

**Next steps:** fix the High bugs first, retest each fixed bug, then run the full automated suite again and update the workbook so the RTM and Test Summary refresh.

## ▶️ How to Run the Automation

Prerequisites: Java 17, Maven, Google Chrome.

```bash
git clone https://github.com/farah261/SauceDemo-QA-Automation.git
cd SauceDemo-QA-Automation/05-Automation
mvn clean test
```

The TestNG report is generated in `target/surefire-reports`.

> **Note:** The tests run against a live store. The sign-up test creates a new account on every run, so run it only a few times. Shopify also blocks login after too many failed attempts; if that happens, wait 15–30 minutes before running the login tests again.

## 📂 Repository Structure

| Folder | Content |
| --- | --- |
| [01-SRS](https://github.com/farah261/SauceDemo-QA-Automation/tree/main/01-SRS) | Software Requirements Specification (v2.0): site map, workflows, functional requirements, pages, buttons and links |
| [02-Test-Plan](https://github.com/farah261/SauceDemo-QA-Automation/tree/main/02-Test-Plan) | Scope, approach, tools, entry/exit criteria, schedule, risks, framework design |
| [03-Test-Cases-RTM](https://github.com/farah261/SauceDemo-QA-Automation/tree/main/03-Test-Cases-RTM) | Excel workbook: test cases, Requirements Traceability Matrix, bug report, test summary, sprint backlog |
| [04-Presentation](https://github.com/farah261/SauceDemo-QA-Automation/tree/main/04-Presentation) | Final team presentation |
| [05-Automation](https://github.com/farah261/SauceDemo-QA-Automation/tree/main/05-Automation) | Maven project: page classes (`com.saucedemo.pages`) and TestNG test classes (`com.saucedemo.tests`) |
