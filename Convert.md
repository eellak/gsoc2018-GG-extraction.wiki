# Convert GG Issues

This tool, located at [`scripts/`](https://github.com/eellak/gsoc2018-GG-extraction/blob/master/scripts), Converts GG Issue documents from .pdf to .txt. 

Before using make sure you have installed the required `pdfminer.six` dependency through [Installation](https://github.com/eellak/gsoc2018-GG-extraction/wiki/Install) and `pdf2txt.py` works as an executable from the command line. Otherwise, try [downloading it](https://github.com/pdfminer/pdfminer.six/blob/master/tools/pdf2txt.py).

Set the module as an executable:

```haskell
chmod -x convert.py
```

and run with the appropriate arguments:

<p align="center">
  <img src="https://github.com/eellak/gsoc2018-GG-extraction/blob/master/docs/CLI_Tools_pics/convert_usage.png"/>
</p>

Usage example:  
```kotlin
./convert.py -input_dir $HOME/Desktop/pdfs/ -output_dir $HOME/Desktop/txts -pdf2txt pdf2txt.py
```