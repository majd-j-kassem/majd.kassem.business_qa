# UI Test Automation — Selenium, pytest, Jenkins (Proof of Concept)

UI test automation for [majd.kassem.business](https://github.com/majd-j-kassem/majd.kassem.business),
a Django learning platform (students, teachers, courses) that I built as a system under test.

This is a **proof of concept**. It goes with a test automation proposal I wrote and presented
at work; the proposal is in [`strategic-proposals/`](./strategic-proposals/).

## What it covers
| Area | Tests |
|---|---|
| Home | login, student sign-up |
| Teachers | teacher sign-up, add course |
| Students | course enrolment |
| Admin | admin dashboard, course publishing |

## How it is built
- **Selenium WebDriver** with **pytest** (Python)
- **Page Object Model**: page classes in `src/pages/`, tests in `src/tests/`
- `src/base/web_driver_factory.py` creates the browser (Chrome, or headless Chrome)
- Custom logger and test status helper in `src/utilities/`
- **Allure** reports and JUnit XML output

## Jenkins pipeline (`Jenkinsfile.qa_tests`)
1. Check out the test code
2. Create a Python virtual environment and install the requirements
3. Run the tests in headless Chrome against the staging URL
4. Publish Allure and JUnit results, and send a status email
5. If the tests pass, trigger the `SUT-Deploy-Live` job

The pipeline currently runs the teacher sign-up suite; the full-suite command is in the
file, commented out.

## Run locally
The staging site on Render is no longer running, so run the application locally first
(see the application repository), then:

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
pytest src/tests --browser chrome --baseurl http://127.0.0.1:8000/
# headless:
pytest src/tests --browser chrome-headless --baseurl http://127.0.0.1:8000/
# report:
allure serve allure-results
```

## Author
Majd Kassem — QA engineer, Ph.D. student in Informatics at BME, Budapest.
