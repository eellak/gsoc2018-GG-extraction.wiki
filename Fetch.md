# Fetch GG Issues
In order to Fetch GG Issue documents you can either visit http://www.et.gr/index.php/anazitisi-fek and download them manually   
or use this CLI tool, located at [`scripts/`](https://github.com/eellak/gsoc2018-GG-extraction/blob/master/scripts), which automatically downloads from ET.

Before using make sure you have installed the required dependencies: `selenium` and `ChromeDriver` through [Installation](https://github.com/eellak/gsoc2018-GG-extraction/wiki/Install).  

Set the module as an executable:

```haskell
chmod -x fetch.py
```

and run with the appropriate arguments:

<p align="center">
  <img src="https://github.com/eellak/gsoc2018-GG-extraction/blob/master/docs/CLI_Tools_pics/fetch_usage.png"/>
</p>

Usage example:  
```kotlin
./fetch.py -date_from 01.01.2018 -date_to 19.06.2018 -output_dir $HOME/Desktop/issues --specific_issues '[22, 16, 3]'
```