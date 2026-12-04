# Authors and Citation

## Authors

- **André Leite**. Author, translator, maintainer.
  [](https://orcid.org/0000-0002-4718-9766)

- **Marcos Wasiliew**. Author, translator.
  [](https://orcid.org/0009-0004-4694-3159)

- **Hugo Vasconcelos**. Author, translator.
  [](https://orcid.org/0000-0001-6249-0920)

- **Carlos Amorim**. Author, translator.
  [](https://orcid.org/0000-0001-6315-8305)

- **Diogo Bezerra**. Author, translator.
  [](https://orcid.org/0000-0002-1216-8674)

- **Júlia Nascimento Barreto**. Author, translator.
  [](https://orcid.org/0009-0004-2851-7770)

- **Hortênsia Nunes Braz de Oliveira**. Author.
  [](https://orcid.org/0009-0002-3638-7211)

- **[Geoff Boeing](https://geoffboeing.com/)**. Author, copyright
  holder. [](https://orcid.org/0000-0003-1851-6411)  
  Author and copyright holder of 'OSMnx', the 'Python' library that this
  package ports to R

- **Srikanth Komala Sheshachala**. Contributor.  
  Issue reports and feature proposals (GitHub: talegari)

- **StrategicProjects**. Copyright holder, funder.  
  Also copyright holder of the bundled Rust crate osmnxr-core

- **The extendr authors**. Copyright holder.  
  Bundled Rust crates extendr-api, extendr-ffi, extendr-macros

- **David Tolnay**. Copyright holder.  
  Bundled Rust crates proc-macro2, quote, syn, paste, readonly,
  unicode-ident

- **Alex Crichton**. Copyright holder.  
  Bundled Rust crate proc-macro2

- **Marvin Loebel**. Copyright holder.  
  Bundled Rust crate lazy_static

- **Aleksey Kladov**. Copyright holder.  
  Bundled Rust crate once_cell

- **Unicode, Inc.**. Copyright holder.  
  Bundled Rust crate unicode-ident (Unicode-3.0 data tables)

## Citation

Source:
[`inst/CITATION`](https://github.com/StrategicProjects/osmnxr/blob/main/inst/CITATION)

Boeing, G. (2025). Modeling and Analyzing Urban Networks and Amenities
with OSMnx. Geographical Analysis, 57(4), 567-577.
doi:10.1111/gean.70009

    @Article{boeing2025,
      title = {Modeling and Analyzing Urban Networks and Amenities with {OSMnx}},
      author = {Geoff Boeing},
      journal = {Geographical Analysis},
      year = {2025},
      volume = {57},
      number = {4},
      pages = {567--577},
      doi = {10.1111/gean.70009},
    }

Leite A, Wasiliew M, Vasconcelos H, Amorim C, Bezerra D, Nascimento
Barreto J, Nunes Braz de Oliveira H (2026). *osmnxr: An R Port of OSMnx
for OpenStreetMap Street Networks*. R package version 0.1.6. A port to R
of OSMnx, by Geoff Boeing,
<https://strategicprojects.github.io/osmnxr/>.

    @Manual{osmnxr,
      title = {{osmnxr}: An {R} Port of {OSMnx} for {OpenStreetMap} Street Networks},
      author = {André Leite and Marcos Wasiliew and Hugo Vasconcelos and Carlos Amorim and Diogo Bezerra and Júlia {Nascimento Barreto} and Hortênsia {Nunes Braz de Oliveira}},
      year = {2026},
      note = {R package version 0.1.6. A port to R of OSMnx, by Geoff Boeing},
      url = {https://strategicprojects.github.io/osmnxr/},
    }

## Additional details

    Authorship and copyright of bundled Rust code
    ==============================================

    (osmnxr as a whole is a port to R of OSMnx, copyright (c) 2016-2026 Geoff
    Boeing, MIT: see inst/COPYRIGHTS. This file covers the bundled Rust crates.)

    The osmnxr package's Rust compute core is the crate osmnxr-core
    (https://github.com/StrategicProjects/osmnxr-core, MIT, same authors as the
    package), which has no dependencies of its own; the extendr bridge brings in
    several third-party crates. Their source is vendored in src/rust/vendor.tar.xz
    so the package builds offline. Each crate is the copyright of its respective
    authors and is used under the terms of its license, as listed below. The
    corresponding copyright holders are also recorded in the package DESCRIPTION
    (role "cph").

    crate           version   license                              copyright holder(s)
    -----           -------   -------                              -------------------
    osmnxr-core     0.1.0     MIT                                  André Leite, StrategicProjects
    extendr-api     0.9.0     MIT                                  The extendr authors
    extendr-ffi     0.9.0     MIT                                  The extendr authors
    extendr-macros  0.9.0     MIT                                  The extendr authors
    lazy_static     1.5.0     MIT OR Apache-2.0                    Marvin Loebel
    once_cell       1.21.4    MIT OR Apache-2.0                    Aleksey Kladov
    paste           1.0.15    MIT OR Apache-2.0                    David Tolnay
    proc-macro2     1.0.106   MIT OR Apache-2.0                    David Tolnay, Alex Crichton
    quote           1.0.46    MIT OR Apache-2.0                    David Tolnay
    readonly        0.2.13    MIT OR Apache-2.0                    David Tolnay
    syn             2.0.118   MIT OR Apache-2.0                    David Tolnay
    unicode-ident   1.0.24    (MIT OR Apache-2.0) AND Unicode-3.0  David Tolnay; Unicode, Inc.

    Crates offered as "MIT OR Apache-2.0" are used here under the MIT license, which
    is compatible with the package's own MIT license. The unicode-ident crate also
    includes Unicode character data under the Unicode License v3 (Unicode-3.0).

    Full license texts are distributed with each crate inside
    src/rust/vendor.tar.xz, and are available at:
      MIT          https://spdx.org/licenses/MIT.html
      Apache-2.0   https://spdx.org/licenses/Apache-2.0.html
      Unicode-3.0  https://spdx.org/licenses/Unicode-3.0.html
