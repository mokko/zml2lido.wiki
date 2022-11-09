Welcome to the zml2lido wiki!

# Installation

## Prerequisites
- Python, including pip
- git

## Getting/Updating Python package from Github using git
# Installation

Only first time:
> git clone https://github.com/mokko/zml2lido.git

this step creates a new dir called zml2lido

Updating files from git, assuming that zml2lido has already been cloned
> cd zml2lido
> git pull 

Install Python stuff (needs to be repeated with some more deeper updates)
> pip install . -e

Install Saxon (java version) in dir of your choice and leave that dir in the configuration file

## Configuration file
$script_dir/sdata/lido.conf:
```
saxLib = r"C:\m3\SaxonHE10-5J\saxon-he-10.5.jar"
```

# Running lido (pipeline script) from script dir

1. go to the script dir. In my environment it is 'C:\m3\zml2lido'

```
cd something\something
cd zml2lido
```

Use the script, typically something like this
> lido -j smb -i C:\path\to\zml.xml
or
> lido -j smb -i C:\path\to\zml.xml -f

# Filter out elements
...can filter 'Literatur' or 'Inhalt' at the moment

```
lfilter -s -t Literatur -i inputfile
```

#Typical Error Messages

java -Xmx1450m -jar C:\m3\SaxonHE10-5J\saxon-he-10.5.jar -s:C:\m3\zml2lido\sdata\ISL\20221026\ISL3Wege-join-group121396-links.lido.xml -xsl:C:\m3\zml2lido\zml2lido\data\xsl\splitLido.xsl -o:o.xml
Error occurred during initialization of VM
Could not reserve enough space for 1484800KB object heap
Traceback (most recent call last):
  File "runpy.py", line 197, in _run_module_as_main
  File "runpy.py", line 87, in _run_code
  File "C:\Python\Scripts\lido.exe\__main__.py", line 7, in <module>
  File "C:\m3\zml2lido\zml2lido\__init__.py", line 79, in lido
    getattr(m, args.job)()
  File "C:\m3\zml2lido\zml2lido\jobs.py", line 105, in smb
    self.splitLido(Input=linklido_fn)
  File "C:\m3\zml2lido\zml2lido\lidoTool.py", line 224, in splitLido
    self.splitLidoSingle(Input=Input)
  File "C:\m3\zml2lido\zml2lido\lidoTool.py", line 237, in splitLidoSingle
    self.saxon(Input=Input, xsl=xsl["splitLido"], output="o.xml")
  File "C:\m3\zml2lido\zml2lido\lidoTool.py", line 349, in saxon
    subprocess.run(
  File "subprocess.py", line 528, in run
subprocess.CalledProcessError: Command 'java -Xmx1450m -jar C:\m3\SaxonHE10-5J\saxon-he-10.5.jar -s:C:\m3\zml2lido\sdata\ISL\20221026\ISL3Wege-join-group121396-links.lido.xml -xsl:C:\m3\zml2lido\zml2lido\data\xsl\splitLido.xsl -o:o.xml' returned non-zero exit status 1.

Problem: Saxon coudn't reserve enough memory. 
Solution: Turn off Outlook, Acrobat and unnecessary tabs in your browser
