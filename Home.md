Welcome to the zml2lido wiki!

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




