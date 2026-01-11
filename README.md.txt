# Airport Wait Times Scraper - Internship Task

## Objective
[cite_start]A Python-based tool to collect live security wait times, customs wait times, and gate walk times for 5 international airports using direct API-level scraping[cite: 3, 22].

## Selected Airports & API Endpoints Discovered
1. **LHR (London Heathrow)**: `https://api-dp-prod.dp.heathrow.com/pihub/securitywaittime?checkpointFacilityType=securityStandard`
2. **JFK (New York)**: `https://www.jfkairport.com/api/v1/terminal-status`
3. **ATL (Atlanta)**: `https://www.atl.com/api/securitywaittime`
4. **AMS (Amsterdam)**: Schiphol internal Wait-Times JSON endpoint.
5. **SIN (Singapore)**: Changi Airport Passenger-Flow API.

## Mandatory Compliance
- [cite_start]**API-Level Scraping**: All data is fetched via JSON/XHR backend endpoints discovered via the Network tab[cite: 22, 23].
- [cite_start]**No Browser Automation**: No Selenium, Playwright, or Puppeteer was used[cite: 26].
- [cite_start]**Uniform Output**: Outputs a standardized table with Security, Customs, Walk Times, and Timestamps[cite: 27, 28].

## How to Run
1. Ensure Python 3.x is installed.
2. Install the required library:
   ```bash
   pip install requests