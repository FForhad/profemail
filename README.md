# Academic Outreach Agent (`ProfEmail`)

An end-to-end graduate outreach automation system powered by **Python**, **Django**, **Google Sheets (`gspread`)**, **Google Gemini**, **Gmail API (OAuth 2.0)**, and **Gmail SMTP**.

`ProfEmail` uses a two-tab Google Sheet (`SearchProf` for discovery staging and `Professors List` for the full outreach pipeline) as its live database. It discovers fresh recruitment calls, enforces departmental concurrency locks with cooldowns, fetches verified recent publications from Google Scholar / Semantic Scholar / OpenAlex, drafts concise tailored emails grounded in your profile and skillsets, saves identical MIME drafts (with HTML signature and attachments) directly into your **Gmail Drafts** folder, and dispatches approved emails at each university's local morning start time.

---

## 🌟 Key Features

* **🔎 Automated Opportunity Discovery (`discover_profs`)**: Scans PhDFinder, EURAXESS, and direct LinkedIn post URLs (`--urls`, `--urls-file`) for fresh (`< 7` days old) recruitment calls, verifies 2025/2026 publications via OpenAlex, checks locks/duplicates across both `SearchProf` and `Professors List`, and stages `Pending` rows into `SearchProf`.
* **📊 Live Sheet Auditing (`sheet_status`)**: Summarizes row counts, status totals, per-country breakdown, active `Contact Group (Lock)` counts (respecting cooldown days), and unlocked draft-ready candidates across `Professors List` and `SearchProf` (with optional `--json`).
* **🔒 Concurrency & Cooldown Locking**: Prevents emailing multiple professors in the same department/lab simultaneously. Rows with `Researching`, `Needs Review`, or `Approved` hard-lock their `Contact Group (Lock)`, while `Applied` locks the group for `--cooldown-days` (default: `9` days).
* **📚 Verified Publication Scraping & LLM Drafting (`draft_next`)**: Scrapes Google Scholar (with `&sortby=pubdate`, prioritizing 2025/2026 papers) and falls back to Semantic Scholar when needed. Supports both standard cold outreach and active recruitment-call drafting (reading `Post Text` and `Notes`), auto-shortens drafts, computes a 1–10 fit score, and writes results back atomically.
* **✉️ Gmail App Draft Sync (`create_gmail_drafts`)**: Creates identical outreach drafts (same recipient, subject, body, styled HTML signature from `signature.html`, plain-text fallback from `signature.txt`, and PDFs from `attachments/`) directly in your **Gmail Drafts** folder via Gmail API OAuth, with built-in duplicate draft protection.
* **⏰ Timezone-Aware Scheduled Dispatch (`send_approved`)**: Resolves each professor's university timezone, schedules `Approved` emails for local workday start (`08:30` by default) with `--gap-minutes 2` regional staggering via Gmail SMTP, and updates `First Contact Date`, `Last Contact Date`, and `Pipeline Status -> Applied`.
* **👤 Profile & Workflow Driven**: Grounded in `PROFILE_INSTRUCTIONS.md`, `WORKFLOW_INSTRUCTIONS.md`, `SEARCH_PROF_INSTRUCTIONS.md`, and `SHEET_ORGANIZATION_INSTRUCTIONS.md` so both CLI scripts and AI coding agents follow identical rules.

---

## 🔄 End-to-End Pipeline

```mermaid
flowchart LR
    A[PhDFinder / EURAXESS / LinkedIn URLs] -->|discover_profs| B[Google Sheet: SearchProf]
    B -->|Graduate / Promote| C[Google Sheet: Professors List]
    B -->|draft_next| D[Scholar / Semantic Scholar + Gemini]
    C -->|draft_next| D
    E[PROFILE_INSTRUCTIONS.md] -->|Profile & Skillsets| D
    D -->|Writes Subject, Draft, Summary, Fit Score| B
    D -->|Status: Needs Review| C
    B & C -->|create_gmail_drafts| F[Gmail Drafts Folder]
    B & C -->|send_approved after Approval| G[Gmail SMTP Dispatch]
    H[attachments/ + signature.txt/.html] --> F
    H --> G
```

---

## 📂 Project Structure

