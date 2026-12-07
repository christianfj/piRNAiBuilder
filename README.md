# piRNAiBuilder: the first version of the piRNAi app (2020), superseded

This is the **first version** of the Shiny app that designs synthetic guide piRNAs for piRNA interference (piRNAi) in *C. elegans* (written in July and
September 2020). The Nature Methods paper cites it in its Code availability section. **It has been superseded by
[piRNAi](https://github.com/christianfj/piRNAi)**, the latest version and the one that runs online, with its own database, a Docker image, a Quick start
and a test of its results. Please use that one. This repository is kept unchanged, for the record.

* Paper: Priyadarshini, M., Ni, J.Z., Vargas-Velazquez, A.M., Gu, S.G. and Frøkjær-Jensen, C. *Reprogramming the piRNA pathway for multiplexed and
  transgenerational gene silencing in C. elegans.* Nat Methods 19, 187-194 (2022). [doi:10.1038/s41592-021-01369-z](https://doi.org/10.1038/s41592-021-01369-z)
* Online version of the current app: [www.wormbuilder.org/piRNAi](https://www.wormbuilder.org/piRNAi/) (hosted by the laboratory; it may be retired without notice).

## What is here
`ui.R` and `server.R` (the app, tabs Simple, Advanced and About), `www/` (style), `WorkingSpace/` (gene tables and the sequences of the piRNA clusters) and
`DataBase/` (the text-based database: 42,580 files, one per gene isoform, with the 20-mers of its transcript and how unique each one is). It was built with
the BLAST-based method of [piRNAi-DB](https://github.com/christianfj/piRNAi-DB), which is less exact than the Hamming-distance search
([CelegansHammingAlignments](https://github.com/christianfj/CelegansHammingAlignments)) used for the database of the current app.

This code was **not run or changed** when the project was consolidated. Two things in it no longer work: the footer of `ui.R` links to the laboratory's
old site at KAUST (`syngenbio.kaust.edu.sa`), and its contact addresses in the code comments are those of 2020.

## Who made it
Developed by Amhed M. Vargas-Velazquez in the Frøkjær-Jensen laboratory (KAUST). This copy keeps his history; it is archived for the scientific record by
Christian Frøkjær-Jensen (<christianfj@gmail.com>). Questions about the code: Amhed M. Vargas-Velazquez, <amhed.velazquez@kaust.edu.sa>.

## Licence and citation
GNU General Public License v3.0, see [LICENSE](LICENSE). Please cite the paper above (GitHub's "Cite this repository" button gives it).

To cite the software itself (the archived code, with its metadata):
* version 1.0.0 (released 2026-12-07): [10.5281/zenodo.24916146](https://doi.org/10.5281/zenodo.24916146)
* all versions (this DOI always points to the latest): [10.5281/zenodo.24916145](https://doi.org/10.5281/zenodo.24916145)
