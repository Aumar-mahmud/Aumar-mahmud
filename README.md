## I build software so people don't have to do the same work twice

Mostly for logistics, where people still copy data between paper, spreadsheets and invoices. I work in Python, SQL and TypeScript, and manage my own Linux server.

| Work done twice | What I built | Result |
|:--|:--|:--|
| Cargo arrivals written on paper, then typed into Excel | A label-scanning app in Python, used in a warehouse | Records ready the same day. Before, it could take days or weeks |
| Files downloaded, then uploaded again to the cloud | [**Neophron Drive**](https://drive.neophron.app), launched in beta. [How it's built](https://github.com/Aumar-mahmud/neophron-drive) | All 430 files intact in a test with 200 simulated customers at once |
| Freight invoices matched to shipments by hand | **Neophron Logistik**, up next. [How it's built](https://github.com/Aumar-mahmud/neophron-logistik) | Found all 73 errors planted in a test invoice, with no false alarms |

### How I automate

- **Enter it once.** Data gets captured where the work happens, like a label scanned on the warehouse floor.
- **Show the source.** Every correction and finding points back to its file and row, so anyone can check.
- **Flag it, don't guess.** If the proof is missing, the tool says so and a person decides.
- **Break it on purpose.** I killed the transfer process during a load test. All 111 files still arrived intact.

### Tools

- **Build:** Python, FastAPI, PostgreSQL, React, TypeScript, browser extensions and AI coding tools
- **Analyze:** [SQL](https://github.com/Aumar-mahmud/neophron-logistik#reorder-list-with-sql), Excel, Power Query, [Power BI](https://github.com/Aumar-mahmud/neophron-logistik#reporting-in-power-bi-and-excel), [pandas, Polars](https://github.com/Aumar-mahmud/neophron-logistik#cleaning-with-python) and DuckDB
- **Run:** Linux, Docker, AWS EC2 and GitHub Actions
- **Logistics:** cargo and stock records, [freight-invoice checks](https://github.com/Aumar-mahmud/neophron-logistik#one-overcharge-step-by-step) and SAP S/4HANA MM basics

Reach me on [LinkedIn](https://www.linkedin.com/in/aumar-mahmud-3221a4438) or by [email](mailto:aumar.ghreeb.ahmed@gmail.com).
