<html><head></head><body><h1>US State Data Sources</h1>
<p>Official sources for verifying brewery data in Open Brewery DB, by state. State alcohol licensing data is the authoritative layer; there is no national list of brewers.</p>
<p><em>Last reviewed: December 15, 2026. Sources were checked to resolve, but each row should be confirmed by a maintainer before agents rely on it.</em></p>
<p><strong>Summary:</strong> 24 of 51 jurisdictions publish a full list you can download or query, 20 offer a lookup tool, and 7 have no usable statewide source. 15 also publish expired, closed or non-renewed licenses (the "Closure lead" column).</p>
<p><strong>How to use state lists:</strong> use them to find new breweries, not to confirm closures. Permits run for a year and outlast a closure by months, so confirm every closure with news coverage or the brewery's own posts. The "Can't see" column lists the Open Brewery DB types each source misses; only Connecticut has been tested so far.</p>
<h2>National sources</h2>
<p>TTB does <a href="https://www.ttb.gov/resources/data-statistics/list-of-permittees">not publish a list of brewers</a> because taxpayer records are protected.</p>

Source | What it covers | Access | Use for
-- | -- | -- | --
TTB List of Permittees | Wine producers, spirits producers, importers, wholesalers. No brewers. | CSV and JSON, weekly | Cideries (wine producer list; skip meaderies)
TTB Frequently Requested Listings | Includes brewery count by state | data.gov catalog | Sanity-checking coverage per state
Brewers Association state guild directory | Every state guild | Web page | Finding guild member lists
Brewers Association brewery directory | National brewery directory | Web search | Leads only; check terms before systematic use
State business entity registries (Secretary of State) | Entity status: active, dissolved, revoked | Varies | Closure leads only: a dissolved entity starts the search, it does not confirm a closure
Geocodio | Address validation and coordinates | API, batch up to 10,000 | Checking addresses; setting latitude and longitude


<h2>Notes</h2>
<ul>
<li><strong>No statewide source:</strong> Alabama, Delaware, Montana, South Dakota, Wyoming. Hawaii and Tennessee license breweries locally.</li>
<li><strong>Active-only lists:</strong> where a state only publishes active licenses, a license disappearing between two downloads is a lead for a closure search, never evidence on its own. Keep every snapshot.</li>
<li><strong>Local taproom licenses:</strong> Minnesota and North Dakota taprooms and many retail licenses are issued by cities or counties, so state lists can lag on openings.</li>
<li><strong>Personal data:</strong> some license records include owners' names. Never copy a person's name or a residential address into the dataset, a pull request or an issue.</li>
<li><strong>Home-based breweries:</strong> exclude licensed breweries that appear to operate from a private home or residence, even with an active license. Connecticut's list had three. Signs: a house on a residential street, no taproom or public hours, and a license address that matches the owner's mailing address. <strong>Farm breweries are the exception:</strong> they belong in the dataset, so research them instead. Confirm a farm brewery license or self-description, that it's operating, how the public visits (tasting room, farm stand, seasonal hours, events), and the visiting address it publishes.</li>
<li><strong>Matching state lists:</strong> most state lists have no websites, so matching runs on names and addresses alone. In Connecticut only 40 of 152 license rows matched with high confidence. Review every match, including matches to open records.</li>
<li><strong>Cideries:</strong> most states file cideries under wine licenses; the TTB wine producer list covers them nationally.</li>
<li><strong>Meaderies:</strong> excluded from the dataset. Drop mead-only producers found in wine or cider license classes (such as New Jersey's Cidery and Meadery class); a brewery or cidery that also makes mead stays.</li>
<li><strong>Terms of use:</strong> check each portal's terms before automating it.</li>
</ul></body></html>