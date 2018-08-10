# 0. Install dependencies
First, make sure you've [Installed](https://github.com/eellak/gsoc2018-GG-extraction/wiki/Install) all that's required.
# 1. Fetch texts
Use the [Fetch tool](https://github.com/eellak/gsoc2018-GG-extraction/wiki/Fetch) or navigate to http://www.et.gr/index.php/anazitisi-fek to gather the Issues of your interest.
# 2. Convert and get Issue text
Although the [Convert tool](https://github.com/eellak/gsoc2018-GG-extraction/wiki/Fetch) can be used for batch conversion for this procedure, it is easier to just use the in-built method of the `parser` module, `get_txt(file_name, pdf_path, txt_path)` which converts the given .pdf file to .txt (if the .txt doesn't exist in the given txt_path) and reads its contents:
```python
>> from main.parser import Parser
>> parser = Parser()
>> txt = parser.get_txt('file_name_w/o_extension', '/path/to/pdf/', '/path/to/txt')
```
# 3. Unit - RespAs Associations Extraction
[Get](https://github.com/eellak/gsoc2018-GG-extraction/wiki/Use/_edit#1-fetch-texts) and [Convert](https://github.com/eellak/gsoc2018-GG-extraction/wiki/Use/_edit#2-convert-and-get-issue-text) a GG PAOrg Presidential Decree Issue (ΦΕΚ Π.Δ. Οργανισμός ...) and
get an OrderedDict:
```python
>> od_unit_respas = parser.get_rough_unit_respa_associations(txt)
```
or JSON:
```python
>> json_unit_respas = parser.get_rough_unit_respa_associations(txt, format='json')
```
or XML:
```python
>> xml_unit_respas = parser.get_rough_unit_respa_associations(txt, format='xml')
```
And to export the latter two:
```python
>> from util.helper import Helper
>> Helper.export_json(json_unit_respas, '/path/to/file.json', encoding='utf-8')
>> Helper.export_xml(xml_unit_respas, '/path/to/file.xml', encoding='utf-8')
```

# 4. RespA Classifiers 
- Issue and Article Clfs:
```python
>> from main.classifier import IssueOrArticleRespAClassifier
>> issue_clf = IssueOrArticleRespAClassifier('Issue')
>> article_clf = IssueOrArticleRespAClassifier('Article')
```

```python
# Predict an unknown Issue
>> issue_prediction_result = issue_clf.has_respas(unknown_issue_txt)
>> print(issue_prediction_result)
# [0] (non-RespA) or [1] (RespA)
```
```python
>> unknown_articles = parser.get_articles(unknown_issue_txt)
# Predict an unknown Article
>> article_prediction_result = article_clf.has_respas(unknown_articles[6])
>> print(article_prediction_result)
# [0] (non-RespA) or [1] (RespA)
```
- Paragraph Clf:
```python
from main.classifier import ParagraphRespAClassifier
paragraph_clf = ParagraphRespAClassifier()
```
```python
>> unknown_paragraphs = parser.get_paragraphs(unknown_issue_txt)
# Predict an unknown Paragraph
>> paragraph_prediction_result = article_clf.has_respas(unknown_paragraphs[23])
>> print(paragraph_prediction_result)
# e.g. (True, True) -> RespA for both unigram and bigram classes of comparison
```

- ## Fitting
To fit training data into a model:
```python

### 5. Metadata extraction
### 