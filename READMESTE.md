# boat-reconciliator (Simplified Technical English)

This file is a version of [README.md](README.md) in Simplified Technical English (ASD-STE100 style). It uses short sentences, the active voice and one instruction in each step. Names of products, properties and files do not change. If this file and README.md do not agree, README.md is correct.

Site: https://andrawaag.github.io/boat-reconciliator/

## 1. General

The boat reconciliator collects open data about ships and boats. It puts the data into one RDF graph for each vessel, ship class, shipbuilder or fleet. It shows the data on a static website. The website does not use a server.

The boat reconciliator is a fork of [koetai-reconciliator](https://github.com/andrawaag/koetai-reconciliator). The fork is for watercraft.

## 2. Functions

### 2.1 Vessel pages

To find a ship, do one of these steps:

- Type the name of the ship in the search box.
- Type an IMO number, for example `IMO 9811000`.
- Type an MMSI, for example `MMSI 353136000`.
- Type a Wikidata QID.

An item gets a vessel page when Wikidata gives it a type of watercraft (Q1229765). The page reads the statements of the item from the Wikidata API at that time. Thus, the qualifiers and ranks are correct, and new edits show immediately.

A vessel page has these panels:

| Panel | Contents |
|---|---|
| Details | Type, class, builder, place of build, yard number, launch date, service dates, state, flag, port of registry, operator, owner, IMO, MMSI, call sign, ENI, pennant number, dimensions, tonnage, speed, namesake, heritage status and position. The position has a link to OpenStreetMap. |
| Timeline | Keel laying, launch, completion, collisions, groundings, sinking (P793, with the date), start and end of service. It also shows each dated change of name, owner, operator, flag and port. |
| Names | The names of the ship over time (P2561, P1448). |
| Sister ships | The other ships of the same class. |
| Images | The Wikidata image and photos from the Commons category of the ship. If the category has almost no files, the page also reads one level of subcategories. |
| Charted wrecks (NOAA) | Wrecks and obstructions on NOAA charts of US waters, with the Great Lakes. The page shows records with the name of the ship. It also shows records less than 1 km from the Wikidata position. Refer to section 4. |
| On OpenStreetMap | Features with the tag `wikidata=` (wrecks, museum ships) or `subject:wikidata=` (memorials, plaques) for the ship. The data comes from [QLever's copy of OpenStreetMap](https://qlever.dev/osm-planet). If QLever does not answer, the page uses Overpass. |
| Other identifiers | All external IDs of the item, for example DNV, WreckSite, Lloyd's Register, Three Decks, Canmore and national registers. Each ID has a link. |
| Works and Wikipedia | Works about the ship. Wikipedia languages that have an article, and languages that do not have an article. |

### 2.2 Checks across sources

The vessel page compares Wikidata, Wikimedia Commons, OpenStreetMap and NOAA. It does these checks:

- **IMO check digit.** The seventh digit of an IMO number is a check digit. The page finds IMO numbers with an incorrect check digit.
- **MMSI and flag.** The first digits of an MMSI identify a country (P2979 on the flag state). If the MMSI and the flag do not agree, one of the two values is old.
- **Shared IMO or MMSI.** The page finds other items with the same number. These items can be duplicates. Merge them. Or the items can be different stages of the same hull. Link them.
- **Commons category and image.** The page makes sure that they are on Commons.
- **OpenStreetMap.** The page finds features with a link to the item. It makes sure that the item has their OSM IDs. It compares the two positions.
- **NOAA charted wreck.** The page finds a NOAA wreck with the name of the ship. If the distance to the Wikidata position is less than 5 km, the result is "ok". If the distance is more and Wikidata records a sinking, the result is "mismatch". If the distance is more and Wikidata does not record a sinking, the result is "warning". The page also gives a warning for an unnamed wreck at the Wikidata position.

### 2.3 Improve Wikidata

The "Improve Wikidata" panel changes the results of the checks into edits. You do the edits in QuickStatements with your own Wikimedia account. The website does not write to Wikidata.

The panel can propose these edits:

1. The Commons category (P373), from the Commons sitelink of the item.
2. The OSM node, way or relation ID (P11693, P10689, P402) of a feature with a tag for the item.
3. An image (P18). You select the image from the Commons photos.
4. A position (P625) for a wreck without a position. The position comes from the one NOAA record with that name. The reference is the Office of Coast Survey (Q5138211). This edit is not selected at the start. Make sure that the NOAA record is for the same ship before you select it.
5. The IMO number (P458) from the Commons category `IMO 1234567` of the ship. The page uses the category of the item, or the category that contains it. The page proposes the number only when all these conditions are true:
   - The item does not have a valid IMO number.
   - The check digit is correct.
   - No other item has the number.

   The reference is the Commons category (P143 Wikimedia Commons, P4656 Wikimedia import URL).
6. The Commons sitelink, from the Commons category (P373) of the item. The page proposes it only when no item has a link to the category.
7. Deprecation of an incorrect value:
   - an IMO number with an incorrect check digit;
   - an MMSI that does not have nine digits.

   The statement stays on the item. Its rank changes to "deprecated", with the reason "incorrect value" (Q41755623). QuickStatements cannot change a rank. Thus, the panel opens the edit in the Wikidata API sandbox. This edit is not selected at the start.
8. A review list. This list shows data that the page found but does not use for an edit:
   - a Commons IMO category with a number that is already on a different item;
   - a Commons category that is the sitelink of a different item that is not a category item.

   Usually, both cases show a duplicate item for the same hull.

The setting `wikidataFixes` controls items 5 to 8. These items are the template's "Improve Wikidata" panel, changed for ships.

Before the panel proposes an edit, it reads the item from Wikidata again. Thus, the panel does not propose edits that you did before.

The page never copies positions from OpenStreetMap. The OpenStreetMap licence (ODbL) is not compatible with the Wikidata licence (CC0). NOAA data is US government data and is in the public domain.

### 2.4 Class, shipbuilder and fleet pages

- **Ship class.** A ship class (Q559026, or an item that ships give in P289) has a page. The page shows the ships, ships per year, builders and flags.
- **Shipbuilder.** A shipbuilder (the manufacturer, P176, of ships) has a page. The page shows the ships that it built, per year, with their types and classes.
- **Fleet.** A shipping line, navy or other owner (operator P137 or owner P127 of watercraft) has a page. The page shows the fleet, past and present, by year of build, type and builder.

The scholarly pages of the template (people, works, venues) also operate. They are for maritime historians and for the literature about ships.

### 2.5 Examples

| Page | What it shows |
|---|---|
| [Titanic](https://andrawaag.github.io/boat-reconciliator/#/vessel/wikidata:Q25173) | A vessel page. |
| [Cutty Sark](https://andrawaag.github.io/boat-reconciliator/#/vessel/wikidata:Q171255) | A museum ship. |
| [Ever Given (IMO 9811000)](https://andrawaag.github.io/boat-reconciliator/#/vessel/imo:9811000) | A page that opens from an IMO number. |
| [Olympic class](https://andrawaag.github.io/boat-reconciliator/#/class/wikidata:Q767166) | A class page. |
| [Harland and Wolff](https://andrawaag.github.io/boat-reconciliator/#/shipyard/wikidata:Q848977) | A shipbuilder page. |
| [Holland America Line](https://andrawaag.github.io/boat-reconciliator/#/operator/wikidata:Q1624735) | A fleet page. |
| [USS Barnegat](https://andrawaag.github.io/boat-reconciliator/#/vessel/wikidata:Q7867582) | The page proposes the IMO number 5185336 from Commons. |
| [RMS Republic](https://andrawaag.github.io/boat-reconciliator/#/vessel/wikidata:Q1797740) | The page proposes to deprecate the incorrect IMO number 1118043. |
| Gil Eannes (Q10335851) | OpenStreetMap shows the museum ship as way 188629658. The page proposes to add this OSM way ID to Wikidata. |
| [USS Massachusetts](https://andrawaag.github.io/boat-reconciliator/#/vessel/wikidata:Q2697074) | The NOAA position and the Wikidata position are 34 m apart. |
| [David Dows](https://andrawaag.github.io/boat-reconciliator/#/vessel/wikidata:Q64972671) | Wikidata has no position for this wreck. The page proposes the NOAA position. |

## 3. Limits of the boat functions

- **Sources.** Wikidata is the central source. Open ship registers (IMO GISIS, national registers, Equasis) need a login or do not have an open API. AIS positions (MarineTraffic, VesselFinder) are commercial. The pages show their IDs only as links.
- **Page types.** An item is a vessel if Wikidata gives it a type of watercraft. An item is a class if it is a ship class, or if ships give it as their class. An item is a builder or a fleet if watercraft give it as manufacturer, operator or owner. Some items have two roles, for example a company that built ships and operated ships. Then the page uses the larger role. To select the role, add `#/shipyard/…` or `#/operator/…` to the URL.
- **Dates.** Fleet tables use the year of launch. If there is no launch year, they use the year of entry into service. If there is no such year, they use the inception. Ships without these dates are at the end of the list.
- **OpenStreetMap.** QLever updates its copy approximately one time each week. A tag that you add today possibly does not show yet.
- **Large fleets.** Builders and navies with thousands of ships need 10 to 30 seconds to load live. The featured pages use snapshots that are made before.

## 4. NOAA wrecks

The NOAA Office of Coast Survey publishes the wrecks and obstructions on its charts. There are approximately 42,000 records. They come from the old AWOIS database and from the electronic chart cells (ENC).

The NOAA map services did not answer when the boat reconciliator was made (November 2026). Thus, the website reads a public ArcGIS copy of the same layer. This copy accepts cross-origin requests and queries by point and radius.

To use a different copy, set `noaaWrecks` in `site.config.json` to the URL of an ArcGIS FeatureServer layer with the same fields. To stop the NOAA function, remove `noaa` from `sources`.

Know these limits:

- **Coverage.** The data is for US waters only. The Titanic, Cutty Sark and Ever Given do not have a NOAA record.
- **Names.** Only approximately 2,700 records have a name. Less than 250 records have a year of sinking. Before the page compares names, it changes them to upper case. It also removes prefixes (USS, SS, HMS, …) and punctuation. Thus, `U-215` and `U 215` agree.
- **Common names.** A common name (for example `REPUBLIC` or `SUCCESS`) agrees with many wrecks. The page shows all of them. It proposes a position only when exactly one record has the name.
- **Records without a name.** Harbours have many obstructions without a name. Thus, the page shows these records only when they are less than 1 km from the ship. It shows a maximum of five.
- **Same name, different ship.** A name match is not a proof. For this reason, the position edit is not selected at the start.
- **Licence.** The data is US government data and is in the public domain. A third party supplies the ArcGIS copy. The NOAA Office of Coast Survey is the authority for the data.

The sections that follow are from the template. They also apply to the boat reconciliator.

---

## 5. Make your own instance

1. On the page of this repository, click **Use this template → Create a new repository**.
2. In the new repository, open **Settings → Pages**.
3. Set **Source** to **GitHub Actions**.
4. Edit the file **`site.config.json`**. You can use the GitHub web editor.
5. Set the title, the intro text and the accent colour.
6. Under `seeds`, write the researchers, works, topics, venues or ships that you want to show on the home page.
7. Commit the changes. The `site` workflow makes snapshots for the new seeds. It removes the snapshots of the template. It publishes the site at `https://<you>.github.io/<repo>/`.
8. Optional: add a repository secret with the name **`OPENALEX_API_KEY`**. You can get a key from OpenAlex at no cost. With this key, the weekly snapshot runs do not stop at the OpenAlex limit for anonymous users.

The workflow updates the snapshots each Monday. To update them now, click **Actions → site → Run workflow**.

## 6. Settings in `site.config.json`

| Key | Function |
|---|---|
| `title`, `tagline`, `intro` | The name of the site, the heading of the home page and the intro text. |
| `accent` | The accent colour (a CSS colour). The dark theme uses this colour as its base. |
| `sources` | The sources to use: `wikidata`, `commons`, `osm`, `noaa`, `orcid`, `crossref`, `datacite`, `openalex`, `obo`, `ols`, `rdfportal`, `pubmed`. |
| `wikidataEndpoint` | The Wikidata SPARQL endpoint. The default is QLever, which has the full graph. |
| `liveHarvest` | `false` limits the site to its snapshots. Then the browsers of visitors do not call APIs. |
| `wikidataCreate` | `false` hides the "Not on Wikidata yet" panel on author pages. The default is `true`. |
| `wikidataWorks` | `false` hides the "Works missing on Wikidata" panel on author pages. The default is `true`. |
| `noaaWrecks` | The ArcGIS FeatureServer layer for NOAA wrecks and obstructions. The default is a public copy of the NOAA layer. Refer to section 4. |
| `wikidataFixes` | `false` hides the "Improve Wikidata" panel on term pages and topic pages. It also hides the IMO, sitelink, deprecation and review parts on vessel pages. The default is `true`. |
| `wikipediaCoverage` | `false` hides the "Wikipedia articles" panel and the Orphanet "Subtypes" panel. The default is `true`. |
| `wikipediaLanguages` | The languages for the check of Wikipedia articles. The page selects the first language at the start. The default is: en, de, fr, es, it, nl, pt, pl, ru, ja, zh, ar. |
| `searchOntologies` | The OLS ontologies for the search box, for example `["ordo", "mondo"]`. The default is all ontologies. |
| `seeds` | The entities to make before and to show on the home page: `orcid:…`, `doi:…`, `issn:…`, `wikidata:Q…`, `openalex:A…/W…/S…/T…`, `obo:MONDO_0005148`, `imo:…`. To set the page type, use an object: `{ "key": "…", "aspect": "author" }`. |
| `panels` | For each page type (`author`, `work`, `topic`, `venue`, `term`, `common`): `hide` hides built-in panels by ID, and `add` adds your own panels. |

## 7. Add your own visualization

A panel is a SPARQL query and a renderer.

1. Write a query in `queries/custom/<aspect>/<id>.rq`. The query operates on the merged graph of the page. `{{iri}}` is the entity of the page.
2. Add the panel to `site.config.json`. Use this example:

```json
"panels": {
  "author": {
    "add": [
      {
        "id": "sources-per-year",
        "title": "Works per year, by source",
        "query": "queries/custom/author/sources-per-year.rq",
        "after": "per-year",
        "wide": true,
        "render": "vega-lite",
        "spec": {
          "mark": { "type": "bar", "tooltip": true },
          "encoding": {
            "x": { "field": "year", "type": "ordinal" },
            "xOffset": { "field": "source" },
            "y": { "field": "works", "type": "quantitative" },
            "color": { "field": "source", "type": "nominal" }
          }
        }
      }
    ],
    "hide": ["venues"]
  }
}
```

Renderers:

| `render` | Result |
|---|---|
| `table` | All columns. Columns with the name `work`, `author`, `coauthor`, `venue` or `topic` become links to other pages. A column `<col>Label` gives the text of the link. A column `sources` becomes source badges. |
| `bars` | A bar chart. The first column is the label. The second column is the value. If the labels are integers (years), the chart also shows the missing years. |
| `kv` | The first row, as pairs of key and value. |
| `vega-lite` | A [Vega-Lite](https://vega.github.io/vega-lite/) chart. Put the specification in `spec`. The page gives the query results to the chart as `data`. The page loads Vega only when a panel uses it. |

Each panel has a **SPARQL** button. This button shows the query that the panel used. You can download each page as N-Quads.

The template has two examples: `queries/custom/author/sources-per-year.rq` (Vega-Lite) and `queries/custom/work/citations-per-year.rq` (bars).

## 8. Add a missing author to Wikidata

If the graph of an author page has no Wikidata item for the person, the page shows the panel **Not on Wikidata yet**. The panel does these steps:

1. It shows the identifiers that ORCID and OpenAlex give for the person: ORCID iD (P496), OpenAlex ID (P10283), Scopus author ID (P1153), ResearcherID (P1053), Loop ID (P2798), ISNI (P213) and GitHub username (P2037). It does not show identifiers or names that come only from a name match.
2. It looks for a Wikidata item that already has one of these identifiers. If it finds an item, the commands add only the missing identifiers to that item.
3. It shows Wikidata items with the same name. Each item has the button **add identifiers to this item**. Use this button to prevent a duplicate item.
4. It makes [QuickStatements](https://www.wikidata.org/wiki/Help:QuickStatements) V1 commands in a text box. You can edit the commands.

A new item gets:

- an English label;
- the description "researcher";
- aliases from the other names in ORCID;
- P31 human (Q5) and P106 researcher (Q1650915);
- the identifiers.

Each statement has a reference: stated in (S248) ORCID (Q51044) or OpenAlex (Q107507571), reference URL (S854) and retrieved (S813).

To do the edits:

1. Read the commands. Make sure that they are correct.
2. Click **Open in QuickStatements**.
3. Run the commands with your own Wikimedia account.

The website never writes to Wikidata.

### 8.1 After the edits: delay in the Wikidata SPARQL copy

The SPARQL copy of Wikidata (QLever by default) can be hours or days behind the edits. Thus, the checks of identifiers and DOIs also use the Wikidata search (`haswbstatement`). This search finds new items in approximately one minute (`src/wikidata-live.js`). The page then compares the results with the claims of the items.

- **Harvest.** If SPARQL finds no item for an ORCID, DOI, ISSN, OpenAlex ID or OBO ID, the page uses the live search. The page reads an item that it finds this way through the Wikidata API. The page log shows "found by live search".
- **"Not on Wikidata yet".** The live search finds items that you made some minutes ago. If an item already has all the identifiers, the panel tells you this. It does not propose edits.
- **"Works missing on Wikidata".** The live search checks the DOIs and PubMed IDs that SPARQL does not know. Thus, the panel does not propose a work again after an earlier batch made it. Before the panel adds the author to an item, it reads the author statements (P50) of the item. If an item already has the author, the panel shows it under "Not proposed".
- **Add to an existing item.** When you select an item, the panel reads its statements. It proposes only the identifiers that the item does not have. It shows the identifiers that it does not propose.
- **Improve Wikidata (terms).** Before the panel proposes an edit, it reads the item. It does not propose codes that the item already has. It removes codes that are already deprecated.

After you run a batch, click **Refresh** (live pages) or **Fetch live instead** (snapshot pages). The workflow makes the snapshots again at its next run. Until SPARQL has the new statements, lists from SPARQL queries can be incomplete.

## 9. PubMed (through RDF Portal)

The `pubmed` adapter (`src/adapters/pubmed.js`) reads [PubMed](https://pubmed.ncbi.nlm.nih.gov) from the NCBI SPARQL endpoint of RDF Portal.

- **Work pages.** The page shows the PubMed record for the DOI: PMID, title, date, journal, the authors in order and the MeSH subjects. The page joins the PubMed authors to the authors from other sources by name. Thus, they add a `pubmed` badge and not new rows. A work page also opens from a PMID, for example `pmid:26978244`, or from a PubMed URL.
- **Author pages.** The page looks for the DOIs of the author in batches. This takes approximately 4 seconds for 600 DOIs. Works in PubMed get their PMID and their major MeSH subjects.
- **Wikidata.** New items in "Works missing on Wikidata" get the PubMed ID (P698). The reference is PubMed (Q180686). The panel also looks for works on Wikidata by PubMed ID. Thus, it does not make a second item for a work that has a PMID but no DOI.

PubMed keeps DOIs in their original case. The search uses the full-text index of Virtuoso, which ignores case. Then the page compares the result exactly.

## 10. Find the works of an author that are missing on Wikidata

Author pages have the panel **Works missing on Wikidata**. The panel shows works with a DOI that ORCID, Crossref, DataCite or OpenAlex give for the person. On Wikidata, these works do not have an author statement (P50) for the person.

Click **Check against Wikidata**. The panel looks for the DOIs on Wikidata (P356). It puts the works into these groups. Each work has a checkbox.

- **Add this author to existing items.** The work is on Wikidata, and its author list has the person. The command adds P50 with the series ordinal (P1545) and the name as written (P1932). It can also remove the author name string (P2093) of the person. These works are selected at the start.
- **Create new items.** The work is not on Wikidata. A new item gets a label, a type, the title (P1476), the DOI, the publication date, the venue (P1433, by ISSN) and all authors in order. The type (P31) comes from Crossref or OpenAlex: scholarly article, preprint, conference paper, chapter, data set, software, book or thesis. Authors with a Wikidata item (found by ORCID) become P50. The other authors become P2093 name strings. Papers are selected at the start. Data sets, software and books are not selected.
- **Only claimed by ORCID.** The work is on Wikidata, but its author list does not have the person, for example because a group is the author. These works are not selected.
- **Not proposed.** This group has works without an author list, works of types that the panel does not support, and duplicates. A duplicate is a DOI with the same title as a different DOI, for example Zenodo version DOIs. The panel proposes only one item for each title. If one of the DOIs is already on Wikidata, it proposes none.

Each statement has a reference: the metadata source (Crossref Q5188229, DataCite Q821542, OpenAlex Q107507571 or ORCID Q51044), the DOI URL and the date of retrieval. Titles get the language `en`. You can change the language in the panel. If the person has no Wikidata item, make the item first with the panel **Not on Wikidata yet**. If you do not, new items show the person as a name string.

## 11. Ontology terms and terminology mappings

Each OBO Foundry term and each Orphanet disorder has a page. To find a term, do one of these steps:

- Type the name. The results come from Wikidata and from [OLS](https://www.ebi.ac.uk/ols4/).
- Type an ID, for example `MONDO:0005148`, `DOID:9352`, `GO:0006915` or `HP:0005978`.

The page gets its data in these steps:

1. **Ontology.** The `obo` adapter (`src/adapters/obo.js`) reads the term from the EBI Ontology Lookup Service (OLS). It reads the label, definition, synonyms, obsolete status, parents, children and cross-references.
2. **Wikidata.** The page finds the item through the Wikidata property of the ontology (P5270 MONDO, P699 DOID, P686 GO, P3841 HPO, …) or through P2888 exact match. If no item has the ID of the term, the page uses the item with the most shared cross-references. The page shows the codes that agree.
3. **TogoID (RDF Portal).** The `rdfportal` adapter (`src/adapters/rdfportal.js`) reads the links of the term in [TogoID](https://togoid.dbcls.jp). "is equivalent to" becomes an `exact` mapping. "is nearly equivalent to" becomes a `close` mapping.
4. **Mappings.** The page changes the codes from all sources into the same IRIs (`src/vocab.js`), for example `http://snomed.info/id/44054006`. When two sources give the same code, they use the same node.

The term page shows:

- **Agreement between sources.** For each terminology: the number of codes that both sources give, and the number of codes that only one source gives.
- **Mappings to other terminologies.** Each code with its relation, source badges and the concept check (refer to 11.1). The relations are `exact`, `close` and `xref` (a plain cross-reference).
- The parents, children and synonyms, and the newest 1,000 works about the term on Wikidata.

Example: for type 2 diabetes (`MONDO:0005148`), MONDO and Wikidata agree on DOID, ICD-10, ICD-11, MeSH, NCIt and UMLS. TogoID confirms DOID, MeSH, OMIM, UMLS and NANDO. But the MONDO ID on the Wikidata item is for an obsolete term. Also, the SNOMED CT code from MONDO is not on Wikidata.

### 11.1 Concept check through OLS and RDF Portal

The page looks for each mapped code in [OLS](https://www.ebi.ac.uk/ols4/) (`src/adapters/ols.js`). OLS does not have NANDO codes. Thus, the page looks for NANDO codes in NANDO on RDF Portal. The mappings table shows the name of the code, its status and the service that did the check:

- **current.** OLS has the code, and the code is in use.
- **obsolete.** OLS marks the code as obsolete. If the ontology gives a replacement, the table shows it.
- **not found.** OLS has the terminology but not the code. Usually, this is a typing error or an old code on Wikidata.
- **empty.** The page did not check the code, because OLS does not have the terminology (ICD, OMIM, …).

OLS has all its OBO ontologies, SNOMED CT, MeSH, Orphanet (ORDO) and EFO. The page checks UMLS CUIs through MedGen. If MedGen does not have a CUI, the page does not check it.

Each OLS request stops after 12 seconds. After three failures in sequence, the check stops and the page log shows "OLS unavailable". The page still shows.

### 11.2 Orphanet (rare diseases)

Orphanet disorders and groups have term pages. To open one, type `ORPHA:558`, `Orphanet_558` or an orpha.net URL, or type the name. The page reads ORDO through OLS:

- **Facts.** Disorder type, mode of inheritance, age of onset, prevalence and the orpha.net page.
- **Classification.** The parents and subtypes come from the part-of links of Orphanet.
- **Mapping types.** E becomes `exact`. NTBT becomes `broad`. BTNT becomes `narrow`. The page does not use mappings that Orphanet marks as wrong (W).
- **TogoID.** Links for the Orphanet code, and the number of ClinVar variants.
- **Improve Wikidata.** The panel can add the Orphanet ID (P1550), exact matches, broad and narrow mappings (not selected at the start) and the mode of inheritance (P1199). The reference is Orphanet (Q1515833) and the orpha.net page.

A special instance for rare diseases is [rare-disease-reconciliator](https://github.com/andrawaag/rare-disease-reconciliator).

### 11.3 Associated genes

Disease term pages show the genes with a link to the disease on Wikidata (genetic association, P2293). The page reads them from the Wikidata API. Each gene shows its HGNC ID, the sources of its statements and the method of the link. The OLS copy of Orphanet has no links between diseases and genes.

### 11.4 Wikipedia coverage

Term pages and topic pages with a Wikidata item have the panel **Wikipedia articles**. The panel shows:

- the Wikipedias that have an article;
- the languages in `wikipediaLanguages` that do not have an article;
- a link to translate the best article with the Wikipedia Content Translation tool.

Orphanet pages with subtypes also have the panel **Subtypes on Wikidata and Wikipedia**. Before the panel proposes a new item, it looks for the subtype on Wikidata in three ways:

1. **By identifier.** It searches the codes that Orphanet gives as exact matches (OMIM, MONDO, MeSH, ICD-10, UMLS, GARD, …).
2. **By name and synonym.** It uses the Wikidata entity search with the Orphanet label and each synonym.
3. **Full text.** It uses the Wikidata text search with the label. It ignores scholarly articles and people.

If an item has a shared identifier and no other Orphanet ID, the panel proposes to add the Orphanet ID to that item. The panel shows name matches as suggestions, but does not select them. The panel proposes a new item only when it finds nothing.

### 11.5 People on Wikidata without an ORCID or OpenAlex ID

Author pages get the works from ORCID and OpenAlex. Thus, a person without these IDs shows only the Wikidata statements. For these pages:

- **Find this person's ORCID and OpenAlex profiles** searches OpenAlex and ORCID by the name of the item. A profile is "likely" when the name agrees and the profile has the same employer (P108) as the item. The panel selects likely profiles at the start. It marks profiles that are already on a different item. The commands add the ORCID (P496) and the OpenAlex ID (P10283) to the item.
- **Other identifiers (Wikidata)** shows the other external IDs of the person (VIAF, ISNI, GND, Library of Congress, …).
- On an ORCID or OpenAlex page without a Wikidata item, the "Not on Wikidata yet" panel selects an existing item with exactly the same name. Thus, the panel adds the IDs to that item and does not make a duplicate.

### 11.6 Improve Wikidata from a term page

When a term has a Wikidata item, the **Improve Wikidata** panel compares them. It proposes these edits. Each edit has a checkbox.

- **Add the ID of the term** (for example P5270 for MONDO), when the page found the item only through shared codes.
- **Add codes that the ontology gives as exact matches**, when the item does not have them. The statement gets the qualifier mapping relation type (P4390) = exact match (Q39893449).
- **Add missing codes on topic pages.** The page reads the current Orphanet, MONDO and Disease Ontology terms of the item in OLS. It proposes the codes of these terms that the item does not have. It does not propose obsolete or unknown codes. When an obsolete code has a replacement, it proposes the replacement.
- **Deprecate an obsolete ID.** The statement stays on the item. Its rank changes to "deprecated", with the reason "withdrawn identifier value" (Q21441764). The panel opens this edit in the Wikidata [API sandbox](https://www.wikidata.org/wiki/Special:ApiSandbox). Examine the edit. Then click "Make request" while you are logged in. This edit is not selected at the start.

The reference for additions is: stated in (S248) the Wikidata item of the ontology, reference URL (S854) to the term, and retrieved (S813). Codes that only Wikidata has go to a review list. The panel does not propose edits for them.

Supported terminologies: SNOMED CT, MeSH, ICD-9-CM, ICD-10, ICD-10-CM, ICD-11, UMLS, OMIM, Orphanet, MedGen, NANDO and OBO ontologies. To add a terminology, add it to `VOCABS` in `src/vocab.js`.

## 12. Description of operation

1. Each adapter (`src/adapters/*.js`) reads one source. It writes the data as schema.org quads in one named graph for that source.
2. The reconciliation (`src/reconcile.js`) merges nodes with the same ORCID, DOI, OBO term, QID, ISSN, OpenAlex ID, IMO number or MMSI. Codes in other terminologies stay as mappings.
3. The result is one N-Quads graph for each entity.
4. A GitHub Action writes the graphs of the featured entities to `data/**/*.nq.gz`. For other entities, the browser collects the graph live.
5. Comunica runs the SPARQL query of each panel on the graph. The page shows the result as a table or a chart.

The same code (`src/harvest.js`) operates in Node for snapshots and in the browser for live pages.

### 12.1 Data model

All data uses [schema.org](https://schema.org). Each source writes to its own named graph `urn:koetai-reconciliator:source:<name>`. Thus, panels can show the source of each fact with `GRAPH ?g { … }`. Panels query all graphs together.

| Concept | Terms |
|---|---|
| Work | `schema:ScholarlyArticle` (or `Dataset`, `SoftwareSourceCode`, …), `schema:name`, `schema:datePublished`, `schema:author`, `schema:isPartOf`, `schema:about`, `schema:citation` |
| Person | `schema:Person`, `schema:name`, `schema:description` |
| Venue | `schema:Periodical`, `schema:name`, `schema:issn` |
| Topic | Wikidata items and OpenAlex topics (`schema:DefinedTerm`), `schema:name` |
| Ontology term | `schema:DefinedTerm`, `schema:termCode`, `schema:inDefinedTermSet`, `rdfs:subClassOf`, `oboInOwl:has…Synonym`, `owl:deprecated` |
| Mapping | `skos:exactMatch`, `skos:closeMatch`, `skos:broadMatch`, `skos:narrowMatch` or `oboInOwl:hasDbXref` to a code node with `kr:vocabulary` and `kr:code` |
| Concept check | On the code node: `kr:checkStatus` (`current`, `obsolete`, `not found`), `kr:checkedName`, `kr:checkedOntology`, `obo:IAO_0100001` (replaced by) |
| Identity | `schema:sameAs` to ORCID, DOI, Wikidata, ISSN, OpenAlex, OBO, PubMed, IMO (`urn:imo:…`) and MMSI (`urn:mmsi:…`) IRIs |
| Extras | `kr:citedByCount`, `kr:authorship` → `kr:agent` + `kr:position`. `kr:` is `urn:koetai-reconciliator:vocab:`. |

**Reconciliation.** The page merges nodes with a `schema:sameAs` link under one IRI. The order of priority is: ORCID, DOI, PMID, OBO term, Wikidata, ISSN, OpenAlex, other IRIs. The page never merges mappings. In one work, the page also joins authors from different sources by name. It never joins authors across works.

### 12.2 Snapshots and live pages

`npm run snapshot` collects the seeds into `data/<aspect>/<key>.nq.gz` and `data/manifest.json`. The manifest gives the snapshot for each ID of an entity. Thus, all IDs of an entity open the same file. Visitors can select "snapshot" or "live" in the **Data** menu, unless `liveHarvest` is `false`.

## 13. Run the site on your computer

Use these commands:

```bash
npm install
npm run build                 # put Comunica and N3 into vendor/comunica.js
npm run serve                 # http://localhost:8799
npm run snapshot              # make all seeds again
npm run snapshot -- --missing # make only seeds without a snapshot
npm run check -- openalex:A5029012304   # collect live and run all panels in Node
```

Environment variables: `WIKIDATA_ENDPOINT`, `OPENALEX_API_KEY`, `MAX_QUADS`. `MAX_QUADS` is the maximum size of a snapshot. The default is 200,000. The site shows larger entities live.

## 14. Add a source

1. Write `src/adapters/<name>.js`. It must return quads in the graph `urn:koetai-reconciliator:source:<name>`.
2. Use the IRI functions in `src/model.js`. Thus, the identities agree.
3. Call the adapter from `src/harvest.js`.
4. Add the name to `SOURCES` in `src/model.js`.
5. Give the source a badge colour in `src/style.css`.

You can query a source with a SPARQL endpoint through Comunica, as the Wikidata adapter does.

## 15. General limits

- **Incomplete lists.** Each panel shows a maximum of 1,000 rows. Topic and venue pages get only the newest works of each source (Crossref 500, OpenAlex 600). Thus, their charts show too many recent works. The "cited by" list of a work has only the Wikidata citations and the newest 200 OpenAlex citations. The `citedByCount` value is the full number.
- **Live pages.** A live page shows when its slowest source answers. Crossref sometimes needs 10 to 15 seconds.
- **OpenAlex limit.** Anonymous use has a limit of approximately 1,000 requests each day for each IP address. For snapshot runs, use `OPENALEX_API_KEY`.
- **Author order on Wikidata.** The page does not use the Wikidata author ordinals (`P1545`) yet. The author order comes from Crossref, DataCite and OpenAlex.
- **Terminology pages.** Only OBO terms and Orphanet disorders have pages. SNOMED CT, MeSH and ICD codes show as mappings with links.
- **Language and search.** Labels are in English only. The name search uses the Wikidata search API.
- **Large pages.** The browser needs some seconds to query a journal page (approximately 120,000 quads).
- **RDF Portal.** Requests stop after 30 seconds. PubMed has no ORCIDs. Thus, it can confirm author lists, but it cannot find people.
- **Tests.** There are no automatic tests yet. The functions were checked manually with `npm run check` and in a browser.

## 16. Use of AI

This project was made with much help from generative AI.

- **Tool.** Claude Code, with the Claude Opus 5.5 model (Anthropic), in November 2026. The boat functions were made in the same way. This file in Simplified Technical English was also made in the same way, in December 2026.
- **Work of the AI.** The AI proposed the architecture. It wrote the code, the SPARQL queries, the GitHub workflow and the README files. It examined the APIs of the sources. It did the manual tests.
- **Work of the human.** The human set the goals and controlled the design. The human is responsible for the review, the maintenance and the publication of the code.
- **Verification.** The code was tested manually with live data. It has no automatic tests and no independent review. Use it as a prototype.
- **Scholia.** No Scholia source code was copied. The panel ideas come from Scholia. The queries are new.

If you make an instance from this template, keep this section. Add your own changes, and the changes that you made with AI tools.

## 17. Licence

The code has the MIT licence. Refer to [LICENSE](LICENSE).

The data keeps the licence of its source:

- Wikidata, ORCID public data and OpenAlex: CC0.
- Wikimedia Commons files: the licence on the page of each file.
- OpenStreetMap: ODbL (© OpenStreetMap contributors).
- NOAA wrecks and obstructions: US government data, public domain.
- Crossref and DataCite metadata: usually CC0 or open.
- OBO ontologies: usually CC BY 4.0 or CC0. Examine each ontology.
- SNOMED CT, ICD and UMLS: the page shows only the codes. Their content has a different licence.
