# Verified current secondary statistics inputs

Tools builds these inputs from our own published records after each official
Results publication, with a weekly scheduled safety net. Data publishes only the
validated, immutable `inputs.<sha256>.json` payload selected by `manifest.json`.
Web consumes the derived Stats contracts, never a local export or this file.

The manifest identifies the approved calculation policy separately from the
input fingerprint. Each payload names its sources: the published session results
and lap-leader timing it read, Formula 1's practice classification pages (URL,
SHA-256 and retrieval time of each, read once and kept), the reviewed season
reference for chassis, power units and tyres, and the history copy
(`f1/history/v1/`) for circuit layouts. Every current race must agree with the
published Results archive on participants, constructor, car, position,
completed laps and points. Missing official details, an unknown circuit, a
missing season reference and conflicting values preserve the prior release.

The payload extends the historical baseline with current qualifying,
fastest-lap, race, Sprint, engine, chassis and practice facts. Official session
facts take precedence in downstream calculations. Exact published names or
aliases bind identities; a practice entry is otherwise bound only through its
driver code and the car number that driver raced that weekend. Unbound practice
participants remain excluded. Birth dates, nationality and historical identity
decisions are not imported or approved through this contract.

`officialEvents` binds each event's original official classification. A result
correction invalidates that event's old secondary facts until collection and
validation succeed again. The generator reports held rounds instead of mixing
the old facts into corrected statistics. Unchanged verified input leaves the
manifest unchanged. Independent publication uses a normal fast-forward push
with bounded retries; a core transaction takes priority.

`crosscheck.json` records the latest comparison of the facts the Stats read with
F1DB's latest release (`matched`, `differs` or `unavailable`). It never blocks
publication; publication health reports a disagreement. Earlier payloads in this
folder built from F1DB keep their own attribution. This contract does not change
the model or salary policy of Power or Value.
