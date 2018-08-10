To install, simply `git clone` this [repo](https://github.com/eellak/gsoc2018-GG-extraction.git) and in its directory:  

**Set** the **setup** module as an **executable**:  
  
```kotlin
chmod -x setup.py
```

And **run it**:  

```kotlin
./setup.py
```

This will install the following dependencies:
```sh 
chromedriver
pdfminer.six
selenium
bs4
openpyxl
sklearn
pandas
scipy
spacy
dicttoxml
```