```text
ProfEmail/
├── core/
│   ├── email_utils.py                   # Attachment loader, HTML/text signature merger, sheet helpers
│   ├── gmail_service.py                 # Gmail API OAuth2 authentication, draft listing & creation
│   ├── locking.py                       # Contact Group lock manager (Django model layer)
│   ├── services.py                      # Bidirectional Google Sheet <-> Django sync service
│   ├── tests.py                         # Unit tests
│   └── management/commands/
│       ├── sheet_status.py              # Live status, country & lock audit CLI
│       ├── discover_profs.py            # Fresh (<7d) opportunity discovery & staging into SearchProf
│       ├── draft_next.py                # Lock check -> Scholar scrape -> Gemini draft -> Sheet writeback
│       ├── create_gmail_drafts.py       # Sync Sheet drafts into Gmail Drafts via Gmail API OAuth
│       └── send_approved.py             # Timezone-aware SMTP dispatcher for Approved rows
├── outreach_system/
│   └── settings.py                      # .env loading, CANDIDATE_PROFILE, SMTP & Gmail API config
├── attachments/                         # Put ONLY the Resume & Transcript PDFs to attach to every email
├── signature.txt                        # Plain-text email signature (for text part / fallback)
├── signature.html                       # Styled HTML email signature paired with signature.txt
├── PROFILE_INSTRUCTIONS.md              # Candidate profile, publications, skillsets & writing rules
├── WORKFLOW_INSTRUCTIONS.md             # AI/human SOP for drafting outreach emails
├── SEARCH_PROF_INSTRUCTIONS.md          # SOP for LinkedIn discovery & SearchProf 12-col schema
├── SHEET_ORGANIZATION_INSTRUCTIONS.md   # SOP for sorting & maintaining Professors List (29 cols)
├── COMMANDS.md                          # Quick-reference cheat sheet of all CLI commands & flags
├── .env.example                         # Environment variable template
├── requirements.txt                     # Python dependencies
├── credentials.json                     # Google Service Account JSON for Sheets API (gitignored)
├── gmail_credentials.json               # Google OAuth 2.0 Desktop client JSON for Gmail API (gitignored)
└── token.json                           # Cached Gmail OAuth user token (auto-created, gitignored)
```

---

## 🚀 Step-by-Step Setup

### 1. Clone & Create Virtual Environment

Requires **Python 3.10+**.

```bash
git clone https://github.com/FForhad/profemail.git
cd profemail

python3 -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python manage.py migrate
```

---

### 2. Prepare Your Google Sheet (2 Worksheets)

Create a Google Sheet with one or both tabs depending on your workflow:

1. **`Professors List` (29-column production pipeline)** — defined in [`SHEET_ORGANIZATION_INSTRUCTIONS.md`](SHEET_ORGANIZATION_INSTRUCTIONS.md). Essential headers used by the CLI:
   * Required inputs: `Professor Name`, `University`, `Country`, `Department/Lab`, `Contact Group (Lock)`, `Priority`, `Professor Email`, `Google Scholar URL` (or `Professor Profile URL`), `Pipeline Status` (set to `Pending` for new candidates), `Target Timezone` (optional hint).
   * Auto-filled by `draft_next`: `LLM Research Summary`, `LLM Fit Score (1-10)`, `Email Subject`, `Email Draft`, `Pipeline Status` (`Needs Review`).
   * Auto-filled by `send_approved`: `First Contact Date`, `Last Contact Date`, `Pipeline Status` (`Applied`).
2. **`SearchProf` (12-column discovery & staging buffer)** — defined in [`SEARCH_PROF_INSTRUCTIONS.md`](SEARCH_PROF_INSTRUCTIONS.md):
   * Columns A–L: `Professor Name`, `University`, `Country`, `Department/Lab`, `Contact Group (Lock)`, `Professor Email`, `Google Scholar / Profile URL`, `Post Age (Days)`, `Email Draft`, `Status` (`Pending`, `Needs Review`, `Approved`, `Promoted`, `Discarded`), `Notes`, `Post Text`.

---

### 3. Build Your `.env` File & Obtain All Credentials in Detail

Create `.env` from the template:

