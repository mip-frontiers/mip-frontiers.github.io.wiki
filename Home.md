Welcome to the [mip-frontiers.eu](https://mip-forntiers.eu) wiki! Here you can find information on several topics that are related to MIP-Frontiers.

# Publications

Everybody is responsible for keeping the publication list on the website up to date with their own publications.
To add your publication create a new entry in [`_data/publications.yaml`](https://github.com/mip-frontiers/mip-frontiers.github.io/blob/master/_data/publications.yaml)

Please follow the following format:
```yaml
- title: 'The MTG-Jamendo Dataset for Automatic Music Tagging'
  esr: philip 
  authors: Bogdanov, D., Won M., <a href="/people#philip">Tovstogan P.</a>, Porter A., and Serra X.
  in: Machine Learning for Music Discovery Workshop (ML4MD), 36th International Conference on Machine Learning (ICML 2019), Long Beach, California, USA
  date: 2019-06-15
  url: http://hdl.handle.net/10230/42015
```
* **Title** should be the exact same as on the paper. Quotes are necessary only if you have colon `:` or other symbols inside, otherwise, they are optional
* Each publication should be attributed to the primary **ESR** (may change in future if we need to). Please refer to `id` fields in [`_data/people.yaml`](https://github.com/mip-frontiers/mip-frontiers.github.io/blob/master/_data/people.yml)
* Use "*last name*, *initials*" format for **author** list that is connected by commas `,` except for last authors that should be connected with `, and`. Add links to ESRs that are present in the author list by enclosing the name in `<a href="/people#esr_id"></a>` tag: 
* Provide the full **conference** name with the abbreviation followed in parenthesis `()`. Add the location with the name of the city, state (if applicable) and country, all separated with commas. We will decide on the **journal** name format once we have one of those.
* Use the date of the first day of the conference or the publishing date of the journal as a **date** in YYYY-MM-DD format

## URL

Every publication needs to be uploaded to the institutional repository that has open access as required by the grant. The **URL** link from our website should be a permanent link. The following options are listed in the order of preference.

### DOI or handle that redirects to the institutional website or official proceedings, e.g:
* http://hdl.handle.net/10230/42015 -> https://repositori.upf.edu/handle/10230/42015 (UPF)
* http://doi.org/10.5281/zenodo.3527810

### Institutional repository permalink
* https://qmro.qmul.ac.uk/xmlui/handle/123456789/59658 (QMUL)
* https://hal.telecom-paristech.fr/hal-02332689 (Telecom Paris)

### ArXiv
It is preferable to use an **institutional repository**, but if you upload your preprint to Arxiv while waiting for proceedings to be published, it is acceptable.
* https://arxiv.org/abs/1907.02265

### Directly to PDF
Use this only as as **a last resort**. Even if the workshop is not providing the proceedings or entries on the website - at least upload pre- or post-print to arXiv or Zenodo.
* http://www.thespeechark.com/ukspeech2019/abstractBook_UKSpeech2019_fin_noLogos.pdf
* https://schufo.github.io/files/waspaa_2019_paper.pdf

## Video of the presentation
If your work has a video recording of the presentation, please add a valid video URL. 
```yaml
  video: https://youtu.be/NeB-jTI9GzI
```
If it is not hosted by the conference and you / your institution have the rights to distribute the video, please upload it to YouTube or Vimeo.