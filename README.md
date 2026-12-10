# TheWizard8k People & Phone Intelligence

A local dashboard for phone-number metadata, public-profile research and email verification. It integrates 20 tools with free access options and automatically runs the configured checks for the selected mode. The workspace streams results, keeps completed reports in the current browser and exports them to Excel.

[Technical documentation](docs/People%20and%20Phone%20Intelligence%20-%20Technical%20Documentation.docx)

## Run on Windows

Open PowerShell in this directory. If the local Python environment is already installed, start with the last command. For a fresh copy, use Python 3.12 or later.

~~~powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
if (-not (Test-Path .env)) { Copy-Item .env.example .env }
.\.venv\Scripts\python.exe app.py
~~~

Open [the dashboard](http://127.0.0.1:5051). For a different local port, pass `--port 5052` after app.py. Press Ctrl+C in the server terminal to stop the app.

Edit .env locally to enable the integrations that require credentials. The template lists the six variables. Restart the server after configuration changes. A configured key must still be accepted by its provider.

### Try an offline phone check

With the dashboard running, open a second PowerShell window and send a test request with an example number. This runs only the built-in numbering-plan check.

~~~powershell
$request = @{
    kind      = "phone"
    value     = "+12025550137"
    providers = @("check-01")
} | ConvertTo-Json -Compress

$options = @{
    Uri         = "http://127.0.0.1:5051/api/investigate"
    Method      = "Post"
    ContentType = "application/json"
    Body        = $request
}
(Invoke-WebRequest @options).Content
~~~

The response streams a start event, a provider result, and a completion event. The completion event contains the report.

## Search modes

| Mode | Input | Results |
| --- | --- | --- |
| Phone | International phone number or a Pakistani local number | Normalized number, validity, numbering region, carrier, line type and coverage details as available |
| People | Public name or username, with optional context | Candidate public profiles and references with links to their sources |
| Email | A supplied email address | Address validation, deliverability signals, mail routing and sender policy |

Phone metadata describes a number and its numbering plan. Carrier information can reflect the original allocation. People results are candidate records requiring corroboration. Email checks describe address-level or domain-level signals without verifying the identity of the person using it.

## Dashboard screenshots

### Phone investigation

The Phone form accepts a Pakistani local number or an international number with its country code.

![Phone investigation form with the Phone tab selected and an empty number field](docs/screenshots/phone-investigation.png)

### People investigation

The People form takes a public name or username and an optional organization or affiliation.

![People investigation form showing the public-name field and optional affiliation field](docs/screenshots/people-investigation.png)

### Email investigation

The Email form accepts an address for format and deliverability checks.

![Email investigation form with the Email tab selected and an example address placeholder](docs/screenshots/email-investigation.png)

### Saved reports

The Reports view starts empty. Investigations with successful results can be reopened or exported to Excel from this view.

![Reports view before any investigations have been saved](docs/screenshots/saved-reports.png)

## Integrated tools

Each row is a separate adapter. Six services have a free tier and require an API key. The other fourteen run with public API access or locally without a key. Free tiers and public endpoints have their own limits.

| Mode | Tool | Free access | Use |
| --- | --- | --- | --- |
| Phone | [Numbering Plan (libphonenumber)](https://github.com/google/libphonenumber) | Offline, no key | Local validity, number format and original carrier metadata. |
| Phone | [Veriphone](https://veriphone.io/docs) | Free tier, API key | Number validation, carrier and line type for supported numbers, including Pakistan. |
| Phone | [Numverify](https://numverify.com/pricing) | Free tier, API key | International number format, country, carrier and line type. |
| People | [Tavily](https://www.tavily.com/pricing) | Free tier, API key | Public web references and candidate profile links. |
| People | [GitHub](https://docs.github.com/en/rest/users/users#get-a-user) | Public API, no key | Public developer profile by exact username. |
| People | [Bluesky](https://endpoints.bsky.app/) | Public API, no key | Public profiles searched by handle or name. |
| People | [Wikipedia](https://www.mediawiki.org/wiki/API:REST_API/Reference) | Public API, no key | Articles and biographies from the public encyclopedia. |
| People | [Wikidata](https://www.wikidata.org/wiki/Wikidata:Data_access) | Public API, no key | Structured public records for people and related entities. |
| People | [Open Library](https://openlibrary.org/dev/docs/api/authors) | Public API, no key | Author records and references to published works. |
| People | [Crossref](https://www.crossref.org/documentation/retrieve-metadata/rest-api/) | Public API, no key | Publication metadata found through author search. |
| People | [OpenAlex](https://help.openalex.org/api/) | Public API, no key | Researcher records and public authorship metadata. |
| People | [Europe PMC](https://europepmc.org/RestfulWebService) | Public API, no key | Biomedical publications found through author search. |
| People | [Library of Congress](https://www.loc.gov/apis/additional-apis/linked-data-service/) | Public API, no key | Names and identifiers from the public authority catalog. |
| People | [Internet Archive](https://archive.org/advancedsearch.php) | Public API, no key | Public archive records found through creator search. |
| People | [iTunes Search](https://developer.apple.com/library/archive/documentation/AudioVideo/Conceptual/iTuneSearchAPI/) | Public API, no key | Public artist entries in Apple's catalog. |
| Email | [Hunter](https://help.hunter.io/en/articles/1970956-hunter-api) | Free tier, API key | Deliverability signals for a supplied email address. |
| Email | [BounceLayer](https://bouncelayer.com/docs/quickstart) | Free tier, API key | Mailbox deliverability and status signals. |
| Email | [Mailboxlayer](https://docs.apilayer.com/apilayer/docs/quickstart-guide-8) | Free tier, API key | Address format, DNS, and mailbox verification signals. |
| Email | [Google Public DNS](https://developers.google.com/speed/public-dns/docs/doh/json) | Public API, no key | Exchange records used for mail routing (MX). Sends only the domain. |
| Email | [Cloudflare DNS](https://developers.cloudflare.com/1.1.1.1/encryption/dns-over-https/make-api-requests/dns-json/) | Public API, no key | Sender Policy Framework records (SPF). Sends only the domain. |

## Data and reports

A search sends its input to applicable configured online checks. The offline numbering lookup runs locally, and DNS checks receive only the email domain. The dashboard displays generic check labels and links to matching public records. Saved reports live in the current browser. Clear reports removes them from that browser. Excel export creates Executive Summary and Check Details sheets.

The Flask app listens on the loopback address. Credentials stay in .env. Keep that file and generated reports out of repository uploads.