```bash
cp .env.example .env
```

Below is the complete `.env` reference followed by exact instructions to obtain every key and JSON credential file.

```env
# 1. Google Sheets Configuration
GOOGLE_SHEET_KEY=your_google_sheet_id_here
GOOGLE_SHEET_URL=https://docs.google.com/spreadsheets/d/your_google_sheet_id_here/edit
GOOGLE_SHEET_NAME=Professors List
GOOGLE_APPLICATION_CREDENTIALS=credentials.json

# 2. Gemini LLM API Configuration
GEMINI_API_KEY=your_gemini_api_key_here
GEMINI_MODEL=gemini-2.5-flash

# 3. Email / SMTP Configuration (used by send_approved)
EMAIL_HOST=smtp.gmail.com
EMAIL_PORT=587
EMAIL_USE_TLS=True
EMAIL_HOST_USER=your_personal_email@gmail.com
EMAIL_HOST_PASSWORD=your_16_character_google_app_password
DEFAULT_FROM_EMAIL="Your Full Name <your_personal_email@gmail.com>"

# 4. Gmail API OAuth Configuration (used by create_gmail_drafts)
GMAIL_CREDENTIALS_FILE=gmail_credentials.json
GMAIL_TOKEN_FILE=token.json
```

> [!NOTE]
> * `GOOGLE_SHEET_KEY` is the ID between `/d/` and `/edit` in your sheet URL. Setting both `GOOGLE_SHEET_KEY` and `GOOGLE_SHEET_URL` ensures all commands (`draft_next`, `discover_profs`, `sheet_status`, `create_gmail_drafts`, `send_approved`) resolve your spreadsheet cleanly.
> * `draft_next` also checks `OPENAI_API_KEY` as a fallback if `GEMINI_API_KEY` is absent, though Gemini (`google-genai`) is the primary backend.

