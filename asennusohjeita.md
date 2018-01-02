On lukuisia tapoja asentaa node. Esim. seuraava voi auttaa
https://gist.github.com/isaacs/579814 tosin fuksiläppärillä ohjeiden tiedetään aiheuttaneen ongelmia.


Alle on koottu lisää asennusohjeita. Editoi tiedostoa tarvittaessa.

# OSX

# Linux

1. Lataa https://nodejs.org/en/download/ tai https://nodejs.org/en/download/current/ -sivulta Linux Binaries (x86/x64) -kohdasta 64-bittinen paketti

2. Pura paketti kotihakemistossa:
```tar xvJf ~/Downloads/node-VERSIO-linux-x64.tar.xz```

3. Lisää polkuun uuden hakemiston sisällä oleva bin-hakemisto (eli .bashrc tiedostoon, korvaa VERSIO:
```export PATH=~/node-VERSIO-linux-x64/bin:$PATH```

## fuksiläppäri

*olisi hyvä jos joku testaisi yo. ohjetta*

# Windows

1. Lataa https://nodejs.org/en/download/ -sivulta Windows Binaries

2. Pura paketti haluamaasi kansioon (esim. %userprofile%\Applications\node)

3. Paina WIN+R (CMD+R) ja kirjoita

```rundll32 sysdm.cpl,EditEnvironmentVariables```

4. Valitse "Path". Paina "Edit...". Paina "New". Lisää polku (esim %userprofile%\Applications\node).