<div align="center">

# GSA 2026–27 | Automation Toolkit

**One toolkit. Three independent workflows.**

A Python-based toolkit for managing Google Student Ambassador event workflows, participant data, and personalized certificates.

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-Browser%20Automation-2EAD33)
![Pillow](https://img.shields.io/badge/Pillow-Image%20Processing-blue)
![CSV](https://img.shields.io/badge/Data-CSV-orange)

[Getting Started](#getting-started) · [Modules](#modules) · [Configuration](#configuration) · [Troubleshooting](#troubleshooting)

</div>

## Overview

The toolkit separates GSA workflows into three modules, each with its own configuration and CSV input. It is designed to reduce repetitive administrative work and support authorized participant-data processing.

| Module | Purpose | Entry points |
| --- | --- | --- |
| **Product Trials** | Pre-survey and participant feedback workflows | `pre.py`, `main.py` |
| **Product Understanding** | Pre-survey and post-survey workflows | `pre.py`, `post.py`, `run_all.py` |
| **Certificates** | Personalized certificate generation and email delivery | `send_certificates.py` |

## Getting Started

**Requirements:** Python 3.10+, pip, and Playwright Chromium.

Clone the repository and install the dependencies:

```bash
git clone https://github.com/bhavnoor6116/GSA2026.git
cd GSA2026
python -m pip install -r requirements.txt
python -m playwright install chromium
```

Before running a module, prepare its local `config.json` and CSV input. Keep credentials and participant data outside public version control.

## Project Structure

```text
GSA2026/
├── Product-Trials/
│   ├── config.json
│   ├── pre.py
│   ├── main.py
│   ├── producttrialsurvey/
│   │   ├── pre.py
│   │   └── people.csv
│   └── producttrialfeedback/
│       ├── main.py
│       └── response.csv
├── product-understanding/
│   ├── config.json
│   ├── people.csv
│   ├── pre.py
│   ├── post.py
│   └── run_all.py
├── Certificate/
│   ├── config.json
│   ├── certificate_template.jpg
│   ├── participants.csv
│   └── send_certificates.py
├── requirements.txt
└── README.md
```

The configuration and CSV files shown above are local inputs and may need to be created separately. Generated logs and output folders are not shown.

## Configuration

The two survey modules use an `ambassador` section for identity details and a `run_settings` section for execution preferences. Example common settings:

```json
{
  "ambassador": {
    "name": "Your Name",
    "email": "you@example.com",
    "gid": "YOUR_GID"
  },
  "run_settings": {
    "start_from_person": 1,
    "max_people": 0,
    "headless": false,
    "slow_mo_ms": 30,
    "max_attempts": 3,
    "page_timeout_ms": 90000
  }
}
```

Merge these sections into the relevant module's configuration, retaining its other required settings.

| Setting | Meaning |
| --- | --- |
| `start_from_person` | Starting participant position |
| `max_people` | Maximum participants to process; `0` means all rows |
| `headless` | Run Chromium without a visible window when `true` |
| `slow_mo_ms` | Delay between browser operations, in milliseconds |
| `max_attempts` | Maximum retry attempts |
| `page_timeout_ms` | Page timeout, in milliseconds |

## Modules

### 01 · Product Trials

**Directory:** `Product-Trials/`

This module handles two separate workflows: product trial pre-survey and participant feedback.

#### Prepare configuration

Open `Product-Trials/config.json`. In addition to the common configuration sections, the `defaults` section contains the following fields:

| Category | Configuration keys |
| --- | --- |
| Academic information | `college_name`, `year_of_study`, `branch` |
| Location | `state`, `city` |
| Game concept | `game_idea_concept` |
| Supporting links | `gemini_chat_link`, `google_doc_link`, `nano_banana_link` |

Defaults should only be used for genuinely shared, accurate information. Participant-specific ideas, links and feedback must reflect the participant's actual work and responses.

#### Prepare input files

**Pre-survey:** `Product-Trials/producttrialsurvey/people.csv`

```csv
Full Name,Gmail
Example Participant,participant@example.com
```

The original workflow also supports a headerless two-column pre-survey CSV.

**Feedback:** `Product-Trials/producttrialfeedback/response.csv`

Required input layout (preserve the column names):

```csv
Full Name,College/University Name,College Website,Year of study,Gmail,Phone Number,What is your Game Idea Concept,Share the link to your Gemini chat where you brainstormed your Dream Game,Google Document Link,Nano Banana Generation Link
```

Use verified participant information in each row. Check the configuration for fallback values before processing missing fields.

#### Run

From the repository root:

```bash
cd Product-Trials
python pre.py
python main.py
```

The first command runs the pre-survey workflow; the second runs participant feedback. These scripts may also be run separately from their corresponding subdirectories.

### 02 · Product Understanding

**Directory:** `product-understanding/`

Both pre-survey and post-survey workflows share `config.json` and `people.csv`.

| Workflow | Form |
| --- | --- |
| Pre-survey | [Product Understanding Pre](https://productunderstandingpre.geministudentambassador.com/) |
| Post-survey | [Product Understanding Post](https://productunderstandingpost.geministudentambassador.com/) |

#### Prepare configuration and participant input

The configuration includes the common `ambassador` and `run_settings` sections, together with the `product_understanding_pre` and `product_understanding_post` sections.

The pre-survey covers exam platforms, AI study tools, usage frequency, confidence ratings and the perception matrix. The post-survey covers feature awareness, usefulness, future use, preferred tools and confidence ratings. These are participant responses, not administrative defaults; use the workflow only when the recorded answers are authentic and authorized.

Save the participant list at `product-understanding/people.csv`:

```csv
Full Name,Gmail
Example Participant,participant@example.com
```

#### Run

From the repository root:

```bash
cd product-understanding
python run_all.py
```

| Menu option | Action |
| --- | --- |
| `1` | Pre-survey only |
| `2` | Post-survey only |
| `3` | Both workflows sequentially: pre-survey followed by post-survey |

Alternatively, run `python pre.py` or `python post.py` individually from this module's directory.

### 03 · Certificate Studio

**Directory:** `Certificate/`

Create personalized certificates using a shared template, event date and signature, with the participant name taken from the CSV. Certificates can be generated locally or sent individually by email.

#### Prepare configuration

Update the following fields in `Certificate/config.json`:

| Field | Purpose |
| --- | --- |
| `certificate.date` | Event date printed on certificates |
| `certificate.signature_text` | Text-based signature |
| `certificate.signature_image` | Optional path to a signature image, e.g. `signature.png` |
| `email.sender_email` | Sender's Gmail address |
| `email.app_password` | Google App Password for email delivery |

To enable Gmail delivery, turn on [2-Step Verification](https://myaccount.google.com/security), then create an app password in [Google App Passwords](https://myaccount.google.com/apppasswords), if available for your account. Store it only in your local configuration.

#### Prepare recipients

Save eligible recipients in `Certificate/participants.csv`:

```csv
Full Name,Gmail
Example Participant,participant@example.com
```

#### Run

From the repository root:

```bash
cd Certificate
python send_certificates.py
```

The interactive menu is the standard entry point. Direct CLI commands are also available:

| Command | Action |
| --- | --- |
| `python send_certificates.py --preview "Example Participant"` | Preview a personalized certificate |
| `python send_certificates.py --generate-only` | Generate certificates locally without sending |
| `python send_certificates.py --send` | Generate and email certificates individually |
| `python send_certificates.py --reset-log` | Clear the delivery log for a new batch |

> Preview a certificate and verify the recipient list before sending. Only issue certificates to eligible participants.

## CSV Reference

| Workflow | Input file |
| --- | --- |
| Product Trials — Pre-survey | `Product-Trials/producttrialsurvey/people.csv` |
| Product Trials — Feedback | `Product-Trials/producttrialfeedback/response.csv` |
| Product Understanding — Pre and Post | `product-understanding/people.csv` |
| Certificates | `Certificate/participants.csv` |

Export from Excel using **Save As → CSV UTF-8 (Comma delimited)** or from Google Sheets using **File → Download → Comma Separated Values (.csv)**. Ensure the CSV contains at least one participant row and close it in Excel before running the script.

## Progress & Recovery

The toolkit records successful processing in module-specific CSV logs:

| Workflow | Progress log |
| --- | --- |
| Product Trial Pre-survey | `Product-Trials/producttrialsurvey/submitted_pre.csv` |
| Product Trial Feedback | `Product-Trials/producttrialfeedback/submitted_feedback.csv` |
| Product Understanding Pre | `product-understanding/submitted_pre.csv` |
| Product Understanding Post | `product-understanding/submitted_post.csv` |
| Certificate delivery | `Certificate/sent_certificates.csv` |

To resume an interrupted run, retain its progress log and rerun the same command. Previously recorded successful entries are skipped according to the documented workflow. Archive logs before starting an independent new batch, and avoid duplicate submissions or emails.

## Troubleshooting

| Problem | Resolution |
| --- | --- |
| No valid name and email rows | Verify CSV headers and participant rows. |
| File locked / `PermissionError` | Close the CSV in Excel or another program. |
| Chromium does not launch | Run `python -m playwright install chromium`. |
| Gmail credentials not configured | Verify the sender email and local app password. |
| Browser window is not visible | Set `headless` to `false`. |
| Need to resume from a specific row | Review `start_from_person` and the progress log. |

## Security & Responsible Use

- Do not publish real Gmail app passwords, private configuration files, participant CSV files, screenshots containing personal data, or submission logs.
- Use only genuine participant responses, authorized form workflows and accurate certificate records. Follow the applicable GSA program guidelines and obtain permission before processing participant information.
- Review the local `.gitignore` before pushing changes to GitHub.

## Maintainer

**Bhavnoor Singh**

[GitHub](https://github.com/bhavnoor6116) · [LinkedIn](https://www.linkedin.com/in/bhavnoor-singh/) · [Email](mailto:bhavnoor6116@gmail.com)

---

<div align="center">

Built with Python for organized, responsible student event workflows.

</div>
