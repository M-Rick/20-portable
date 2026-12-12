# 20-portable

Dépôt tierce [deb-get](https://github.com/deb-get/deb-get) : 21 recettes
d'applications **autonomes** (AppImages, binaires portable).

Le dépôt jumeau [20-debian](https://github.com/M-Rick/20-debian) regroupe les
applications distribuées en paquets .deb.

## Structure

deb-get (0.4.7 et plus) attend exactement cette disposition :

- `manifest` à la racine : ligne 1 = URL de ce dépôt, puis les slugs (un par ligne) ;
- `20-portable/packages/<slug>` : une formule par application.

Le sous-dossier portant le même nom que le fichier `.repo` est imposé par deb-get :
les recettes sont servies via l'archive GitHub filtrée par
`tar --wildcards "*/20-portable*/packages/*" --strip-components=3`.

## Utilisation

``` bash
echo "https://raw.githubusercontent.com/M-Rick/20-portable/main" | sudo tee /etc/deb-get/20-portable.repo
sudo deb-get update
deb-get install <slug>
```

## Maintenance

La source de vérité est `notes.md`, à la racine du projet local (hors dépôt).
Les blocs `bash` y sont numérotés à la suite : les 49 premiers correspondent au
manifeste de 20-debian, les 21 suivants à celui de 20-portable.

Régénération du manifeste :

````
awk '/^``` text$/{n++; f=(n==2); next} /^```$/{f=0} f' notes.md | awk 'NF' > 20-portable/manifest
````

Régénération de la formule d'un slug (idx = 49 + position du slug dans le
manifeste, les 49 premiers blocs appartenant à 20-debian) :

````
awk -v idx=K '/^``` bash$/{n++;p=(n==idx);next} /^```$/{p=0} p' notes.md > 20-portable/20-portable/packages/<slug>
````

Après toute modification : commit, push, puis `sudo deb-get update` sur les machines.
