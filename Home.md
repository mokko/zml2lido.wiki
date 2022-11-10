Welcome to the zml2lido wiki!

zml2lido is xslt script that converts Zetcom's MuseumPlus api interface to Lido 1.0. There is also some 
Python glue to make this transformation easier, process it further and check it.

I am using the free version of Saxon command line style via Python's subprocess, so this script is not 
particularly fast and has no low-level magic.

The package includes a couple of helper scripts
- lido: aka the pipeline script; main tool to make lido files
- saxon: a tiny wrapper to trigger saxon to do xslt transformations from the command line
- lfilter: weed out certain elements from your lido data
- lvalidate: validate a LIDO file

# Filter out elements
...can filter 'Literatur' or 'Inhalt' at the moment

`lfilter -s -t Literatur -i inputfile`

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
