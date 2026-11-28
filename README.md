# OWASP ZAP VAPT Automation

![Python](https://img.shields.io/badge/Python-3.10%2B-blue)
![OWASP ZAP](https://img.shields.io/badge/OWASP%20ZAP-2.16.1-00549E)
![Flask](https://img.shields.io/badge/Backend-Flask-black)
![Platform](https://img.shields.io/badge/Platform-Debian%20%7C%20Ubuntu-lightgrey)

A Python- and Flask-based automation framework for conducting **authorized web application security assessments** using OWASP ZAP. It provides separate Black-Box and Gray-Box scanning entry points, centralized scan orchestration, report generation, and configurable notifications.

> **Security and authorization notice:** Use this tool only against applications you own or have explicit written permission to test. Active scans send attack-like requests and may affect application availability or data. Use approved test accounts, targets, and scan windows.

## Features

- **Black-Box scanning:** Assess an authorized target without supplied application credentials.
- **Gray-Box scanning:** Configure form-based authentication and a dedicated ZAP user for authenticated assessments.
- **Automated discovery and testing:** Traditional Spider, AJAX Spider, passive scanning, and active scanning.
- **Multiple report formats:** Generate HTML, CSV, XML, and JSON reports.
- **Notifications:** Optional SMTP email delivery and Google Chat webhook notifications for scan events.
- **REST API:** Flask endpoints to start scans and check job status.
- **API protection:** Bearer-token authentication for scan endpoints.
- **Target safeguards:** Explicit hostname allowlisting, HTTPS-by-default behavior, private-address protection, and one-scan-at-a-time locking.
- **CI checks:** GitHub Actions workflow for Python compilation, unit tests, and setup-script syntax validation.

## Technology Stack

- Python 3.10+
- Flask
- OWASP ZAP 2.16.1
- Java 17+
- Firefox and Xvfb (for browser-driven AJAX Spider operation)
- SMTP and Google Chat webhooks (optional)
- GitHub Actions and pytest

## Project Structure

```text
OWASP-ZAP-VAPT-Automation/
├── blackbox_scanner.py
├── graybox_scanner.py
├── zap-setup.sh
├── requirements.txt
├── requirements-dev.txt
├── .env.example
├── .github/
│   └── workflows/
│       └── checks.yml
├── tests/
│   ├── test_api.py
│   └── test_notifications.py
└── src/
    ├── api.py
    ├── config.py
    ├── notifications.py
    └── scanner.py
```

## Prerequisites

- Debian or Ubuntu Linux
- Python 3.10 or newer
- Java 17 or newer
- Internet/network access to the approved target
- Optional SMTP credentials and a Google Chat incoming webhook

The included setup script installs the required Java, Firefox, Xvfb, Python tooling, and OWASP ZAP dependencies on Debian/Ubuntu.

## Installation

```bash
git clone https://github.com/<YOUR_USERNAME>/OWASP-ZAP-VAPT-Automation.git
cd OWASP-ZAP-VAPT-Automation

chmod +x zap-setup.sh
./zap-setup.sh

cp .env.example .env
```

Edit `.env` and configure the required values. Generate separate random values for `ZAP_API_KEY` and `VAPT_API_TOKEN`:

```bash
python3 -c "import secrets; print(secrets.token_urlsafe(32))"
```

Do not commit `.env` or share API keys, SMTP passwords, or webhook URLs.

### Important Configuration

| Variable | Purpose |
|---|---|
| `ZAP_PATH` | Path to the OWASP ZAP launcher |
| `ZAP_HOST`, `ZAP_PORT` | Local ZAP daemon host and port |
| `ZAP_API_KEY` | Key used to access the ZAP API |
| `VAPT_API_TOKEN` | Bearer token for this Flask API |
| `VAPT_ALLOWED_HOSTS` | Comma-separated allowlist of authorized target hostnames |
| `VAPT_ALLOW_PRIVATE_TARGETS` | Enables approved private/internal targets when explicitly set |
| `VAPT_ALLOW_HTTP` | Allows HTTP targets when explicitly enabled |
| `SMTP_USER`, `SMTP_PASS` | Optional SMTP sender credentials |
| `EMAIL_HTML_CSV` | Recipients for HTML and CSV reports |
| `EMAIL_ALL_FILES` | Recipients for all supported report formats |
| `GCHAT_WEBHOOK` | Optional Google Chat incoming webhook |
| `REPORTS_DIR` | Directory used to store generated reports |

Target allowlisting is mandatory. Keep the allowlist restricted to approved hostnames. Private/internal targets and HTTP should remain disabled unless explicitly approved for the assessment.

## Running the Scanner

Activate the virtual environment created by the setup script:

```bash
source .venv/bin/activate
```

Run only one scanner process at a time. Both scanner entry points use the configured API host and port (default: `127.0.0.1:6969`).

### 1. Black-Box Scan

Start the Black-Box API:

```bash
python blackbox_scanner.py
```

Submit a scan request:

```bash
curl --fail-with-body -X POST http://127.0.0.1:6969/scan \
  -H "Authorization: Bearer YOUR_VAPT_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://your-authorized-test-app.example"}'
```

The API returns a `job_id`. Use it to check scan progress:

```bash
curl --fail-with-body \
  -H "Authorization: Bearer YOUR_VAPT_API_TOKEN" \
  http://127.0.0.1:6969/scan/YOUR_JOB_ID
```

### 2. Gray-Box Scan

Stop the Black-Box process and start the Gray-Box API:

```bash
python graybox_scanner.py
```

Submit a request using an approved test account:

```bash
curl --fail-with-body -X POST http://127.0.0.1:6969/scan \
  -H "Authorization: Bearer YOUR_VAPT_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "url": "https://your-authorized-test-app.example",
    "auth": {
      "login_url": "https://your-authorized-test-app.example/login",
      "username": "approved-test-user",
      "password": "REPLACE_WITH_TEST_PASSWORD",
      "username_field": "username",
      "password_field": "password",
      "logged_in_regex": "dashboard",
      "logged_out_regex": "login"
    }
  }'
```

Do not use real user credentials. The login URL must use the same scheme and hostname as the target. Gray-Box authentication setup failure stops the scan rather than silently changing it to a Black-Box scan.

### Health Check

```bash
curl http://127.0.0.1:6969/health
```

The health endpoint returns basic service status and is intentionally unauthenticated.

## Reports and Notifications

The scanner supports the following report formats:

- HTML
- CSV
- XML
- JSON

Reports are stored in the configured reports directory. Optional SMTP settings can send HTML/CSV reports to one recipient group and all four formats to another. A configured Google Chat webhook can send scan-start and scan-completion notifications.

## Tests and CI

Run the development checks locally:

```bash
pip install -r requirements-dev.txt
python -m compileall -q blackbox_scanner.py graybox_scanner.py src tests
pytest -q
bash -n zap-setup.sh
```

GitHub Actions runs these checks on pushes and pull requests.

## Responsible Use

- Obtain written authorization before scanning.
- Use a dedicated test environment and test credentials.
- Keep target allowlists narrow and review scan scope before execution.
- Treat generated reports as sensitive security information.
- Never commit `.env`, API keys, passwords, webhook URLs, or customer data.
- Do not expose the Flask development server directly to the public internet.

## License

Add a license only after confirming that you have the right to distribute and license all code and included materials.
