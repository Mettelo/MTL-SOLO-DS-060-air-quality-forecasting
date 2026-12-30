# Data and resource register

**S1:** UCI Beijing Multi-Site Air-Quality Data, ID 501 (hourly station observations)

**Publisher landing page:** https://archive.ics.uci.edu/dataset/501/beijing+multi+site+air+quality+data

**Verified resource locator / file instructions:** https://archive.ics.uci.edu/dataset/501/beijing+multi+site+air+quality+data — UCI ZIP, DOI 10.24432/C5RK5G; CC BY 4.0. Repository ZIP present, but contents/hash not yet validated.

**Published rights/attribution:** CC BY 4.0; credit creators as listed on UCI dataset card and DOI; describe station/time filtering and adaptations.

**Required input / bounded scope:** One named Beijing station, one contiguous 6–12 month period within published historical data, fixed next-hour horizon, baseline persistence + 1 model. Existing repository ZIP is an available candidate but its bytes must be verified against provider documentation.

Download the ZIP from UCI Files tab or `ucimlrepo.fetch_ucirepo(id=501)`; use one named station (e.g. Aotizhongxin if present). Retain timestamp components, PM2.5 and optional recorded meteorological fields. Use one complete year or a documented contiguous 6–12 month period; do not use future weather observations as if forecast-available.

## Acquisition control
Master documentation records publisher/resource information, not validation of local bytes. Participant must record resolved file URL or repository revision, actual file size, SHA-256 (archive and extracted member(s) where applicable), retrieval UTC date, encoding/schema, row count, dates, license notice, credit, source selection, and any conflicting terms in [source manifest](metadata/SOURCE_MANIFEST.md). Generated datasets require seed/version and generated file hashes. Use the actual verified upstream terms; do not redistribute if unclear. Third-party licence does not imply endorsement. An archive already exists under data/raw in this repo; preserve it and validate its content/hash before accepting it as S1.

## Change control
Unexpected source schema, changed bytes or licensing uncertainty: stop, document source/version change and affected outputs; use only stated fallback or obtain approval. No unsupported datasets. Test fixtures may be authored for logic checks and must be labelled; never represent them as observed source rows.

No paid data source is required. Internet may be needed for initial download. Exact source files, permissions and local execution are not yet certified by this register.