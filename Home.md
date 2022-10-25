Welcome to the zml2lido wiki!

# Configuration file
my config at $script_dir/lido.conf looks like this
```
saxLib = r"C:\m3\SaxonHE10-5J\saxon-he-10.5.jar"
lidoXSD = r"C:\m3\zml2lido\zml2lido\data\xsd\lido-v1.0.xsd"
```

# Update zml2lido

1. go to the script dir. In my environment it is 'C:\m3\zml2lido'

```
cd something\something
cd zml2lido
```

2. get the updates from github

```
git pull
```

3. re-install the python stuff

```
pip install -e .
```

# Filter out elements
...can filter 'Literatur' or 'Inhalt' at the moment

```
lfilter -s -t Literatur -i inputfile
```




