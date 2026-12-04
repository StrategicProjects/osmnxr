# osmnxr: an R port of OSMnx

An R port of OSMnx, the Python library by Geoff Boeing, to download,
model, simplify, analyze and visualize street networks and other
geospatial features from OpenStreetMap. The design is that of OSMnx: the
public API translates its function names (`graph_from_place` becomes
[`ox_graph_from_place()`](https://strategicprojects.github.io/osmnxr/reference/ox_graph_from_place.md)),
and its modelling choices (network types, the Overpass filters, topology
simplification, intersection consolidation, the urban metrics) are
reproduced. No Python runtime is involved: the R layer was written for
this package and the graph algorithms run in the bundled Rust crate
osmnxr-core (<https://strategicprojects.github.io/osmnxr-core/>). The
port was made with the assistance of AI coding tools. osmnxr is not
affiliated with or endorsed by the OSMnx project; OSMnx's copyright
notice is in `system.file("COPYRIGHTS", package = "osmnxr")`.

## Details

If you use osmnxr, please cite the OSMnx paper below.

## References

Boeing, G. (2025). Modeling and analyzing urban networks and amenities
with OSMnx. *Geographical Analysis*, 57(4), 567–577.
[doi:10.1111/gean.70009](https://doi.org/10.1111/gean.70009)

## See also

OSMnx: <https://osmnx.readthedocs.io/>. The package website:
<https://strategicprojects.github.io/osmnxr/>.

## Author

**Maintainer**: André Leite <leite@castlab.org>
([ORCID](https://orcid.org/0000-0002-4718-9766)) \[translator\]

Authors:

- André Leite <leite@castlab.org>
  ([ORCID](https://orcid.org/0000-0002-4718-9766)) \[translator\]

- Marcos Wasiliew <marcos.wasiliew@gmail.com>
  ([ORCID](https://orcid.org/0009-0004-4694-3159)) \[translator\]

- Hugo Vasconcelos <hugo.vasconcelos@ufpe.br>
  ([ORCID](https://orcid.org/0000-0001-6249-0920)) \[translator\]

- Carlos Amorim <carlos.agaf@ufpe.br>
  ([ORCID](https://orcid.org/0000-0001-6315-8305)) \[translator\]

- Diogo Bezerra <diogo.bezerra@ufpe.br>
  ([ORCID](https://orcid.org/0000-0002-1216-8674)) \[translator\]

- Júlia Nascimento Barreto <juliabarreto@gd.seplag.pe.gov.br>
  ([ORCID](https://orcid.org/0009-0004-2851-7770)) \[translator\]

- Hortênsia Nunes Braz de Oliveira
  <hortensia.nunes@condepefidem.pe.gov.br>
  ([ORCID](https://orcid.org/0009-0002-3638-7211))

- Geoff Boeing ([ORCID](https://orcid.org/0000-0003-1851-6411)) (Author
  and copyright holder of 'OSMnx', the 'Python' library that this
  package ports to R) \[copyright holder\]

Other contributors:

- Srikanth Komala Sheshachala <sri.teach@gmail.com> (Issue reports and
  feature proposals (GitHub: talegari)) \[contributor\]

- StrategicProjects (Also copyright holder of the bundled Rust crate
  osmnxr-core) \[copyright holder, funder\]

- The extendr authors (Bundled Rust crates extendr-api, extendr-ffi,
  extendr-macros) \[copyright holder\]

- David Tolnay (Bundled Rust crates proc-macro2, quote, syn, paste,
  readonly, unicode-ident) \[copyright holder\]

- Alex Crichton (Bundled Rust crate proc-macro2) \[copyright holder\]

- Marvin Loebel (Bundled Rust crate lazy_static) \[copyright holder\]

- Aleksey Kladov (Bundled Rust crate once_cell) \[copyright holder\]

- Unicode, Inc. (Bundled Rust crate unicode-ident (Unicode-3.0 data
  tables)) \[copyright holder\]
