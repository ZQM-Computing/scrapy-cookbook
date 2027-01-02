# Installation and runtime prerequisites

## Supported example

The first spider pins Scrapy 2.19.0 in `examples/01-first-spider/requirements.txt` and requires Python 3.11 or newer.

Linux/macOS:

```bash
python3.11 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r examples/01-first-spider/requirements.txt
scrapy version
scrapy runspider examples/01-first-spider/spider.py -O products.json
python -m unittest discover -s examples/01-first-spider -p 'test_*.py' -v
```

Windows PowerShell:

```powershell
py -3.11 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r examples/01-first-spider/requirements.txt
scrapy version
scrapy runspider examples/01-first-spider/spider.py -O products.json
python -m unittest discover -s examples/01-first-spider -p 'test_*.py' -v
```

The educational spider is bounded to five pages, uses a one-second per-domain delay and AutoThrottle, and respects robots.txt. Those limits do not grant permission to scrape; verify target terms and robots policy before each run. Tests use synthetic fixtures and do not contact the target. Run in a disposable directory and remove only the generated `products.json` after review.

PostgreSQL export/restore is a separate integration and must use a disposable database.

**Status: pinned Scrapy example installation and bounded crawl documented; broader pipeline integrations remain separate validation gates.**


## CI runner safety boundary

The current `examples.yml` workflow triggers on `pull_request` and runs all jobs on `[self-hosted, Linux, X64, zqm-linux]`. The PostgreSQL job starts a service container, enables destructive-test mode, uses `sudo` to add an external PostgreSQL apt repository, downloads its signing key, and installs client packages. The estate's self-hosted runner isolation and public-PR trust boundary have not been independently verified. Do not dispatch this workflow or accept untrusted pull-request execution on the persistent runner until isolation, cleanup, egress, and host privilege controls are verified. This audit did not execute the workflow.
