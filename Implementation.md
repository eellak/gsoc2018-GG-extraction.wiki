Initially, the GG PDFs must be downloaded, converted into text and cleaned.

Then, syntactic-based (regex) heuristics and/or machine learning techniques must be applied to identify specific Named Entities types with references to assigned responsibilities-services per unit (Directorates, Divisions & Sections) and links between the two must be extracted.
The entity extraction parsed raw text will be based on and inspired by the [Stanford NER](https://nlp.stanford.edu/software/CRF-NER.shtml) and its Python implementations: [PyNER](https://github.com/dat/pyner), the equivalent interface in the [NTLK](http://www.nltk.org/) and the Scrapy middleware [scrapy-corenlp](https://github.com/vu3jej/scrapy-corenlp).

Metadata concerning the GG issue and decision and/or law number will be also associated with the extracted association. The produced associations will be extracted in a machine usable/structured format (e.g. as RDF triples).