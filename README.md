<a className="gh-badge" href="https://datahub.io/core/eu-emissions-trading-system"><img src="https://badgen.net/badge/icon/View%20on%20datahub.io/orange?icon=https://datahub.io/datahub-cube-badge-icon.svg&label&scale=1.25" alt="badge" /></a>

Airlines run from Ireland now emit more than all of Ireland's power stations and factories. Across the EU's carbon market, emissions from burning fuel for power and heat more than halved between 2005 and 2024, while steel, cement and refining cut far less. Allowances, verified emissions and surrendered units by country and sector in the EU Emissions Trading System, 2005–2025, from the EU Transaction Log.

## Data

This is a frozen snapshot of 15 May 2026. The source download on the European Environment Agency (EEA) site (sdi.eea.europa.eu/datashare) has been returning errors since late November 2026, so the data is no longer refreshed automatically. The agency has since published newer versions, in July and September 2026, which are not in this copy. The script `scripts/process.py` is kept, and we will retry the source in January 2027.

Aggregated data on greenhouse gas emissions and allowances. 

Shipping joined the carbon market in 2024 and is activity 50. It is not part of the stationary installations totals (20-99 and 21-99), and it is not in the sector file `eu-ets-sector-emissions.csv`, although at about 90 million tonnes in 2024 it was almost as large as cement.

**2025 is incomplete.** Some installations and ships had not reported when this copy was made: reported emissions from stationary installations are 963 million tonnes, against 1,017 million with the gaps filled by the agency's estimate (rows `2.1b`). Poland, Bulgaria and France have the largest gaps. The sector file uses the reported figures, so its 2025 values are too low.

**The UK left after 2020**, so part of the fall in the totals comes from its departure. Without the UK, emissions from burning fuel still fell 53% between 2005 and 2024, against 59% with it. Fuel-burning plants in Northern Ireland stay in, under the code `XI`.

### Geographic coverage

Austria, Belgium, Bulgaria, Croatia, Cyprus, Czech Republic, Denmark, Estonia, Finland, France, Germany, Greece, Hungary, Iceland, Ireland, Italy, Latvia, Liechtenstein, Lithuania, Luxembourg, Malta, Netherlands, Norway, Poland, Portugal, Romania, Slovakia, Slovenia, Spain, Sweden, United Kingdom

### Temporal coverage

2005-2025

### Sources

1. 
  * Name: EU ETS data from EUTL (European Environment Agency)
  * Web: https://www.eea.europa.eu/en/datahub/datahubitem-view/98f04097-26de-4fca-86c4-63834818c0c0

## Preparation

### Requirements

Python 3 with modules `requests` and `openpyxl` are required in order to process the data.

### Processing

Run the following script from this directory to download and process the data:

```bash
pip install -r scripts/requirements.txt
# run the following
python scripts/process.py
```

### Resources

The processed data are output to `./data`.

## License

### Data

Data are sourced from European Environment Agency and no copyright restrictions are applied. More specifically:
> EEA aspires to promote the sharing of environmental data. In agreeing to share, data providers need to have assurance that their data are properly handled, disseminated and acknowledged following similar principles and rules across countries and stakeholders.[*][permissions]

### Additional work

All the additional work done to build this Data Package is made available under the Public Domain Dedication and License v1.0 whose full text can be found at: http://www.opendatacommons.org/licenses/pddl/1.0/


### Citations

1. EEA standard re-use policy: unless otherwise indicated, re-use of content on the EEA website for commercial or non-commercial purposes is permitted free of charge, provided that the source is acknowledged (http://www.eea.europa.eu/legal/copyright). Copyright holder: Directorate-General for Climate Action (DG-CLIMA).

[permissions]: http://www.eea.europa.eu/legal/eea-data-policy
