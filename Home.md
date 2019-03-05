Welcome to the THP-Creeons_la_coop wiki!

### Project workflow :

* Les besoins sont traduites en *user stories*. Les *user stories* débouchent sur des *specs*, qui sont divisées entre *besoins* et *solutions*.

* Card → Issue → PR → Review → Merge


## Les branches : master et developement sont protégées [review obligatoire dans les paramètres]

* master (Déployé automatiquement en staging, passe par CircleCI, on ne push rien sur master)

* development (Branche de base, on tire une branche d'ici quand on dev une feature)

* feature-[nom-feature] (Branche feature, à merge sur development)


## Le workflow :

POUR DÉV UNE FEATURE :
Tire une branche de development

$ `git checkout development`

$ `git pull origin development`

$ `git checkout -b feature/[nom-feature]`

$ `git push --set-upstream origin feature/nom-feature` (Push ta branche que l'on voit qui bosse sur quoi)

Quand tu as fini de dev ta feature :

$ `git checkout development`

$ `git pull origin development` (_précaution pour être sûr d'être à jour_)

$ `git checkout feature/[nom-feature]`

$ `git merge development`

$ `git add & commit & push origin feature_nom-feature`

$  `Open pull request`

$ `git fetch --all` (pour obtenir les dernières branches en local)

On teste la branche en local.

Soit on approuve la PR, soit on request des changements.

Le dev de la feature peut merger sa branche.
