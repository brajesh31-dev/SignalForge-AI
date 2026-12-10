# Frequently asked questions

**Is SignalForge AI a web app?** No. The current project is a Python CLI that writes local SQLite data and CSVs, with optional Google Sheets export.

**Can I use it without a model key?** Local tests and CSV export do not require one. Some crawlers use structured data and rules first; model-assisted work needs a configured provider and may be incomplete without one.

**Why does a news or job item disappear from export?** Export applies the rolling 24-hour UTC freshness window again. A stored record can remain in SQLite but no longer qualify.

**Does reset delete the database?** No. It clears the relevant saved checkpoint; it does not erase stored records.

**Does all include export?** No. The five base verticals run; product_directory, product_sites and export are separate commands.

**Can I run PostgreSQL?** Not with the current Database implementation. The architecture design describes a future migration, not a shipped integration.

**Are pricing predictions verified facts?** No. Source labels, website evidence and model inference differ in reliability. Review records before acting or publishing.

**Can I publish the dataset?** The MIT license covers project-owned code, not automatically external articles, source data or provider outputs. Review all relevant rights and privacy requirements.

**Who maintains the project?** [Brajesh Kumar (brajesh31-dev)](https://github.com/brajesh31-dev). See [support](SUPPORT.md) for bug reports.
