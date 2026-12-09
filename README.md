# India OSINT

Public records, open data and tools for investigating stories in India. Every link was checked on the date shown beside it.

**180 sources. Last full check: 2026-12-09.** 166 loaded for us; 14 could not be reached from our checker and are marked in the table. Many Indian government sites block visitors from outside India or time out under load, so a source marked that way may still work for you.

Looking for another country? Pick it on the **[OSINT Globe](https://ghongha007.github.io/osint-globe/)** to find its list, or suggest one.

## How to read the tables

- **Access** says what stands between you and the data: *Open* (nothing), *Free login*, *Captcha* (free, but a captcha on each search), *Paid*, or *Partly paid*.
- **Run by** tells you whose data it is. A government portal, a company and a volunteer group each have different reasons to be right or wrong.
- **Checked** is the date we last opened the link. Portals move and die often. If the date is old, check the link before relying on it.
- Notes in *italics* are caveats we hit while testing.

## What is deliberately left out

This list covers records about companies, governments, courts, public spending, land, the environment and public infrastructure. It does not include services that look up a private person's phone number, address, identity documents or vehicle ownership, or anything built on leaked or breached data. Those are not open sources, and using them can put both you and the person at risk.

## Using public records well

- **A record shows what was filed, not what is true.** Company filings, affidavits and tender documents are claims made by the filer.
- **Archive what you find.** Government pages change without notice. Save the page to the Wayback Machine and keep a copy with the date.
- **Names are not unique.** Match on a second detail (an identification number, an address, a date) before saying two records are the same person or company.
- **Check the law before you scrape.** Many portals forbid automated access in their terms, and some data, though visible, is covered by privacy law.

## Contents

- [Companies and money](#companies-and-money) (15)
- [Courts and law](#courts-and-law) (16)
- [Parliament and government](#parliament-and-government) (14)
- [Tenders and spending](#tenders-and-spending) (14)
- [Land, property and environment](#land-property-and-environment) (18)
- [Maps, satellite and geodata](#maps-satellite-and-geodata) (12)
- [Disasters, weather and water](#disasters-weather-and-water) (17)
- [Transport](#transport) (15)
- [Elections and demographics](#elections-and-demographics) (9)
- [Open data portals and datasets](#open-data-portals-and-datasets) (15)
- [Media, internet and platforms](#media-internet-and-platforms) (16)
- [Health, education and welfare data](#health-education-and-welfare-data) (11)
- [Archives and history of pages](#archives-and-history-of-pages) (8)

## Companies and money

| Source | What you can find | Access | Run by | Checked |
|---|---|---|---|---|
| [ADR (Association for Democratic Reforms)](https://adrindia.org/) | Read analyses of party income, donations, corporate donors, election expenditure and candidate criminal and asset declarations. | Open | Association for Democratic Reforms | 2026-11-16 |
| [BSE corporate announcements](https://www.bseindia.com/corporates/ann.html) | Search listed-company announcements, results, shareholding patterns, board meetings and insider-trading disclosures by company and date. | Open | BSE Ltd | 2026-11-16 |
| [ECI electoral bonds disclosure](https://www.eci.gov.in/disclosure-of-electoral-bonds) | Download the SBI data on who bought electoral bonds and which parties encashed them, published after the 2024 Supreme Court order. *April 2019 to February 2024 only. JavaScript site: page shell loaded, content not machine-verified. The ECI site loads every path the same way, so open this in a browser to confirm the page.* | Open | Election Commission of India | 2026-11-16 |
| [FCRA Online](https://fcraonline.gov.in/) | Check an NGO's foreign-funding registration status and read quarterly and annual foreign contribution returns. *Old fcraonline.nic.in timed out; the gov.in address loads.* | Open | Ministry of Home Affairs | 2026-11-16 |
| [GST Search Taxpayer](https://services.gst.gov.in/services/searchtp) | Check a business's GST registration, legal name, state, registration date and return-filing status by GSTIN or PAN. *Needs the GSTIN or PAN; no search by name.* | Captcha | Goods and Services Tax Network (GSTN) | 2026-11-16 |
| [IBBI](https://ibbi.gov.in/) | Find insolvency cases, public announcements, claims lists, resolution professionals and NCLT orders for bankrupt companies. | Open | Insolvency and Bankruptcy Board of India | 2026-11-16 |
| [IP India trademark public search](https://tmrsearch.ipindia.gov.in/tmrpublicsearch/) | Search registered and pending trademarks by wordmark, proprietor or class to see who owns a brand. | Captcha | Controller General of Patents, Designs and Trade Marks | 2026-11-16 |
| [MCA21 Master Data](https://www.mca.gov.in/content/mca/global/en/mca/master-data/MDS.html) | Look up a company or LLP's registration status, registered address, capital, directors and charges by name or CIN. *Returns 403 to scripts; open in a browser. Free account and captcha; full filings cost Rs 100.* | Free login | Ministry of Corporate Affairs | 2026-11-16 (not reachable from our checker) |
| [MyNeta](https://www.myneta.info/) | Search any election candidate's self-declared criminal cases, assets, liabilities and education, taken from ECI affidavits. *Also has party donation data from contribution reports.* | Open | Association for Democratic Reforms | 2026-11-16 |
| [NGO Darpan](https://ngodarpan.gov.in/) | Search registered NGOs and voluntary organisations by state and sector, with registration details and office bearers. | Open | NITI Aayog | 2026-11-16 |
| [NSE corporate filings](https://www.nseindia.in/companies-listing/corporate-filings-announcements) | Search NSE-listed company announcements, annual reports, shareholding patterns, related-party transactions and bulk or block deals. *nseindia.com now redirects to nseindia.in. Blocks scripts; use a normal browser.* | Open | National Stock Exchange of India | 2026-11-16 |
| [OpenCorporates (India)](https://opencorporates.com/companies/in) | Search Indian companies by name and trace links to companies in other countries' registries. *Search works in a browser. The API is paid.* | Partly paid | OpenCorporates Ltd | 2026-11-16 |
| [SEBI orders and enforcement](https://www.sebi.gov.in/enforcement/orders.html) | Read regulator orders, settlement orders and adjudication rulings against listed companies, brokers and individuals in securities cases. | Open | Securities and Exchange Board of India | 2026-11-16 |
| [TRADESTAT Export Import Data Bank](https://tradestat.commerce.gov.in/) | Query India's exports and imports by commodity (HS code) and by partner country, monthly and yearly. | Open | Department of Commerce | 2026-11-16 |
| [Union Budget](https://www.indiabudget.gov.in/) | Download Union Budget documents, expenditure budgets by ministry, demands for grants and the Economic Survey. | Open | Ministry of Finance | 2026-11-16 |

## Courts and law

| Source | What you can find | Access | Run by | Checked |
|---|---|---|---|---|
| [Bombay High Court](https://bombayhighcourt.gov.in/) | Search Bombay High Court case status, orders and judgments across Mumbai, Nagpur, Aurangabad and Goa benches. *Timed out or 503 from outside India; URL confirmed by web search. Older bombayhighcourt.nic.in also exists.* | Captcha | Bombay High Court | 2026-11-16 (not reachable from our checker) |
| [Central Administrative Tribunal](https://cgat.gov.in/) | Search service-matter cases filed by government employees, with daily orders and judgments. | Captcha | Central Administrative Tribunal | 2026-11-16 |
| [Delhi High Court](https://delhihighcourt.nic.in/) | Search Delhi High Court case status, orders and judgments by party, case number or judge. | Captcha | Delhi High Court | 2026-11-16 |
| [e-Jagriti (consumer commissions)](https://e-jagriti.gov.in/) | Search consumer complaint case status and orders at national, state and district consumer commissions. *Replaced the older ConfoNet portal.* | Open | Department of Consumer Affairs | 2026-11-16 |
| [eCourts Services](https://services.ecourts.gov.in/ecourtindia_v6/) | Search district and taluka court cases by party name, case number, advocate or FIR number, and read orders. *Captcha on every query; choose state and district first.* | Captcha | eCommittee, Supreme Court of India / NIC | 2026-11-16 |
| [eSCR / Judgment Search portal](https://judgments.ecourts.gov.in/) | Free-text search across Supreme Court and High Court judgments, with filters for court, judge, year and act. | Captcha | eCommittee, Supreme Court of India | 2026-11-16 |
| [High Court Services (eCourts)](https://hcservices.ecourts.gov.in/) | Search case status and orders across most High Courts by party name, case number or advocate. | Captcha | eCommittee, Supreme Court of India / NIC | 2026-11-16 |
| [India Code](https://indiacode.gov.in/) | Read the current text of every central act and many state acts, with rules, notifications and amendments. *indiacode.nic.in shows a migration notice pointing to indiacode.gov.in.* | Open | Legislative Department, Ministry of Law and Justice | 2026-11-16 |
| [Indian High Court Judgments (AWS Open Data)](https://registry.opendata.aws/indian-high-court-judgments/) | Bulk-download millions of High Court judgments and metadata from a public S3 bucket for analysis. | Open | Dattam Labs | 2026-11-16 |
| [Indian Kanoon](https://indiankanoon.org/) | Full-text search of judgments, tribunal orders and central and state laws, with citations linked. *Free to read; ad-free premium and API are paid.* | Open | Indian Kanoon (Sushant Sinha) | 2026-11-16 |
| [National Green Tribunal](https://greentribunal.gov.in/) | Search environmental case status, daily orders and judgments by party name or case number. | Captcha | National Green Tribunal | 2026-11-16 |
| [National Judicial Data Grid](https://njdg.ecourts.gov.in/) | See pendency and disposal statistics for district courts, High Courts and the Supreme Court, by state, case type and age. | Open | eCommittee, Supreme Court of India | 2026-11-16 |
| [NCLAT](https://nclat.nic.in/) | Find appeals, daily orders and judgments in company, insolvency and competition matters. | Open | National Company Law Appellate Tribunal | 2026-11-16 |
| [NCLT](https://nclt.gov.in/) | Search company law and insolvency case status, orders and cause lists across NCLT benches. | Captcha | National Company Law Tribunal | 2026-11-16 |
| [Securities Appellate Tribunal](https://satweb.sat.gov.in/) | Read appeals orders against SEBI, IRDAI and PFRDA decisions, searchable by party and date. *Old sat.gov.in returned 503; new site found by web search and loads.* | Open | Securities Appellate Tribunal | 2026-11-16 |
| [Supreme Court of India](https://www.sci.gov.in/) | Check Supreme Court case status, daily orders, judgments and cause lists by party name, diary number or date. | Captcha | Supreme Court of India | 2026-11-16 |

## Parliament and government

| Source | What you can find | Access | Run by | Checked |
|---|---|---|---|---|
| [Andhra Pradesh GOIR](https://goir.ap.gov.in/) | Search Andhra Pradesh government orders by department, date and order number. | Open | Government of Andhra Pradesh | 2026-11-16 |
| [Central Information Commission](https://cic.gov.in/) | Search decisions on RTI appeals and complaints against central public authorities. | Open | Central Information Commission | 2026-11-16 |
| [Digital Sansad: Lok Sabha](https://sansad.in/ls) | Search Lok Sabha questions and answers, debates, bills, committee reports and member profiles. *Questions are searchable by ministry, member and keyword.* | Open | Lok Sabha Secretariat | 2026-11-16 |
| [Digital Sansad: Rajya Sabha](https://sansad.in/rs) | Search Rajya Sabha questions and answers, debates, bills, committee reports and member profiles. | Open | Rajya Sabha Secretariat | 2026-11-16 |
| [e-Gazette](https://egazette.gov.in/) | Search and download Gazette of India notifications: rules, appointments, land acquisition, name changes of bodies. *Search by ministry, date or gazette ID.* | Open | Department of Publication, Ministry of Housing and Urban Affairs | 2026-11-16 |
| [Integrated Government Online Directory](https://igod.gov.in/) | Find the official website of any central or state ministry, department, district or public body. *Good for confirming whether a .gov.in site is genuine.* | Open | National Informatics Centre | 2026-11-16 |
| [Maharashtra Government Resolutions](https://gr.maharashtra.gov.in/) | Search Maharashtra government resolutions and orders by department, date and keyword. *Mostly in Marathi. Slow from outside India; loaded on second try.* | Open | Government of Maharashtra | 2026-11-16 |
| [MPLADS eSAKSHI](https://mplads.mospi.gov.in/) | See how each MP's constituency development fund was recommended, sanctioned and spent, work by work. | Open | Ministry of Statistics and Programme Implementation | 2026-11-16 |
| [NeVA (National e-Vidhan Application)](https://neva.gov.in/) | Reach state assembly business: questions, list of business, bills and papers laid, for states that have joined. *Coverage varies a lot by state.* | Open | Ministry of Parliamentary Affairs | 2026-11-16 |
| [Press Information Bureau](https://www.pib.gov.in/) | Search official central government press releases by ministry and date. | Open | Ministry of Information and Broadcasting | 2026-11-16 |
| [PRS Legislative Research](https://prsindia.org/) | Track bills, read plain-language bill summaries, committee report summaries, and MP attendance and participation data. | Open | PRS Legislative Research | 2026-11-16 |
| [RTI Online](https://rtionline.gov.in/) | File right-to-information requests and first appeals with central ministries and departments online. *Rs 10 fee per request; states have separate portals.* | Free login | Department of Personnel and Training | 2026-11-16 |
| [Supremo (IAS executive record sheets)](https://supremo.dopt.gov.in/) | Look up the posting history, cadre and batch of serving IAS officers. *supremo.nic.in no longer resolves; dopt.gov.in address loads.* | Open | Department of Personnel and Training | 2026-11-16 |
| [Telangana GOIR](https://goir.telangana.gov.in/) | Search Telangana government orders by department, date and order number. | Open | Government of Telangana | 2026-11-16 |

## Tenders and spending

| Source | What you can find | Access | Run by | Checked |
|---|---|---|---|---|
| [CAG audit reports](https://cag.gov.in/en/audit-report) | Read and search audit reports on Union and state governments, covering waste, irregular spending and failed projects. | Open | Comptroller and Auditor General of India | 2026-11-16 |
| [Central Public Procurement Portal](https://eprocure.gov.in/cppp/) | Search central government tenders and award-of-contract notices by organisation, keyword, location and value. *Now branded GeM-CPPP. JavaScript site.* | Captcha | Department of Expenditure / NIC | 2026-11-16 |
| [Controller General of Accounts](https://cga.nic.in/) | Download monthly accounts of the Union government: receipts, expenditure and fiscal deficit by ministry. | Open | Controller General of Accounts, Ministry of Finance | 2026-11-16 |
| [DBT Bharat](https://dbtbharat.gov.in/) | See direct benefit transfer totals by scheme, ministry, state and year, including claimed savings. | Open | DBT Mission, Cabinet Secretariat | 2026-11-16 |
| [eGramSwaraj](https://egramswaraj.gov.in/) | See a gram panchayat's approved plan, funds received and expenditure, down to individual vouchers. | Open | Ministry of Panchayati Raj | 2026-11-16 |
| [Government e-Marketplace (GeM)](https://gem.gov.in/) | Search government purchase orders and bids, including buyer, seller, item and contract value. *Contract search is under 'View Contracts'.* | Captcha | GeM SPV, Department of Commerce | 2026-11-16 |
| [IREPS](https://www.ireps.gov.in/) | Search Indian Railways tenders for works, goods and services, plus e-auctions of scrap and leasing. | Open | Centre for Railway Information Systems | 2026-11-16 |
| [Jal Jeevan Mission dashboard](https://ejalshakti.gov.in/jjmreport/JJMIndia.aspx) | See household tap connection coverage claimed for each state, district and village. | Open | Department of Drinking Water and Sanitation | 2026-11-16 |
| [Karnataka Public Procurement Portal](https://kppp.karnataka.gov.in/) | Search Karnataka state tenders and contract awards by department and keyword. | Open | Government of Karnataka | 2026-11-16 |
| [Maharashtra e-tenders](https://mahatenders.gov.in/nicgep/app) | Search Maharashtra state tenders and awarded contracts by department and keyword. *Same NIC GePNIC layout as most state tender portals.* | Captcha | Government of Maharashtra / NIC | 2026-11-16 |
| [MGNREGA public data portal](https://nrega.dord.gov.in/) | Drill from state to village for rural jobs scheme works, wages paid, muster rolls and delays. *nrega.nic.in redirects here.* | Open | Ministry of Rural Development | 2026-11-16 |
| [OMMAS (PMGSY roads)](https://pmgsy.dord.gov.in/) | Check rural road projects: sanctioned cost, contractor, physical progress and quality inspection reports. *omms.nic.in no longer resolves; this dord.gov.in address serves OMMAS.* | Open | Ministry of Rural Development / NRIDA | 2026-11-16 |
| [PFMS](https://pfms.gov.in/) | Track central scheme fund releases to states and agencies, and check payment status of scheme transfers. *pfms.nic.in timed out; pfms.gov.in loads. Most detail sits behind agency logins.* | Open | Controller General of Accounts | 2026-11-16 |
| [Tamil Nadu tenders](https://tntenders.gov.in/nicgep/app) | Search Tamil Nadu state tenders and awarded contracts by department and keyword. | Captcha | Government of Tamil Nadu / NIC | 2026-11-16 |

## Land, property and environment

| Source | What you can find | Access | Run by | Checked |
|---|---|---|---|---|
| [Bihar Bhumi](https://biharbhumi.bihar.gov.in/Biharbhumi/) | View jamabandi register, mutation status and land maps for plots in Bihar. | Captcha | Revenue and Land Reforms Department, Bihar | 2026-11-16 |
| [CPCB air quality (CCR)](https://airquality.cpcb.gov.in/ccr/) | Download hourly readings of PM2.5, PM10 and gases from any continuous monitoring station since it was installed. *Use 'Advance Search' for bulk station data.* | Captcha | Central Pollution Control Board | 2026-11-16 |
| [CPCB water quality data](https://cpcb.gov.in/nwmp-data/) | Download yearly water quality readings for rivers, lakes, ground water and drains from the national monitoring network. *cpcb.nic.in timed out; same path on cpcb.gov.in loads.* | Open | Central Pollution Control Board | 2026-11-16 |
| [e-Green Watch](https://egreenwatch.nic.in/) | Check compensatory afforestation sites and diverted forest land, with polygons, for approved projects. | Open | MoEFCC / CAMPA | 2026-11-16 |
| [Forest Survey of India](https://fsi.nic.in/) | Download the biennial India State of Forest Report with forest cover by state and district. | Open | Forest Survey of India | 2026-11-16 |
| [FSI forest fire alerts](https://fsiforestfire.gov.in/) | See near-real-time satellite forest fire detections across India and past fire data. | Open | Forest Survey of India | 2026-11-16 |
| [Global Forest Watch / Global Nature Watch: India](https://globalnaturewatch.org/dashboards/country/IND/) | Measure tree cover loss by state and district since 2001 and view deforestation alerts on a map. *globalforestwatch.org now redirects to Global Nature Watch.* | Open | World Resources Institute | 2026-11-16 |
| [Gujarat AnyRoR](https://anyror.gujarat.gov.in/) | View 7/12, 8A and mutation entries for rural and urban land in Gujarat. | Captcha | Revenue Department, Gujarat | 2026-11-16 |
| [Karnataka Bhoomi](https://landrecords.karnataka.gov.in/) | View RTC (pahani), mutation status and survey documents for land in Karnataka. | Captcha | Revenue Department, Karnataka | 2026-11-16 |
| [Land Conflict Watch](https://www.landconflictwatch.org/) | Browse a documented database of ongoing land conflicts in India, with area, people affected and investments involved. | Open | Land Conflict Watch | 2026-11-16 |
| [Madhya Pradesh Bhulekh](https://webgis2.mpbhulekh.gov.in/) | View khasra, khatauni and land maps for plots in Madhya Pradesh. *mpbhulekh.gov.in root timed out; the WebGIS 2.0 subdomain loads.* | Captcha | Commissioner Land Records, Madhya Pradesh | 2026-11-16 |
| [Maharashtra land records (Mahabhulekh)](https://bhulekh.mahabhumi.gov.in/) | View 7/12 extracts and property cards for a survey number in Maharashtra. *Unsigned view is free; digitally signed copy is paid.* | Captcha | Revenue Department, Maharashtra | 2026-11-16 |
| [MahaRERA](https://maharera.maharashtra.gov.in/) | Search Maharashtra real estate projects and agents: promoter, approvals, completion dates, complaints and orders. | Open | Maharashtra Real Estate Regulatory Authority | 2026-11-16 |
| [PARIVESH](https://parivesh.nic.in/) | Track environment, forest, wildlife and coastal clearance applications: project documents, meeting minutes and clearance letters. *PARIVESH 2.0; older proposals sit in the legacy section.* | Open | Ministry of Environment, Forest and Climate Change | 2026-11-16 |
| [Tamil Nadu e-Services (patta/chitta)](https://eservices.tn.gov.in/eservicesnew/home.html) | View patta, chitta, A-register extracts and field measurement sketches for land in Tamil Nadu. | Captcha | Revenue Department, Tamil Nadu | 2026-11-16 |
| [Unified RERA portal](https://rera.mohua.gov.in/) | Find registered real estate projects and links to every state RERA authority. | Open | Ministry of Housing and Urban Affairs | 2026-11-16 |
| [Uttar Pradesh Bhulekh](https://upbhulekh.gov.in/) | View khatauni (record of rights) for a village plot in Uttar Pradesh by khasra or khata number. | Captcha | Board of Revenue, Uttar Pradesh | 2026-11-16 |
| [West Bengal Banglarbhumi](https://banglarbhumi.gov.in/) | View khatian and plot information and mouza maps for land in West Bengal. *TLS handshake failed from outside India; URL confirmed by web search.* | Free login | Land and Land Reforms Department, West Bengal | 2026-11-16 (not reachable from our checker) |

## Maps, satellite and geodata

| Source | What you can find | Access | Run by | Checked |
|---|---|---|---|---|
| [Bharat Maps](https://bharatmaps.gov.in/BharatMapsMVC/) | View official base maps with administrative boundaries down to village level and government facility layers. | Open | National Informatics Centre | 2026-11-16 |
| [Bhoonidhi](https://bhoonidhi.nrsc.gov.in/) | Search and download imagery from Indian satellites (Resourcesat, Cartosat, EOS) and some foreign ones. *Finer resolutions are paid or restricted.* | Free login | National Remote Sensing Centre, ISRO | 2026-11-16 |
| [Bhuvan](https://bhuvan.nrsc.gov.in/) | View Indian satellite imagery and thematic layers such as land use, wasteland and water bodies on a map. *Many thematic apps sit on subdomains like bhuvan-app1.* | Open | National Remote Sensing Centre, ISRO | 2026-11-16 |
| [Copernicus Browser](https://browser.dataspace.copernicus.eu/) | View and download free Sentinel-1 radar and Sentinel-2 optical imagery of any place, every few days. *Free login for downloads and time-lapses.* | Open | European Space Agency / European Commission | 2026-11-16 |
| [DataMeet maps](https://github.com/datameet/maps) | Download community-made shapefiles of states, districts, parliamentary and assembly constituencies. *Check boundary vintage; not all layers are current.* | Open | DataMeet community | 2026-11-16 |
| [indianopenmaps](https://github.com/ramSeraph/indianopenmaps) | Find a large catalogue of Indian geodata scraped from public government sources, served as map tiles. | Open | ramSeraph (individual) | 2026-11-16 |
| [Local Government Directory](https://lgdirectory.gov.in/) | Download official codes and names of every state, district, sub-district, village, panchayat and urban body. *Downloads need a captcha.* | Open | Ministry of Panchayati Raj | 2026-11-16 |
| [MOSDAC](https://www.mosdac.gov.in/) | Get Indian weather-satellite imagery (INSAT) and ocean and atmosphere data products. *Live imagery viewable without login; downloads need an account.* | Free login | Space Applications Centre, ISRO | 2026-11-16 |
| [NASA FIRMS](https://firms.modaps.eosdis.nasa.gov/map/) | Map active fires and thermal hotspots worldwide from MODIS and VIIRS, with archive downloads. *Useful for stubble burning and industrial fires.* | Open | NASA | 2026-11-16 |
| [Overpass Turbo](https://overpass-turbo.eu/) | Query OpenStreetMap for specific features, for example every brick kiln or petrol pump in a district. | Open | Martin Raifer / OSM community | 2026-11-16 |
| [Survey of India Online Maps Portal](https://onlinemaps.surveyofindia.gov.in/) | Download official topographic sheets, state maps and administrative boundary data. *Some products are free, others priced.* | Free login | Survey of India | 2026-11-16 |
| [VEDAS](https://vedas.sac.gov.in/) | Explore dashboards on vegetation, solar potential, air quality, snow and urban growth built on satellite data. | Open | Space Applications Centre, ISRO | 2026-11-16 |

## Disasters, weather and water

| Source | What you can find | Access | Run by | Checked |
|---|---|---|---|---|
| [ASDMA flood reports](https://asdma.assam.gov.in/) | Download Assam's daily flood reports: districts, villages, people affected, deaths, relief camps and crop area. *Daily reports are PDFs, published during flood season.* | Open | Assam State Disaster Management Authority | 2026-11-16 |
| [Bhukosh](https://bhukosh.gsi.gov.in/Bhukosh/Public) | View and download geology, mineral and landslide susceptibility and inventory maps. *Timed out from outside India; URL confirmed by web search. Downloads need a free login.* | Open | Geological Survey of India | 2026-11-16 (not reachable from our checker) |
| [Bhuvan Disaster Services](https://bhuvan-app1.nrsc.gov.in/disaster/disaster.php) | View satellite-derived flood inundation maps, flood hazard atlases, landslide and forest fire layers. | Open | National Remote Sensing Centre, ISRO | 2026-11-16 |
| [Bihar FMISC](https://fmiscwrdbihar.gov.in/) | Get Bihar flood bulletins, river gauge levels, embankment status and inundation maps. | Open | Water Resources Department, Bihar | 2026-11-16 |
| [CWC Flood Forecast](https://ffs.india-water.gov.in/) | See river levels at forecast stations against warning and danger levels, with hydrographs. | Open | Central Water Commission | 2026-11-16 |
| [CWC reservoir bulletin](https://cwc.gov.in/en/reservoir-level-storage-bulletin) | Download weekly storage levels of India's major reservoirs. | Open | Central Water Commission | 2026-11-16 |
| [IDS-DRR](https://drr.open-contracting.in/) | Compare flood risk scores and flood-related public spending for revenue circles in Assam and other states. | Open | CivicDataLab | 2026-11-16 |
| [IMD Pune climate data](https://www.imdpune.gov.in/) | Download gridded daily rainfall and temperature data for India going back decades. | Open | India Meteorological Department, Pune | 2026-11-16 |
| [IMD rainfall information](https://mausam.imd.gov.in/responsive/rainfallinformation.php) | Get daily, weekly and seasonal rainfall with departures from normal for each district and river basin. *Old hydro.imd.gov.in address no longer resolves.* | Open | India Meteorological Department | 2026-11-16 |
| [INCOIS](https://incois.gov.in/site/index.jsp) | Get tsunami warnings, high wave and storm surge alerts, and ocean state forecasts for the Indian coast. | Open | Ministry of Earth Sciences | 2026-11-16 |
| [India Meteorological Department](https://mausam.imd.gov.in/) | Get forecasts, warnings, cyclone bulletins, radar and satellite images, and district rainfall statistics. | Open | India Meteorological Department | 2026-11-16 |
| [India-WRIS](https://indiawris.gov.in/wris/) | Get data on rainfall, river discharge, reservoirs, groundwater levels and water quality by basin or district. | Open | National Water Informatics Centre | 2026-11-16 |
| [Kerala SDMA](https://sdma.kerala.gov.in/) | Find Kerala hazard maps, rainfall and dam alerts, disaster orders and plans. | Open | Kerala State Disaster Management Authority | 2026-11-16 |
| [National Center for Seismology](https://riseq.seismo.gov.in/) | See recent earthquakes in and around India with magnitude, depth and location. *seismo.gov.in failed TLS; the riseq subdomain serves the official site.* | Open | Ministry of Earth Sciences | 2026-11-16 |
| [NDMA](https://ndma.gov.in/) | Read national disaster guidelines, plans, advisories and situation reports. | Open | National Disaster Management Authority | 2026-11-16 |
| [Odisha SDMA](https://www.osdma.org/) | Find Odisha cyclone and flood situation reports, shelters, plans and damage assessments. | Open | Odisha State Disaster Management Authority | 2026-11-16 |
| [SACHET](https://sachet.ndma.gov.in/) | See live official disaster alerts by state, issued through the common alerting protocol. | Open | National Disaster Management Authority | 2026-11-16 |

## Transport

| Source | What you can find | Access | Run by | Checked |
|---|---|---|---|---|
| [AAI Aeronautical Information Management](https://aim-india.aai.aero.in/) | Read the eAIP, airport charts, supplements and airspace notices for India. *aim-india.aai.aero now redirects to the aai.aero.in domain.* | Open | Airports Authority of India | 2026-11-16 |
| [AAI traffic news](https://www.aai.aero/en/business-opportunities/aai-traffic-news) | Download monthly passenger, aircraft movement and cargo figures for every Indian airport. | Open | Airports Authority of India | 2026-11-16 |
| [AAIB India](https://aaib.gov.in/) | Read investigation reports on aircraft accidents and serious incidents in India. | Open | Aircraft Accident Investigation Bureau | 2026-11-16 |
| [ADS-B Exchange](https://globe.adsbexchange.com/) | Track aircraft live and replay past flights; unlike commercial trackers it does not filter military or blocked aircraft. *Coverage over India depends on volunteer receivers.* | Open | ADS-B Exchange (JETNET) | 2026-11-16 |
| [DataMeet railways](https://github.com/datameet/railways) | Download open datasets of Indian railway stations, trains and schedules in JSON. *Snapshot data; not kept current.* | Open | DataMeet community | 2026-11-16 |
| [Delhi Open Transit Data](https://otd.delhi.gov.in/) | Get static and real-time bus data for Delhi, including routes, stops and live vehicle positions. | Free login | Transport Department, Delhi / IIIT-Delhi | 2026-11-16 |
| [DG Shipping](https://www.dgshipping.gov.in/) | Find the Indian ship register list, shipping circulars, casualty reports and approved recruitment agencies. *Timed out from outside India; pages on this domain appear in web search.* | Open | Directorate General of Shipping | 2026-11-16 (not reachable from our checker) |
| [DGCA](https://www.dgca.gov.in/digigov-portal/) | Find the civil aircraft register (VT- registrations by operator), airline data, safety orders and enforcement actions. *Aircraft register is a downloadable list under Aircraft > Registration.* | Open | Directorate General of Civil Aviation | 2026-11-16 |
| [Equasis](https://www.equasis.org/) | Look up a ship's owner, manager, flag history, classification and inspection record by IMO number or name. | Free login | Equasis (EMSA and maritime administrations) | 2026-11-16 |
| [Indian Ports Association](https://www.ipa.nic.in/) | Download cargo traffic statistics for India's major ports, by port and commodity. *Timed out from outside India; URL confirmed by web search.* | Open | Indian Ports Association | 2026-11-16 (not reachable from our checker) |
| [MoRTH road accident reports](https://morth.gov.in/road-accident-in-india) | Download yearly Road Accidents in India reports with deaths by state, city, road type and cause. *morth.nic.in now redirects to morth.gov.in.* | Open | Ministry of Road Transport and Highways | 2026-11-16 |
| [NTES](https://enquiry.indianrail.gov.in/mntes/) | Check live running status, delays, cancellations and diversions of any passenger train. *Captcha on some queries.* | Open | Centre for Railway Information Systems | 2026-11-16 |
| [OpenSky Network](https://opensky-network.org/) | Track aircraft live and request historical flight data for research. *Historical data access is for researchers on application.* | Partly paid | OpenSky Network association | 2026-11-16 |
| [VAHAN dashboard](https://vahan.parivahan.gov.in/vahan4dashboard/) | Count vehicle registrations by state, RTO, vehicle class, fuel and maker over time. *Aggregate statistics only; no individual vehicle or owner lookup.* | Open | Ministry of Road Transport and Highways | 2026-11-16 |
| [VesselFinder](https://www.vesselfinder.com/) | Track ships live by AIS near Indian ports and see recent port calls. *History and satellite AIS are paid.* | Partly paid | VesselFinder Ltd | 2026-11-16 |

## Elections and demographics

| Source | What you can find | Access | Run by | Checked |
|---|---|---|---|---|
| [Census of India](https://censusindia.gov.in/) | Download Census tables down to village and ward level, plus SRS and civil registration vital statistics. *Last completed census is 2011; next is in progress.* | Open | Office of the Registrar General and Census Commissioner | 2026-11-16 |
| [DataMeet india-election-data](https://github.com/datameet/india-election-data) | Download CSVs of parliamentary and assembly election results, candidates and affidavit data. *Not maintained for recent elections.* | Open | DataMeet community | 2026-11-16 |
| [ECI candidate affidavits](https://affidavit.eci.gov.in/) | Download the sworn affidavits candidates file on assets, liabilities, education and criminal cases. | Open | Election Commission of India | 2026-11-16 |
| [ECI results](https://results.eci.gov.in/) | See official constituency-wise counting results, candidate votes and margins for current and recent elections. *Root redirects to the latest election's result pages; older ones need direct links.* | Open | Election Commission of India | 2026-11-16 |
| [ECI statistical reports](https://www.eci.gov.in/statistical-reports) | Download detailed reports on every past Lok Sabha and assembly election: candidates, votes, turnout, electors. *JavaScript site: page shell loaded, content not machine-verified. The ECI site loads every path the same way, so open this in a browser to confirm the page.* | Open | Election Commission of India | 2026-11-16 |
| [IndiaVotes](https://www.indiavotes.com/) | Look up past parliamentary and assembly election results by constituency, party and year. | Open | IndiaVotes | 2026-11-16 |
| [National Family Health Survey](https://www.nfhsiips.in/nfhsuser/index.php) | Download NFHS national, state and district fact sheets and reports on health, fertility and nutrition. *Unit-level data is on the DHS Program site with free registration.* | Open | International Institute for Population Sciences / MoHFW | 2026-11-16 |
| [SHRUG](https://www.devdatalab.org/shrug) | Download village and town level data linking censuses, economic censuses, night lights, elections and more. *Free for non-commercial use.* | Free login | Development Data Lab | 2026-11-16 |
| [TCPD Lok Dhaba](https://lokdhaba.ashoka.edu.in/) | Browse and download cleaned results of every Lok Sabha and assembly election since 1962, with charts. *Did not load on 16 Nov 2026 and may be down.* | Open | Trivedi Centre for Political Data, Ashoka University | 2026-11-16 (not reachable from our checker) |

## Open data portals and datasets

| Source | What you can find | Access | Run by | Checked |
|---|---|---|---|---|
| [CMIE](https://www.cmie.com/) | Subscribe to databases on company financials (Prowess), household surveys (CPHS), projects (CapEx) and unemployment. *Some headline unemployment figures are free.* | Paid | Centre for Monitoring Indian Economy | 2026-11-16 |
| [Dataful](https://dataful.in/) | Search cleaned, documented datasets built from Indian government sources across many sectors. *Many datasets free with login; premium ones are paid.* | Partly paid | Factly | 2026-11-16 |
| [Digital Scholar marketing job-post study](https://digitalscholar.in/blog/digital-marketing-career-in-india/) | Read aggregate role and skill counts from a keyword-selected sample of 358 India-linked postings about emerging marketing jobs, with documented coding methods. *One-time non-random sample with mixed experience levels. It is not a vacancy census, a salary benchmark, or a measure of hiring. Separate dataset reuse terms are unverified.* | Open | Digital Scholar | 2026-12-09 |
| [eSankhyiki](https://esankhyiki.mospi.gov.in/) | Query and download official macro time series such as CPI, IIP, national accounts and PLFS, with an API. | Open | Ministry of Statistics and Programme Implementation | 2026-11-16 |
| [ICRISAT District Level Database](http://data.icrisat.org/dld/) | Download district-level crop area, production, irrigation, rainfall and livestock data from 1966 onwards. *Timed out; URL confirmed by web search. Covers 1966 to 2017.* | Free login | ICRISAT | 2026-11-16 (not reachable from our checker) |
| [India Data Portal](https://indiadataportal.com/) | Explore and chart datasets on agriculture, rural development and financial inclusion, built for journalists. | Open | Indian School of Business (Bharti Institute of Public Policy) | 2026-11-16 |
| [Indiastat](https://www.indiastat.com/) | Search a very large compiled collection of Indian socio-economic statistics by sector and state. | Paid | Datanet India | 2026-11-16 |
| [Justice Hub](https://justicehub.in/) | Find open datasets on courts, judges, legal aid, police and prisons. *Timed out; URL confirmed by web search. budgets.justicehub.in loaded.* | Open | CivicDataLab | 2026-11-16 (not reachable from our checker) |
| [MoSPI](https://www.mospi.gov.in/) | Find official statistics releases: GDP, inflation, industrial output, labour force and consumption surveys. | Open | Ministry of Statistics and Programme Implementation | 2026-11-16 |
| [MoSPI microdata catalogue](https://microdata.gov.in/) | Download unit-level data of national sample surveys, PLFS, ASI and economic censuses. | Free login | Ministry of Statistics and Programme Implementation | 2026-11-16 |
| [National Data and Analytics Platform](https://ndap.niti.gov.in/) | Search cleaned and merged government datasets across sectors, with district level downloads. | Open | NITI Aayog | 2026-11-16 |
| [Open Government Data Platform (data.gov.in)](https://www.data.gov.in/) | Search datasets and APIs published by central and state government departments. *API keys need a free login.* | Open | National Informatics Centre / MeitY | 2026-11-16 |
| [OpenCity](https://data.opencity.in/) | Find city-level datasets for Indian cities: budgets, wards, transport, water, lakes, air quality. *Cloudflare challenge for scripts, so host is live; works in a browser.* | Open | Oorvani Foundation | 2026-11-16 (not reachable from our checker) |
| [RBI Database on Indian Economy (DBIE)](https://data.rbi.org.in/DBIE/) | Download time series on banking, credit, interest rates, forex, balance of payments and state finances. | Open | Reserve Bank of India | 2026-11-16 |
| [Telangana Open Data Portal](https://data.telangana.gov.in/) | Download Telangana government datasets on rainfall, power, health, transport and more. | Open | Government of Telangana | 2026-11-16 |

## Media, internet and platforms

| Source | What you can find | Access | Run by | Checked |
|---|---|---|---|---|
| [Alt News](https://www.altnews.in/) | Search fact-checks of viral claims, images and videos in India. | Open | Pravda Media Foundation | 2026-11-16 |
| [BOOM](https://www.boomlive.in/) | Search fact-checks of viral claims, images, videos and deepfakes in India. | Open | Outcue Media | 2026-11-16 |
| [Cloudflare Radar: India](https://radar.cloudflare.com/in) | See India's internet traffic trends and detect outages and shutdowns by region and network. | Open | Cloudflare | 2026-11-16 |
| [Factly](https://factly.in/) | Search fact-checks and data explainers based on Indian government data. | Open | Factly Media and Research | 2026-11-16 |
| [Google Ads Transparency Center](https://adstransparency.google.com/political?region=IN) | Search election ads run in India on Google and YouTube, with advertiser, spend and targeting. | Open | Google | 2026-11-16 |
| [Google Transparency Report: India removals](https://transparencyreport.google.com/government-removals/government-requests/IN) | See Indian government and court requests to remove content from Google and YouTube, by reason and product. | Open | Google | 2026-11-16 |
| [IFCN verified signatories](https://ifcncodeofprinciples.poynter.org/signatories) | Check which Indian fact-checking outlets are verified signatories of the IFCN code of principles. | Open | International Fact-Checking Network, Poynter | 2026-11-16 |
| [Internet Freedom Foundation](https://internetfreedom.in/) | Read RTI replies, blocking-order analyses, surveillance and facial recognition trackers, and legal filings. | Open | Internet Freedom Foundation | 2026-11-16 |
| [Internet Shutdowns tracker](https://internetshutdowns.in/) | See every recorded internet shutdown in India by state, district, date and stated reason. | Open | SFLC.in | 2026-11-16 |
| [Lumen Database](https://lumendatabase.org/) | Search takedown and legal removal requests sent to platforms, including Indian government and court orders. *Shows a bot check to visitors. Full notice text may need a researcher account.* | Open | Berkman Klein Center, Harvard University | 2026-11-16 |
| [Meta Ad Library](https://www.facebook.com/ads/library/?active_status=all&ad_type=political_and_issue_ads&country=IN) | Search political and issue ads run in India on Facebook and Instagram, with spend ranges and funders. *Returns 403 to scripts; works in a browser. Spend totals are in Ad Library Report.* | Open | Meta | 2026-11-16 (not reachable from our checker) |
| [OONI Explorer: India](https://explorer.ooni.org/country/IN) | Check network measurement evidence of websites and apps blocked in India, by ISP. *Security checkpoint (HTTP 429) for scripts, so host is live; works in a browser.* | Open | Open Observatory of Network Interference | 2026-11-16 (not reachable from our checker) |
| [PIB Fact Check](https://www.pib.gov.in/factcheck.aspx) | See the government's own rebuttals of claims about central government policies and schemes. *Government-run, not independent; treat as an official position.* | Open | Press Information Bureau | 2026-11-16 |
| [Press Sewa Portal (PRGI)](https://presssewa.prgi.gov.in/) | Verify a registered newspaper or periodical title, its owner, publisher and place of publication. *Replaced the old RNI site.* | Open | Press Registrar General of India | 2026-11-16 |
| [TRAI](https://www.trai.gov.in/) | Download telecom subscriber counts by operator and circle, performance indicator reports and tariff orders. | Open | Telecom Regulatory Authority of India | 2026-11-16 |
| [X Transparency Center](https://transparency.x.com/) | Read X's reports on government information and removal requests, and its India IT Rules compliance reports. | Open | X Corp | 2026-11-16 |

## Health, education and welfare data

| Source | What you can find | Access | Run by | Checked |
|---|---|---|---|---|
| [AISHE](https://aishe.gov.in/) | Download higher education survey reports and a directory of universities and colleges with enrolment data. | Open | Ministry of Education | 2026-11-16 |
| [ASER Centre](https://asercentre.org/) | Download the citizen-led survey of rural children's reading and arithmetic levels, by state and district. | Open | Pratham / ASER Centre | 2026-11-16 |
| [CDSCO](https://cdsco.gov.in/) | Find drug approvals, monthly lists of drugs that failed quality tests, and banned drug notifications. | Open | Central Drugs Standard Control Organisation | 2026-11-16 |
| [Clinical Trials Registry - India](https://ctri.nic.in/) | Search registered clinical trials by drug, sponsor, site and investigator. | Open | ICMR National Institute for Research in Digital Health and Data Science | 2026-11-16 |
| [eShram](https://eshram.gov.in/) | See counts of registered unorganised workers by state, occupation, gender and age. *Dashboard only; individual records are not public.* | Open | Ministry of Labour and Employment | 2026-11-16 |
| [HMIS](https://hmis.mohfw.gov.in/) | Get monthly facility-reported health data, such as deliveries, immunisation and deaths, by state and district. *Standard reports are public; some need login.* | Open | Ministry of Health and Family Welfare | 2026-11-16 |
| [NCRB](https://www.ncrb.mha.gov.in/) | Download Crime in India, Accidental Deaths and Suicides in India, and Prison Statistics India reports and tables. *ncrb.gov.in now redirects to ncrb.mha.gov.in. Reports come out one to two years late.* | Open | National Crime Records Bureau | 2026-11-16 |
| [NIRF](https://www.nirfindia.org/) | Read the data each college and university submitted for rankings: faculty, students, placements, finances. | Open | Ministry of Education | 2026-11-16 |
| [PM-JAY dashboard](https://dashboard.nha.gov.in/public/) | See Ayushman Bharat hospital admissions, cards issued and empanelled hospitals by state. *dashboard.pmjay.gov.in timed out; the NHA dashboard address loads.* | Open | National Health Authority | 2026-11-16 |
| [Poshan Tracker](https://www.poshantracker.in/) | See anganwadi-reported child nutrition indicators and beneficiary counts by state and district. | Open | Ministry of Women and Child Development | 2026-11-16 |
| [UDISE+](https://udiseplus.gov.in/) | Get school-level and district data on enrolment, teachers, infrastructure and dropout. *Reports and 'Know Your School' are public.* | Open | Ministry of Education | 2026-11-16 |

## Archives and history of pages

| Source | What you can find | Access | Run by | Checked |
|---|---|---|---|---|
| [Abhilekh Patal](https://www.abhilekh-patal.in/) | Search and read digitised files and records of the National Archives of India. | Free login | National Archives of India | 2026-11-16 |
| [archive.today](https://archive.ph/) | Save a snapshot of a page, including many social media posts, and search existing snapshots. *archive.ph, .today, .is and .md all timed out here; often shows a captcha. Not search-confirmed.* | Open | archive.today (anonymous operator) | 2026-11-16 (not reachable from our checker) |
| [Constitution of India (CLPR)](https://www.constitutionofindia.net/) | Search the Constituent Assembly debates and historical constitutions, linked article by article. | Open | Centre for Law and Policy Research | 2026-11-16 |
| [Gazette of India collection (Internet Archive)](https://archive.org/details/gazetteofindia) | Read scanned Gazette of India issues going back to the 1800s. *Collection confirmed through the archive.org metadata API.* | Open | Internet Archive / Public Resource | 2026-11-16 |
| [Parliament Digital Library](https://eparlib.sansad.in/) | Search scanned Lok Sabha debates, committee reports and papers from 1952, plus pre-independence legislative debates. *Timed out from outside India; URL confirmed by web search.* | Open | Lok Sabha Secretariat | 2026-11-16 (not reachable from our checker) |
| [PIB archive](https://archive.pib.gov.in/) | Search older government press releases, back to the 1990s, that are not on the main PIB site. | Open | Press Information Bureau | 2026-11-16 |
| [South Asia Open Archives](https://www.jstor.org/site/south-asia-open-archives/) | Read free digitised colonial-era reports, census volumes, journals and newspapers from South Asia. | Open | Center for Research Libraries / JSTOR | 2026-11-16 |
| [Wayback Machine](https://web.archive.org/) | See past versions of any web page, including deleted government pages, and save a page as evidence. | Open | Internet Archive | 2026-11-16 |

## Contributing

Corrections matter more than additions. If a link has moved, a portal has started charging, or a description is wrong, please open an issue or a pull request.

To add a source, add an object to `research/entries.json` with these fields and run `python3 build_readme.py`:

```json
{
  "category": "Courts and law",
  "name": "Name of the source",
  "url": "https://...",
  "what": "One sentence on what a journalist can find there.",
  "access": "open | free login | captcha | paid | partly paid",
  "run_by": "Who runs it",
  "status": "ok | unreachable | changed",
  "checked": "YYYY-MM-DD",
  "note": "Optional caveat"
}
```

Please open the link yourself on the day you add it, and keep to the scope above: no people-search services and nothing built on leaked data.

## Related

- [russia-osint](https://github.com/Ghongha007/russia-osint): public records, sanctions lists and open data for investigating Russia
- [china-osint](https://github.com/Ghongha007/china-osint): public records and open data for investigating China
- [usa-osint](https://github.com/Ghongha007/usa-osint): public records and open data for investigating the United States
- [uk-osint](https://github.com/Ghongha007/uk-osint): public records and open data for investigating the United Kingdom
- [ukraine-osint](https://github.com/Ghongha007/ukraine-osint): public records and open data for investigating Ukraine
- [ai-for-osint](https://github.com/Ghongha007/ai-for-osint): AI tools for investigators, with where each runs and its known limits
- [groundline](https://github.com/Ghongha007/groundline): check every sentence of a draft or AI summary against its source documents
- [chat2net](https://github.com/Ghongha007/chat2net): turn a chat or social-media export into a Gephi network
- [osint-skills](https://github.com/Ghongha007/osint-skills): agent skills for verification, geolocation, chronolocation and fact-checking
- [verify-mcp](https://github.com/Ghongha007/verify-mcp): an MCP server with keyless, read-only verification lookups

## Licence

The list is released under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The script is MIT. Compiled by [OSINT JOURNO](https://github.com/OSINT-JOURNO).