#### A. How to Get `credentials.json` (Google Sheets Service Account)
Used by `gspread` to read and update your spreadsheet automatically.
1. Open [Google Cloud Console](https://console.cloud.google.com/) and create or select a project (e.g., `ProfEmail`).
2. Go to **APIs & Services > Library**, search for **Google Sheets API**, and click **Enable**. *(Optional: also enable **Google Drive API** if you ever open sheets by title instead of URL/ID).*
3. Go to **APIs & Services > Credentials > + Create Credentials > Service Account**.
4. Give it a name (e.g., `sheet-agent`), click **Create and Continue**, then **Done**.
5. Click the newly created Service Account -> **Keys** tab -> **Add Key > Create new key > JSON**.
6. Save the downloaded JSON file in the project root as `credentials.json`.
7. Open `credentials.json`, copy the `"client_email"` value (e.g., `sheet-agent@project-id.iam.gserviceaccount.com`), open your Google Sheet, click **Share**, paste that email, set role to **Editor**, and share.

#### B. How to Get `GEMINI_API_KEY`
Used by `draft_next` (research summary, fit score, email draft, auto-shortening) and `discover_profs` (keyword/drafting integration).
1. Sign in to [Google AI Studio](https://aistudio.google.com/).
2. Click **Get API key > Create API key** and select a Google Cloud project.
3. Copy the key into `GEMINI_API_KEY` in `.env`.
4. Set `GEMINI_MODEL` to an active model available to your key (for example `gemini-2.5-flash` or `gemini-1.5-flash`).

#### C. How to Get `EMAIL_HOST_PASSWORD` (16-Character Gmail App Password for `send_approved`)
Google blocks regular account passwords for SMTP. You must generate an App Password:
1. Go to your [Google Account Security](https://myaccount.google.com/security) page and ensure **2-Step Verification** is turned **ON**.
2. Visit [App Passwords](https://myaccount.google.com/apppasswords) (or search "App passwords" in Google Account settings).
3. Enter an app name (e.g., `ProfEmail SMTP`) and click **Create**.
4. Copy the 16-character password (remove spaces if desired) into `EMAIL_HOST_PASSWORD` in `.env`, set `EMAIL_HOST_USER` to your Gmail address, and set `DEFAULT_FROM_EMAIL="Your Full Name <your_email@gmail.com>"`.

#### D. How to Get `gmail_credentials.json` & `token.json` (Gmail API OAuth for `create_gmail_drafts`)
A Service Account (`credentials.json`) **cannot** access a personal `@gmail.com` mailbox. `create_gmail_drafts` requires a separate **OAuth 2.0 Desktop App** client (`gmail_credentials.json`) using scope `https://www.googleapis.com/auth/gmail.compose`:
1. In [Google Cloud Console](https://console.cloud.google.com/), go to **APIs & Services > Library**, search for **Gmail API**, and click **Enable**.
2. Go to **APIs & Services > OAuth consent screen** (or **Google Auth Platform > Audience**):
   * Choose **External** (unless using Google Workspace).
   * Fill in the required app name and support/developer email.
   * Under **Test users**, click **+ Add users** and add the exact `@gmail.com` address you will create drafts in.
3. Go to **APIs & Services > Credentials > + Create Credentials > OAuth client ID**.
4. Select **Application type: Desktop app**, name it (e.g., `ProfEmail Gmail Drafts`), and click **Create**.
5. Download the JSON file and save it in the project root as `gmail_credentials.json`.
6. Authenticate once in your browser to generate `token.json`:
   ```bash
   python manage.py create_gmail_drafts --auth-only
   ```
   *(On a headless machine, pass `--no-browser` and open the printed URL manually.)*

> [!WARNING]
> **If `token.json` expires or is revoked (`invalid_grant: Token has been expired or revoked.`)**:
> Google Cloud OAuth apps in **Testing** mode issue refresh tokens that expire after **7 days** (or immediately if revoked). When `create_gmail_drafts` fails with `RefreshError: ('invalid_grant: Token has been expired or revoked.', ...)`, delete the stale token file and re-authenticate:
> ```bash
> rm token.json
> python manage.py create_gmail_drafts --auth-only
> ```

---

### 4. Prepare the `attachments/` Folder (Which Files to Keep)

Both `create_gmail_drafts` and `send_approved` use `load_attachments()` in [`core/email_utils.py`](core/email_utils.py#L19-L28):
* It scans `attachments/` (or `--attachments-dir <path>`), **ignores hidden dotfiles** (names starting with `.`), sorts files **alphabetically by filename**, and attaches **every visible file** found in that directory to **every** draft/email.

#### Which Files to Keep in `attachments/`
1. **Keep ONLY your core application PDFs** that match what your emails promise (`"I have attached my resume and academic transcript for your review"`):
   * **Resume / Academic CV**: e.g. `FirstLast_Resume.pdf` (1–2 pages, clean filename, no spaces).
   * **Academic Transcript**: e.g. `BS_Transcript.pdf` (or consolidated official/unofficial transcript PDF).
2. **Do NOT leave extra files in `attachments/`**:
   * Remove older resume versions, `notes.txt`, `.docx` drafts, cover letters, or professor-specific documents—`load_attachments()` attaches **all** non-hidden files in the folder to every outgoing email.
   * If a specific professor requests an extra document (e.g., a Research Statement or Writing Sample), either attach it manually in Gmail Drafts after running `create_gmail_drafts`, or use a separate temporary directory with `--attachments-dir`.
3. **PDF Optimization & Git Safety**:
   * Keep combined attachment size under **5–10 MB** (Gmail's hard limit is 25 MB; smaller PDFs avoid slow uploads and spam-filter penalties).
   * `attachments/*.pdf` is already ignored in [`.gitignore`](.gitignore) so your personal documents are not committed to Git.

---

## 🎨 How to Personalize ProfEmail for Yourself & Your Skillsets

When adapting this repository for a different applicant, degree level, or skillset, update **all** of the following files so your attachments, signatures, LLM prompts, keyword filters, and SOP documents stay 100% consistent:

| What to Personalize | File(s) | Exact Things to Change |
| :--- | :--- | :--- |
| **1. Attachments** | `attachments/` | Replace existing PDFs with your own `<YourName>_Resume.pdf` and `<Degree>_Transcript.pdf`. Keep only files every professor should receive. |
| **2. Email Signatures** | [`signature.txt`](signature.txt) & [`signature.html`](signature.html) | Update your name, degree, university, country, portfolio URL, GitHub URL, phone, and email. Keep the `.txt` and `.html` filenames matching (e.g., `signature.txt` + `signature.html`) because `load_signatures()` automatically pairs `signature_path.with_suffix(".html")`. |
| **3. Candidate Profile & Skillsets** | [`PROFILE_INSTRUCTIONS.md`](PROFILE_INSTRUCTIONS.md) | **Primary LLM context** read directly by `draft_next`. Update Sections 1–14 with your name, current role/positioning, education/CGPA/thesis, primary research interests & skillsets, peer-reviewed publications/projects, industry/teaching experience, technical stack, target degrees by country, intake term, and email subject template. |
| **4. Django Profile & Subject Defaults** | [`outreach_system/settings.py`](outreach_system/settings.py#L135-L157) | Update `CANDIDATE_PROFILE` (`name`, `email`, `positioning`, `background`, `interests`). `create_gmail_drafts` uses `CANDIDATE_PROFILE["name"]` in the `From` header when `DEFAULT_FROM_EMAIL` is not set. |
| **5. Sign-Off & Subject Helpers** | [`core/email_utils.py`](core/email_utils.py#L9-L88) | Update `SIGN_OFF_PATTERNS` with your full name (so `strip_signoff` and `merge_signature` prevent duplicate closings) and update the fallback subject string in `extract_subject_and_body()`. |
| **6. LLM Prompt & Fallback Templates** | [`core/management/commands/draft_next.py`](core/management/commands/draft_next.py) | Currently contains `"Forhad Uddin Ahmed"` and his AI/ML/XAI/Software Engineering positioning in `DEFAULT_PROFILE`, `_shorten_email_draft`, `_generate_llm_content`, and fallback subject/body strings. Replace those with your name, positioning, and core skillsets (or read dynamically from `CANDIDATE_PROFILE`). |
| **7. Discovery Keywords & Degree Filter** | [`core/management/commands/discover_profs.py`](core/management/commands/discover_profs.py#L23-L163) | Update `DEFAULT_FIELDS`, `DEFAULT_SEARCH_KEYWORDS`, and `RELEVANT_KEYWORDS` to match your research skillsets/domain. By default non-USA listings filter for Master's/MSc/RA-compatible roles unless `--include-phd-non-usa` is passed. |
| **8. Workflow & Agent SOP Files** | [`WORKFLOW_INSTRUCTIONS.md`](WORKFLOW_INSTRUCTIONS.md), [`SEARCH_PROF_INSTRUCTIONS.md`](SEARCH_PROF_INSTRUCTIONS.md), [`SHEET_ORGANIZATION_INSTRUCTIONS.md`](SHEET_ORGANIZATION_INSTRUCTIONS.md), `*_PROFESSOR_DISCOVERY_INSTRUCTIONS.md` | Keep all SOP documents aligned with your updated name, skillsets, LinkedIn search queries, degree targets, intake term, and local timezone column naming (`Preferred Send Day/Time(BDTime)` in the 29-column schema). |

---

## ⚙️ Usage & Daily Workflow

Always activate your virtual environment first:

```bash
source .venv/bin/activate
```

### Step 1: Audit Sheet Status & Locks (`sheet_status`)

```bash
# Inspect status counts, country breakdown, active locks, and draft-ready rows across both sheets
python manage.py sheet_status

# Filter by country or test a custom cooldown window
python manage.py sheet_status --country USA --cooldown-days 9

# Output machine-readable JSON
python manage.py sheet_status --json
```

### Step 2: Discover Fresh Opportunities (`discover_profs`)

```bash
# Dry-run preview of fresh (<7 days) openings from PhDFinder + EURAXESS
python manage.py discover_profs --dry-run --limit 5

# Stage up to 5 candidates into SearchProf with custom skillset keywords
python manage.py discover_profs --extra-keywords "explainable ai,llm,healthcare ai" --limit 5

# Stage directly from LinkedIn post URLs (or a file of URLs)
python manage.py discover_profs --urls "https://www.linkedin.com/posts/..."
python manage.py discover_profs --urls-file linkedin_urls.txt

# Discover, stage into SearchProf, AND draft immediately
python manage.py discover_profs --limit 3 --draft
```

### Step 3: Scrape Publications & Draft Emails (`draft_next`)

```bash
# Draft the next 1 eligible professor in Professors List
python manage.py draft_next

# Draft up to 5 professors in SearchProf for a specific country
python manage.py draft_next --worksheet "SearchProf" --country USA --limit 5

# Process a specific row range in Professors List with custom cooldown days
python manage.py draft_next --start-row 178 --max-row 250 --cooldown-days 14 --limit 3
```

### Step 4: Save Drafts to Gmail App (`create_gmail_drafts`)

Review the generated drafts in your sheet, then push them (with `attachments/` and `signature.html`) into your **Gmail Drafts** folder for manual inspection or sending from Gmail:

```bash
# Preview which drafts would be created without calling Gmail API
python manage.py create_gmail_drafts --worksheet "SearchProf" --status "Needs Review" --dry-run

# Create Gmail drafts for Needs Review rows in SearchProf
python manage.py create_gmail_drafts --worksheet "SearchProf" --status "Needs Review"

# Create Gmail drafts for Approved rows in Professors List (limit 5)
python manage.py create_gmail_drafts --status "Approved" --limit 5
```

### Step 5: Preview & Dispatch Approved Emails (`send_approved`)

Once you mark vetted rows as `Approved` in your Google Sheet, dispatch them via Gmail SMTP:

```bash
# Preview calculated university-local 08:30 AM send timetable (no emails sent)
python manage.py send_approved --schedule-plan
python manage.py send_approved --worksheet "SearchProf" --schedule-plan --status "Needs Review"

# Dry-run scheduled dispatch
python manage.py send_approved --worksheet "SearchProf" --schedule --dry-run

# Live scheduled dispatch daemon (08:30 AM university local time, 2-min stagger per region)
python manage.py send_approved --worksheet "SearchProf" --schedule

# Immediate send for a single approved row
python manage.py send_approved --worksheet "SearchProf" --row 40
```

For the complete flag reference for every command, see [`COMMANDS.md`](COMMANDS.md).

---

## 🧪 Running Tests

```bash
python manage.py test
```

---

## 🛠️ Troubleshooting

<details>
<summary><b>1. <code>invalid_grant: Token has been expired or revoked.</code> in <code>create_gmail_drafts</code></b></summary>

* Cause: Cached credentials in `token.json` expired (Google Cloud OAuth apps in **Testing** mode expire refresh tokens after 7 days) or were revoked.
* Fix: Delete `token.json` and re-authenticate in your browser:
  ```bash
  rm token.json
  python manage.py create_gmail_drafts --auth-only
  ```
</details>

<details>
<summary><b>2. <code>gmail_credentials.json</code> vs <code>credentials.json</code> confusion</b></summary>

* `credentials.json` is a **Service Account** key used ONLY for **Google Sheets** (`gspread`).
* `gmail_credentials.json` is an **OAuth 2.0 Desktop App** client secret used ONLY for **Gmail API** (`create_gmail_drafts`) on personal `@gmail.com` accounts.
</details>

<details>
<summary><b>3. <code>gspread.exceptions.SpreadsheetNotFound</code> or Permission Denied</b></summary>

* Open `credentials.json`, copy `client_email`, and share your Google Sheet with that email as **Editor**.
* Confirm `GOOGLE_SHEET_URL` and `GOOGLE_SHEET_KEY` in `.env` match your spreadsheet.
</details>

<details>
<summary><b>4. <code>No eligible professors found</code> in <code>draft_next</code></b></summary>

* Run `python manage.py sheet_status` to check how many rows are `Pending` and whether their `Contact Group (Lock)` is currently locked by `Researching`, `Needs Review`, `Approved`, or a recent `Applied` row within `--cooldown-days` (default: 9).
</details>

<details>
<summary><b>5. SMTP Authentication Error in <code>send_approved</code></b></summary>

* Ensure **2-Step Verification** is enabled on your Google Account and `EMAIL_HOST_PASSWORD` is a **16-character Google App Password**, not your normal Gmail login password.
</details>

---

## 📄 License

Distributed under the MIT License. See [`LICENSE`](LICENSE) for details.
