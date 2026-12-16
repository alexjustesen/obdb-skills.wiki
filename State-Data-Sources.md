# US State Data Sources

Official sources for verifying brewery data in Open Brewery DB, by state. State alcohol licensing data is the authoritative layer; there is no national list of brewers.

_Last reviewed: December 15, 2026. Sources were checked to resolve, but each row should be confirmed by a maintainer before agents rely on it._

**Summary:** 24 of 51 jurisdictions publish a full list you can download or query, 20 offer a lookup tool, and 7 have no usable statewide source. 15 also publish expired, closed or non-renewed licenses (the "Closure lead" column).

**How to use state lists:** use them to find new breweries, not to confirm closures. Permits run for a year and outlast a closure by months, so confirm every closure with news coverage or the brewery's own posts. The "Can't see" column lists the Open Brewery DB types each source misses; Connecticut and Vermont have been tested so far.

## National sources

TTB does [not publish a list of brewers](https://www.ttb.gov/resources/data-statistics/list-of-permittees) because taxpayer records are protected.

| Source | What it covers | Access | Use for |
| --- | --- | --- | --- |
| [TTB List of Permittees](https://www.ttb.gov/resources/data-statistics/list-of-permittees) | Wine producers, spirits producers, importers, wholesalers. No brewers. | CSV and JSON, weekly | Cideries (wine producer list; skip meaderies) |
| [TTB Frequently Requested Listings](https://catalog.data.gov/dataset/frequently-requested-listings) | Includes brewery count by state | data.gov catalog | Sanity-checking coverage per state |
| [Brewers Association state guild directory](https://www.brewersassociation.org/government-affairs/legal-resources/state-guilds/) | Every state guild | Web page | Finding guild member lists |
| [Brewers Association brewery directory](https://www.brewersassociation.org/directories/breweries/) | National brewery directory | Web search | Leads only; check terms before systematic use |
| State business entity registries (Secretary of State) | Entity status: active, dissolved, revoked | Varies | Closure leads only: a dissolved entity starts the search, it does not confirm a closure |
| [Geocodio](https://www.geocod.io/docs/) | Address validation and coordinates | API, batch up to 10,000 | Checking addresses; setting latitude and longitude |

## Northeast

| State | Agency | Best public data | Access | Brewery license classes | Can't see (OBDB types) | Closure lead (not evidence) | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Connecticut | DCP Liquor Control | [Data, rosters and verification](https://portal.ct.gov/dcp/liquor-control/data-rosters-and-verification): pre-set roster "Beer Manufacturers and Craft Cafes" | Excel export, no login | Manufacturer of Beer | Tested: brewpub, cidery, contract, taproom, beergarden, non-alcoholic brewers | License status in eLicense lookup; DCP publishes suspensions | Class codes in the export to confirm |
| Maine | BABLO | [License Data](https://www1.maine.gov/dafs/bablo/liquor-licensing/license-data) | Excel, monthly | Brewery, Small Brewery | Untested; likely: brewpub, cidery, contract, taproom, beergarden, non-alcoholic | Status and expiration date fields | Use BELLS for one license's current status |
| Massachusetts | ABCC | [ABCC Active Licenses](https://www.mass.gov/info-details/abcc-active-licenses): Active State Licenses list; ePLACE search | List download; ePLACE CSV export, no login | Farmer Brewery and other state manufacturer licenses | Untested; likely: brewpub, cidery, contract, taproom, beergarden, non-alcoholic | Expiration dates in ePLACE |  |
| New Hampshire | Liquor Commission | [Licensee Lookup](https://www.enforcement.liquor.nh.gov/licensing); commission agendas list new licenses | HTML lookup | Beverage Manufacturer, Brew Pub, Tenant Brewer | Untested; likely: cidery, contract, taproom, beergarden, non-alcoholic | Not confirmed |  |
| New Jersey | Division of ABC | [ABC library](https://www.nj.gov/oag/abc/library_notices.htm): monthly licensee list | Report downloads | Plenary, Limited, Restricted Brewery; Cidery and Meadery | Untested; likely: brewpub, contract, taproom, beergarden, non-alcoholic. The Cidery and Meadery class includes mead-only producers: filter them out | Not confirmed |  |
| New York | State Liquor Authority | [Active Licenses](https://data.ny.gov/d/9s3h-dpkz) and [Inactive Licenses](https://data.ny.gov/d/6dg3-2z7i) on data.ny.gov | Open data API | Brewer-type classes (confirm codes) | Untested; likely: brewpub, cidery, contract, taproom, beergarden, non-alcoholic | Yes: inactive dataset | Check refresh rate |
| Pennsylvania | PLCB | [PLCB+ license search](https://www.pa.gov/agencies/lcb/licensing/search-licenses) | HTML lookup; no bulk roster | Brewery (G), Brewery Pub (GP), Brewery Storage (GS) | Untested; likely: cidery, contract, taproom, beergarden, non-alcoholic | Not exposed |  |
| Rhode Island | DBR | [Liquor page](https://dbr.ri.gov/real-estate-and-commercial-licensing/liquor): report generator ("Brewery and Distillery and Winery", "Brewpub") | Report tool | Brewery, Brewpub | Untested; likely: cidery, contract, taproom, beergarden, non-alcoholic | Not confirmed | Retail licenses are municipal |
| Vermont | Department of Liquor and Lottery, Division of Liquor Control | [Licensee databases](https://liquorcontrol.vermont.gov/enforcement/suspended-licenses): embedded Power BI reports "License_Status" and "unrenewed" | Public Power BI "publish to web"; read-only public query tested; UI export not verified | `Malt Manufacturer`; `Vinous Manufacturer` for further cidery research. `MMFM` rows are farmers-market permits, not independent brewery premises | Tested: Malt Manufacturer includes brewpubs and some cideries. It misses Vinous-only cideries and can miss contract brands and retail-only taprooms; non-alcoholic and beer-garden coverage unverified | Yes: expired/unrenewed licenses are leads only, not closure evidence | Tested December 15, 2026; details and reuse caveat below |

## Midwest

| State | Agency | Best public data | Access | Brewery license classes | Can't see (OBDB types) | Closure lead (not evidence) | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Illinois | Liquor Control Commission | [License Lookup](https://ilccportal.illinois.gov/license/s/license-lookup) | HTML lookup | Class 1 Brewer, Class 3 Brewer, Brew Pub | Untested; likely: cidery, contract, taproom, beergarden, non-alcoholic | ILCC posts daily ceased and recently expired licenses (location to confirm) |  |
| Indiana | Alcohol and Tobacco Commission | [Alcohol Permit Database](https://www.in.gov/atc/alcohol-permit-resources/alcohol-permit-database) | Embedded database, free Excel export | Brewer, Small Brewer | Untested; likely: brewpub, cidery, contract, taproom, beergarden, non-alcoholic | Statuses incl. escrow and pending; no closed status | Paid bulk download also exists ($150+) |
| Iowa | Department of Revenue | GovConnectIowa [Search for a License](https://revenue.iowa.gov/resources/govconnectiowa-help/license-admin-portal-help) | HTML search with custom reports, no login | Class A Beer (BAN), Special Class A (BP), Brewer's Certificate (CB) | Untested; likely: cidery, contract, taproom, beergarden, non-alcoholic | Status and license dates |  |
| Kansas | KDOR Alcoholic Beverage Control | [Active Liquor Licensees](https://www.kdor.ks.gov/apps/LiquorLicensee/Active.aspx) | Database search, current to the day | Microbrewery, Manufacturer | Untested; likely: brewpub, cidery, contract, taproom, beergarden, non-alcoholic | Effective-to dates only |  |
| Michigan | Liquor Control Commission | [Licensing Lists](https://www.michigan.gov/lara/bureau-list/lcc/licensing-list): master license list | Excel, weekly | Brewer, Micro Brewer, Brewpub | Untested; likely: cidery, contract, taproom, beergarden, non-alcoholic | Active, conditional, escrowed only |  |
| Minnesota | DPS Alcohol and Gambling Enforcement | [Public Data Access](https://app.dps.mn.gov/AGEDIS5/DataAccess/pages/welcome) | HTML lookup | Brewer, Small Brewer | Untested; likely: brewpub, cidery, contract, taproom, beergarden, non-alcoholic | Not exposed | Taprooms licensed by cities |
| Missouri | Division of Alcohol and Tobacco Control | [ATC reports](https://atc.dps.mo.gov/reports/) on data.mo.gov | Open data API, CSV or Excel, every business day | Microbrewery, Manufacturer | Untested; likely: brewpub, cidery, contract, taproom, beergarden, non-alcoholic | Yes: Not Renewed and Out-of-Business datasets | Active files exclude suspensions |
| Nebraska | Liquor Control Commission | [Liquor Licenses GIS layer](https://giscat.ne.gov/agencyext/rest/services/Liquor_Licenses_LCC/FeatureServer/0) | ArcGIS REST API (JSON, GeoJSON) | Craft Brewery; filter by license type | Untested; likely: brewpub, cidery, contract, taproom, beergarden, non-alcoholic | Not confirmed |  |
| North Dakota | Office of State Tax Commissioner | [Alcohol License Lookup](https://www.tax.nd.gov/excise-special-and-other-taxes/alcohol-tax) | HTML lookup by number or type | Brewer Taproom, Microbrew Pub, Manufacturing (brewery) | Untested; likely: cidery, contract, taproom, beergarden, non-alcoholic | Active only | Taprooms also need an AG or local retail license |
| Ohio | Division of Liquor Control | [Liquor Control Information](https://com.ohio.gov/divisions-and-programs/liquor-control/renewal-existing-permit-info/guides-and-resources/liquor-control-information) reports | Searchable Power BI report, nightly; no export | A-1, A-1c, A-1-A | Untested; likely: brewpub, cidery, contract, taproom, beergarden, non-alcoholic | Yes: Safekeeping and Closing Authority report; unfiled renewals |  |
| South Dakota | Department of Revenue | None found | None | Microbrewery, Malt Beverage Manufacturer | Untested; likely: brewpub, cidery, contract, taproom, beergarden, non-alcoholic | None | Records request |
| Wisconsin | Department of Revenue | [Alcohol Beverage Permit Listings](https://www.revenue.wi.gov/Pages/ISE/excise.aspx): beer permit list | Excel | Brewer, Brewpub | Untested; likely: cidery, contract, taproom, beergarden, non-alcoholic | Not confirmed | Retail licenses are municipal |

## South and DC

| State | Agency | Best public data | Access | Brewery license classes | Can't see (OBDB types) | Closure lead (not evidence) | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Alabama | ABC Board | None found | None | Manufacturer, Brewpub | Untested; likely: cidery, contract, taproom, beergarden, non-alcoholic | None | Records request |
| Arkansas | DFA Alcoholic Beverage Control | [Permitted locations and permit changes](https://www.dfa.arkansas.gov/office/alcohol-beverage-control/permit-changes/) | Excel permits monthly; weekly and monthly change reports | Small Brewery, Small Brewery–Wholesale | Untested; likely: brewpub, cidery, contract, taproom, beergarden, non-alcoholic | Yes: monthly approved permit changes |  |
| Delaware | OABCC | None verified | None | Brewery | Untested; likely: brewpub, cidery, contract, taproom, beergarden, non-alcoholic | None |  |
| District of Columbia | ABCA | [Current Alcohol License Holders](https://abca.dc.gov/page/current-alcohol-license-holders) | XLSX and PDF, monthly | Manufacturer (brewery); Brew Pub endorsement | Untested; likely: cidery, contract, taproom, beergarden, non-alcoholic | Yes: status incl. safekeeping; expiration |  |
| Florida | DBPR Alcoholic Beverages and Tobacco | [Public records](https://www2.myfloridalicense.com/alcoholic-beverages-and-tobacco/public-records/) | CSV, daily | Manufacturer of Malt Beverages (CMB) | Untested; likely: brewpub, cidery, contract, taproom, beergarden, non-alcoholic | Yes: Closed, Revoked, Expired, Relinquished statuses |  |
| Georgia | Department of Revenue | [Active Alcohol Licenses](https://dor.georgia.gov/active-alcohol-licenses) | XLSX, quarterly | Brewery, Brewpub | Untested; likely: cidery, contract, taproom, beergarden, non-alcoholic | Only by comparing quarterly files |  |
| Kentucky | Alcoholic Beverage Control | [License lookup and active license reports](https://www.abc.ky.gov/newstatic_Info.aspx?static_ID=737) | HTML lookup and reports | Brewer, Microbrewery | Untested; likely: brewpub, cidery, contract, taproom, beergarden, non-alcoholic | Not confirmed |  |
| Louisiana | Office of Alcohol and Tobacco Control | [Search for issued licenses](https://laatcabc.atc.la.gov/) | HTML lookup, no login | To confirm | Untested: classes unconfirmed; likely cidery, contract, taproom, beergarden, non-alcoholic | Not confirmed |  |
| Maryland | Alcohol, Tobacco and Cannabis Commission | [Verify a license or permit](https://atcc.maryland.gov/licenses-permits/verify-license-or-permit) | HTML lookup, nightly | Class 5 Brewery, Class 6 Pub-Brewery, Class 7 Micro-Brewery, Class 8 Farm Brewery | Untested; likely: cidery, contract, taproom, beergarden, non-alcoholic | Yes: Expired-Pending, Suspended, Closed | Records include owners' names; don't copy them |
| Mississippi | DOR Alcoholic Beverage Control | [ABC permit search](https://www.dor.ms.gov/abc-permits) | HTML list | Brewpub, small craft brewery | Untested; likely: cidery, contract, taproom, beergarden, non-alcoholic | None | Last updated May 2022 |
| North Carolina | ABC Commission | [Permit search](https://abc.nc.gov/search/Permit) | HTML lookup | Brewery | Untested; likely: brewpub, cidery, contract, taproom, beergarden, non-alcoholic | Not confirmed |  |
| Oklahoma | ABLE Commission | [Listing of licensees by license type](https://oklahoma.gov/able-commission/brand-registration/brand-registration-reports/listing-of-licensees-by-license-type.html) | XLS per license type, monthly | Brewer, Small Brewer, Brew Pub, Self-Distribution | Untested; likely: cidery, contract, taproom, beergarden, non-alcoholic | Only by comparing monthly files |  |
| South Carolina | DOR Alcohol Beverage Licensing | [License searches](https://www.dor.sc.gov/alcohol-beverage-licensing-abl/license-searches-abl-resources) | HTML lookup (MyDORWAY) | Brewery permit | Untested; likely: brewpub, cidery, contract, taproom, beergarden, non-alcoholic | Yes: suspended and revoked search |  |
| Tennessee | Local beer boards; TN ABC (high gravity) | [Beer board directory](https://www.tn.gov/revenue/taxes/beer-taxes/registration-and-licensing/beer-board.html); [TN ABC license search](https://rlpsmobile.abc.tn.gov/LicenseSearch/LicenseSearchIndex) | Local boards; state lookup | High-gravity manufacturer (state) | Untested: covers only high-gravity makers, so most breweries (local permits), plus cidery, contract, taproom, beergarden, non-alcoholic | None statewide | Ordinary beer permits are local |
| Texas | TABC | [TABC License Information](https://data.texas.gov/dataset/TABC-License-Information/7hf9-qc9f) | Open data API, daily | Brewer's License (BW), Brewpub (BP) | Untested; likely: cidery, contract, taproom, beergarden, non-alcoholic | Yes: inactive status and dates |  |
| Virginia | Virginia ABC | [Find a License](https://www.abc.virginia.gov/licenses/find-a-license) plus downloadable XLSX | XLSX and search | Brewery, Limited Brewery | Untested; likely: brewpub, cidery, contract, taproom, beergarden, non-alcoholic | Current licenses only |  |
| West Virginia | ABCA | [Resident Brewer list](https://abca.wv.gov/about/forms-and-applications) | PDF, updated periodically | Resident Brewer, Brewpub | Untested; likely: cidery, contract, taproom, beergarden, non-alcoholic | Only by comparing versions |  |

## West

| State | Agency | Best public data | Access | Brewery license classes | Can't see (OBDB types) | Closure lead (not evidence) | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Alaska | AMCO | [AK-ACCIS public search](https://www.commerce.alaska.gov/web/amco/) | HTML lookup | Brewery Manufacturer (BML), Brewery Retail (BRL), Brewpub | Untested; likely: cidery, contract, taproom, beergarden, non-alcoholic | Not confirmed | AMCO warns data may not be current |
| Arizona | Department of Liquor Licenses and Control | [Search issued licenses](https://dllc.azliquor.gov/azdlprod/pub/Default.aspx?PossePresentation=LicenseSearch) | HTML lookup | 003 In-State Microbrewery, 001 In-State Producer | Untested; likely: brewpub, cidery, contract, taproom, beergarden, non-alcoholic | Yes: inactive and expired searches |  |
| California | ABC | [Licensing Reports](https://www.abc.ca.gov/licensing/licensing-reports/): daily data export | Zipped CSV, each business day | Type 01 Beer Manufacturer, 23 Small Beer Manufacturer, 75 Brewpub | Untested; likely: cidery, contract, taproom, beergarden, non-alcoholic | Yes: surrendered (monthly), pending non-renewal, revocations |  |
| Colorado | Liquor Enforcement Division | [Liquor license lists](https://sbg.colorado.gov/liquor-license-lists) | XLSX and PDF, monthly | Manufacturer (brewery), Brew Pub | Untested; likely: cidery, contract, taproom, beergarden, non-alcoholic | Yes: recently expired and surrendered; pending renewals |  |
| Hawaii | County liquor commissions | None statewide | Local | Class 1 Manufacturer, Class 14 Brewpub, Class 18 Small Craft Producer Pub | Untested; likely: cidery, contract, taproom, beergarden, non-alcoholic | None | Four counties |
| Idaho | ISP Alcohol Beverage Control | [License search](https://apps.isp.idaho.gov/AbcReporting/license/search) | HTML lookup | Brewer, Brewer's Retail | Untested; likely: brewpub, cidery, contract, taproom, beergarden, non-alcoholic | Not confirmed |  |
| Montana | Department of Revenue | None verified | None | Micro, domestic small and large brewery | Untested; likely: brewpub, cidery, contract, taproom, beergarden, non-alcoholic | None |  |
| Nevada | Department of Taxation | [List of Alcohol Manufacturers](https://tax.nv.gov/wp-content/uploads/2025/08/LIST-OF-ALCOHOL-MANUFACTURERS-AS-OF-SEPTEMBER-1-2026.pdf) | PDF, periodic | Brewer, Brew Pub | Untested; likely: cidery, contract, taproom, beergarden, non-alcoholic | Expiration dates | URL changes with each new list |
| New Mexico | RLD Alcoholic Beverage Control | [ABC licensing](https://www.rld.nm.gov/abc/licensing/): NM-PLUS public search | HTML lookup; full list by records request ($100) | Small Brewer, Craft Brewer | Untested; likely: brewpub, cidery, contract, taproom, beergarden, non-alcoholic | Not confirmed |  |
| Oregon | OLCC | [Licensing activity](https://www.oregon.gov/olcc/lic/pages/licensing_activity.aspx): all alcohol licensed businesses on data.oregon.gov | Open data CSV and API | Brewery, Brewery-Public House | Untested; likely: cidery, contract, taproom, beergarden, non-alcoholic | Yes: expired and inactive dates; non-renewals dataset |  |
| Utah | DABS | [License information](https://abs.utah.gov/licenses-permits/license-information/): licensee list | List; format to confirm | MB Manufacturing - Brewery | Untested; likely: brewpub, cidery, contract, taproom, beergarden, non-alcoholic | Active only |  |
| Washington | Liquor and Cannabis Board | [Licensee List](https://lcb.wa.gov/taxreporting/licensee-list): Domestic and Microbreweries | List download | Domestic Brewery, Microbrewery | Untested; likely: brewpub, cidery, contract, taproom, beergarden, non-alcoholic | Yes: 30-day report of discontinued licenses |  |
| Wyoming | Liquor Division | None verified | None | Manufacturer (malt beverages) | Untested; likely: brewpub, cidery, contract, taproom, beergarden, non-alcoholic | None |  |

## Corroborating lists

These lists cover what a state license list can't: the types in the Can't see column, and whether a brewery is still open. They are tier 4 leads. Most carry only a copyright notice, so cite individual entries and confirm each one; copy a whole list only with the publisher's permission. Checked December 15, 2026: each list was opened and its footer or terms page read.

Multi-state lists:

| List | States found | Logs closures | Reuse terms |
| --- | --- | --- | --- |
| [Two Beer Dudes state trends pages](https://www.twobeerdudes.com/establishments/trends/nj) (one per state code) | NJ, NY, PA, RI, VT, IL, IN, IA, MI, MN, MO, NE, ND, OH, SD, WI, AR, DE, DC | Yes, dated | Copying, distributing or derivative works need written consent; no scraping ([terms](https://www.twobeerdudes.com/terms)) |
| [CraftJacks: New England's 2026 openings and closings](https://www.craftjacks.com/data/new-england-openings-and-closings-2026) | CT, ME, MA, NH | Yes, dated | Personal use only; written permission to copy, republish or scrape ([terms](https://www.craftjacks.com/terms)) |
| [Beer Me! state pages](https://beerme.com/region.php?74=) | IA, KS | Yes | No terms found |

By state:

| State | List | Kind | Logs closures | Reuse terms |
| --- | --- | --- | --- | --- |
| Connecticut | [Connecticut Craft Brewers Guild directory](https://www.connecticut.beer/breweries) | Guild directory | No | No terms found |
| Connecticut | [CTMQ Breweries, Brewpubs & Cideries](https://www.ctmq.org/breweries-brewpubs/) | Tracker | Yes, closed since 2010 plus planning | Copyright notice only; its disclaimer covers accuracy, not reuse |
| Maine | [Maine Brewers' Guild directory](https://mainebrewersguild.org/visit-breweries/our-breweries/) | Guild directory | No | Personal, non-commercial use only; written permission to copy or republish |
| Massachusetts | [Massachusetts Brewers Guild directory](https://www.massbrewersguild.org/breweries) | Guild directory | No | Copyright notice only |
| New Hampshire | [New Hampshire Brewers Association directory](https://nhbrewers.org/breweries/) | Guild directory | No | No terms found |
| New Jersey | [Brewers Guild of New Jersey directory](https://www.brewersguildnj.com/) | Guild directory | No | Copyright notice only |
| New Jersey | [New Jersey Breweries & Brewpubs](https://newjerseycraftbeer.com/new-jersey-breweries/) | Tracker | Yes | Site terms; no republication permission |
| New York | [New York State Brewers Association directory](https://newyorkcraftbeer.com/members/) | Guild directory | No | Personal, non-commercial viewing only; no copying |
| Pennsylvania | [Brewers of Pennsylvania directory](https://www.brewersofpa.org/breweries) | Guild directory | No | Copyright notice only |
| Pennsylvania | [Breweries in PA: closings](https://breweriesinpa.com/category/closing/) | News roundup | Yes | Copyright notice only |
| Rhode Island | [Rhode Island Brewers Guild directory](https://www.ribrewersguild.org/breweries) | Guild directory | No | No terms found |
| Vermont | [Vermont Brewers Association directory](https://www.vermontbrewers.com/breweries/) | Guild directory | No | No terms found; automated access hit a bot challenge on December 15, 2026. Do not bypass it or bulk-copy the directory |
| Illinois | [Illinois Craft Brewers Guild directory](https://web.illinoisbeer.org/Brewer-Members) | Guild directory | No | Copyright notice only |
| Indiana | [Indiana Brewers Guild directory](https://drinkin.beer/members/breweries/) | Guild directory | No | Copyright notice only |
| Iowa | [Iowa Brewers Guild directory](https://www.iowabeer.org/brewerymemberdirectory/) | Guild directory | No | No terms found |
| Kansas | [Kansas Craft Brewers Guild directory](https://kansascraftbrewersguild.com/pages/brewery-members) | Guild directory | No | Copyright notice only |
| Michigan | [Michigan Brewers Guild directory](https://www.mibeer.com/Breweries) | Guild directory | No | Copyright notice only |
| Minnesota | [Minnesota Craft Brewers Guild directory](https://members.mncraftbrew.org/atlas/directory/category/breweries-&-brewpubs) | Guild directory | No | No terms found |
| Missouri | [Missouri Craft Brewers Guild directory](https://www.mocraftbeer.com/brewery-members) | Guild directory | No | No terms found |
| Nebraska | [Nebraska Beer Guide map](https://nebraskabeerguide.com/map/) | Tracker | No | Copyright notice only |
| Nebraska | [Visit Nebraska — Breweries & Microbreweries](https://visitnebraska.com/agritourism/breweries-microbreweries) | Tourism directory | No | No terms found |
| North Dakota | [North Dakota Brewers Guild directory](https://ndbrewersguild.com/brewers-members/) | Guild directory | No | No terms found |
| North Dakota | [North Dakota Beer Guide map](https://northdakotabeerguide.com/map/) | Tracker | No | No terms found |
| Ohio | [Ohio Craft Brewers Association directory](https://ohiocraftbeer.org/ohio-breweries/) | Guild directory | No | Copyright notice only |
| South Dakota | [South Dakota Craft Beer passport breweries](https://southdakotacraftbeer.com/breweries/) | Guild directory | No | No terms found |
| South Dakota | [South Dakota Beer Guide map](https://southdakotabeerguide.com/map/) | Tracker | No | No terms found |
| Wisconsin | [Wisconsin Brewers Guild directory](https://www.wisconsinbrewersguild.com/breweries) | Guild directory | No | Copyright notice only |
| Alabama | [Alabama Beer Guide map](https://alabamabeerguide.com/map/) | Tracker | No | Copyright notice only |
| Arkansas | [Arkansas Brewers Guild directory](https://arkansasbrewersguild.com/meet-our-members/breweries) | Guild directory | No | No terms found |
| Delaware | [Delaware Brewers Guild directory](https://delawarebrewersguild.org/) | Guild directory | No | No terms found |
| Delaware | [Delaware Beer History: active breweries](https://delawarebeerhistory.com/active-breweries/) | Tracker | No | Copyright notice only |
| District of Columbia | [DC Brewers' Guild directory](https://www.dcbg.org/members) | Guild directory | No | No terms found |
| Florida | [Florida Brewers Guild directory](https://floridabrewers.org/brewery-members) | Guild directory | No | Copyright notice only |
| Florida | [Florida Breweries, Wineries & Distilleries](https://flbwd.com/) | Tracker | Yes | No wholesale scraping; no republication license |
| Florida | [Florida Brewery Database (Drink Local Florida)](http://www.drinklocalflorida.com/breweries.html) | Tracker | Yes | Viewing only; republishing needs written consent |
| Georgia | [Georgia Craft Brewers Guild directory](https://web.georgiacraftbrewersguild.org/Brewery-Members) | Guild directory | No | Copyright notice only |
| Kentucky | [Kentucky Guild of Brewers directory](https://www.kygbrewers.org/brewerymembers) | Guild directory | No | No terms found |
| Louisiana | [Louisiana Craft Brewers Guild directory](https://www.labeer.org/memberdirectory) | Guild directory | No | No terms found |
| Maryland | [Brewers Association of Maryland directory](https://marylandbeer.org/current-members/) | Guild directory | No | Copyright notice only |
| Mississippi | [Exploring Mississippi Breweries & Taprooms](https://visitmississippi.org/experiences/mississippi-breweries-taprooms/) | Tourism directory | No | No terms found |
| North Carolina | [North Carolina Craft Brewers Guild directory](https://memberleap.com/members/directory/search_nccb.php?breweries=X&org_id=NCCB) | Guild directory | No | No terms found |
| Oklahoma | [Oklahoma Craft Brewers Association directory](https://craftbeerok.org/breweries/) | Guild directory | No | No terms found |
| South Carolina | [South Carolina Brewers Guild directory](https://www.scbeer.org/find-a-brewery.html) | Guild directory | No | No terms found |
| Tennessee | [Tennessee Craft Brewers Guild directory](https://tncraftbrewers.org/project/brewery-members/) | Guild directory | No | No terms found |
| Texas | [Texas Craft Brewers Guild directory](https://texascraftbrewersguild.org/directory-brewery-members/) | Guild directory | No | Copyright notice only |
| Virginia | [Virginia Craft Brewers Guild directory](https://www.virginiacraftbrewers.org/vcbg-brewery-map/) | Guild directory | No | Copyright notice only |
| West Virginia | [WV Brewery Master List](https://brilliantstream.com/lists-maps/wv-brewery-master-list/) | Tracker | No | Copyright notice only |
| Alaska | [Brewers Guild of Alaska directory](https://web.brewersguildofalaska.org/atlas/directory/category/brewery) | Guild directory | No | No terms found |
| Arizona | [Arizona Craft Brewers Guild directory](https://chooseazbrews.com/breweries) | Guild directory | No | No terms found |
| California | [California Craft Brewers Association directory](https://californiacraftbeer.com/brewery-map/) | Guild directory | No | Copyright notice only |
| Colorado | [Colorado Brewers Guild directory](https://coloradobeer.org/members/breweries/) | Guild directory | No | Copyright notice only |
| Colorado | [Colorado Breweries by the Numbers in 2025](https://www.coloradobrewerylist.com/colorado-breweries-by-the-numbers-in-2025/) | Tracker | Yes | No terms found |
| Hawaii | [Hawaiian Craft Brewers Guild directory](https://www.hawaiibeer.org/) | Guild directory | No | No terms found |
| Hawaii | [The Year in Beer: Who Opened, Who Closed and Best Hawai‘i Beers of 2025](https://www.honolulumagazine.com/year-beer-best-hawaii-beers-2025/) | News roundup | Yes | No terms found |
| Idaho | [Idaho Brewers United directory](https://www.idahobrewers.org/find-a-brewery) | Guild directory | No | No terms found |
| Montana | [Montana Brewers Association directory](https://montanabrewers.org/breweries/) | Guild directory | No | Copyright notice only |
| Nevada | [Nevada Craft Brewers Association directory](https://www.nvbeer.com/members) | Guild directory | No | No terms found |
| New Mexico | [New Mexico Brewers Guild directory](https://nmbeer.org/brewery-members) | Guild directory | No | No terms found |
| Oregon | [Oregon Brewers Guild directory](https://www.oregoncraftbeer.org/brewery-members) | Guild directory | No | No terms found |
| Oregon | [RIP 29+ Oregon Breweries, Taprooms & Cidery that Closed in 2025](https://newschoolbeer.com/home/2026/1/rip-29-oregon-breweries-cidery-amp-taprooms-that-closed-in-2025) | News roundup | Yes | No terms found |
| Utah | [Utah Brewers Guild directory](https://utahbrewersguild.org/our-members) | Guild directory | No | Copyright notice only |
| Washington | [Washington Beer Blog Brewery Maps](https://washingtonbeerblog.com/washington-breweries/) | Tracker | No | Copyright notice only |
| Wyoming | [Wyoming Craft Brewers Guild directory](https://www.wyocraftbrewersguild.com/breweries/) | Guild directory | No | No terms found |

## Vermont dry-run findings — December 15, 2026

- **Access:** the licensee page embeds two Power BI government-cloud public reports, titled `License_Status` and `unrenewed`. Their public resource keys are in the iframe URLs. The tested read-only access used the public report's `modelsAndExploration` metadata and `querydata` endpoint with the same resource key, without authentication or bypassing access controls. No downloadable CSV or UI export was verified.
- **Reuse remains unresolved:** the state page says "All rights reserved"; the linked [Vermont web policies](https://www.vermont.gov/policies) do not explicitly grant bulk reuse or address automated queries. Public access and a working query endpoint are not a reuse license. Confirm permission or applicable terms before future bulk extraction/redistribution. The technical test was user-authorized, which is not permission from the publisher.
- **Snapshot, not statewide brewery totals:** filtering `License_Status` to `Malt Manufacturer` returned 121 license rows: 77 active and 44 expired. A separate `MMFM` check returned 16 farmers-market permit rows (4 active, 12 expired); exclude those as independent premises. These are licenses, not unique breweries. No report refresh timestamp was captured, and the Vinous Manufacturer class was not audited.
- **Fields and normalization:** retain the corporate/legal name, DBA, license number, license class/status, license dates, and premises fields. Put DBA in `name` and the legal name in `alternate_name`/`trade_name`; preserve status annotations such as `(OOB)` separately rather than treating them as part of the brewery name. The source has no website column. Never publish owners' personal names or private residential addresses.
- **Coverage:** Malt Manufacturer includes brewpubs (for example, Madison) and cideries (Stowe Cider and Vermont Hard Cider Company), so neither type is categorically absent. Research `Vinous Manufacturer` and the [TTB wine-producer list](https://www.ttb.gov/resources/data-statistics/list-of-permittees) for cideries not covered by the malt class; skip mead-only producers. Contract brands, retail-only taprooms, and non-alcoholic brewers need independent discovery. The guild directory could not be checked beyond its bot challenge.
- **Identity and premises:** different licenses can represent a production plant, old premises, a farmers market, or the same business under a legal name. For example, Manchester Brewing Company, LLC corresponds to Lost Marble at the same public location; do not infer a rebrand from the legal name alone. Verify public access before proposing additional locations.
- **Locality mismatches:** St. Albans/Saint Albans, Essex/Essex Junction, Newport Town/Newport, Braintree/Randolph, and Tunbridge/Chelsea can differ between licensed and published visiting addresses. Exact-city matching produced false reverse misses. Compare street, postal code, region/country, and identity together; a shared ZIP or brand name alone does not establish a location.
- **Status:** an active license did not establish operation, and an expired license did not establish closure. Vermont Pub & Brewery's license was still active after its reported November 14, 2026 closure ([WCAX](https://www.wcax.com/2026/10/27/vermont-pub-brewery-announces-closure-after-almost-38-years/)); Lost Nation's expired license conflicted with its [current taproom site](https://lostnationbrewing.com/). Resolve such cases with brewery announcements or dated news, not license status alone.

## Notes

- **No statewide source:** Alabama, Delaware, Montana, South Dakota, Wyoming. Hawaii and Tennessee license breweries locally.
- **Active-only lists:** where a state only publishes active licenses, a license disappearing between two downloads is a lead for a closure search, never evidence on its own. Keep every snapshot.
- **Local taproom licenses:** Minnesota and North Dakota taprooms and many retail licenses are issued by cities or counties, so state lists can lag on openings.
- **Personal data:** some license records include owners' names. Never copy a person's name or a residential address into the dataset, a pull request or an issue.
- **Home-based breweries:** exclude licensed breweries that appear to operate from a private home or residence, even with an active license. Connecticut's list had three. Signs: a house on a residential street, no taproom or public hours, and a license address that matches the owner's mailing address. **Farm breweries are the exception:** they belong in the dataset, so research them instead. Confirm a farm brewery license or self-description, that it's operating, how the public visits (tasting room, farm stand, seasonal hours, events), and the visiting address it publishes.
- **Matching state lists:** most state lists have no websites, so matching runs on names and addresses alone. In Connecticut only 40 of 152 license rows matched with high confidence. Review every match, including matches to open records.
- **Cideries:** most states file cideries under wine licenses; the TTB wine producer list covers them nationally.
- **Meaderies:** excluded from the dataset. Drop mead-only producers found in wine or cider license classes (such as New Jersey's Cidery and Meadery class); a brewery or cidery that also makes mead stays.
- **Terms of use:** check each portal's terms before automating it.
