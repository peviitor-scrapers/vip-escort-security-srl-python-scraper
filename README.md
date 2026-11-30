# vip-escort-security-srl-python-scraper

Scraper Python pentru joburile **VIP ESCORT SECURITY SRL** (CIF `12753592`), trimise catre
[peviitor.ro](https://peviitor.ro).

Sursa: API-ul public ANOFM (mediere.anofm.ro), filtrat după CIF.

Repo dedicat deoarece runnerul central nu livreaza joburile acestei firme in API
(`/v1/scraper/jobs/?cif=12753592` -> 404 la data verificarii).

## Rulare

```bash
python scraper.py            # dry run
python scraper.py --upload   # trimite joburile catre API
```

Workflow-ul `.github/workflows/scrape.yml` ruleaza zilnic si la `workflow_dispatch`.
