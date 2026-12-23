# Agnes Slott-Møller · Open selection

Two paintings and eleven drawings by Agnes Slott-Møller (1862–1937). Look for the horseman in *Niels Ebbesen*, or follow the return of Valdemar from a composition study to a design for the frame. The works come from SMK Open and Wikimedia Commons.

[Browse the sources and credits](SOURCES.md) · [Read the index](index.json)

## Reuse

These historical works and reproductions are marked [Public Domain](https://creativecommons.org/publicdomain/mark/1.0/) by the linked sources. The mark identifies a rights status. It doesn't grant new rights. Check the rules where you use them. Please credit the artist, work, collection or reproduction source, and link to the record. Identify changes and keep contemporary interpretations distinct from the original.

For example, “Agnes Slott-Møller, *Niels Ebbesen*, 1893, Statens Museum for Kunst, SMK Open, KKSgb8337. Detail.”

Under [Danish copyright law, sections 63, 64 and 70](https://www.retsinformation.dk/eli/lta/2023/1093/pdf), the ordinary term for her published works ended after 2007. Dates alone don't establish the status of a scan or a first publication. Each SMK entry links to the object API with an explicit public domain flag and rights URI. See [SMK's terms](https://www.smk.dk/en/section/use-of-smk-material/). Each Commons entry links to the rights statement for the specific reproduction. No general licence is asserted over other museum material.

## Use the files

Clone the repository or download individual files. No API key or application is needed.

```sh
git clone https://github.com/SturmOlling/agnes-slott-moller-open.git
cd agnes-slott-moller-open
python3 - <<'PY'
import hashlib, json, pathlib
for work in json.loads(pathlib.Path("index.json").read_text())["items"]:
    data = pathlib.Path(work["file"]).read_bytes()
    assert hashlib.sha256(data).hexdigest() == work["sha256"]
    print(work["title"], work["source"])
PY
```

The UTF-8 index contains a version, a review date and an array of items. Paths are relative to the repository root. Each item includes an ID, title, artist, date or null, credit, source, rights evidence, rights URI, download URL, dimensions in pixels and SHA-256 digests for both the source bytes and the distributed file. Dates are catalogue descriptions and may be approximate. IDs with slashes are SMK inventory numbers. Use the file field for paths.

JPEG application metadata and comments were removed. Images with embedded colour profiles were converted to sRGB PNG. Decoded sRGB pixels were checked against the downloads. This is an independent selection. No museum endorsement is implied.
