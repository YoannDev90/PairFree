# PairFree — revue de code et suivi des correctifs

> Document de travail pour suivre les points relevés lors de la revue du dépôt
> [Omega-Destroyer/PairFree](https://github.com/Omega-Destroyer/PairFree).
> Les correctifs sont préparés sur des branches séparées du fork
> [YoannDev90/PairFree](https://github.com/YoannDev90/PairFree), pour garder chaque
> changement petit et relisible.

- **Dernière mise à jour** : 2026-12-02
- **Branche de référence** : `main`
- **Périmètre** : application Android, bureau Linux/Windows, outils Python, CI, documentation
- **Méthode** : lecture du code, exécution des tests locaux, `actionlint` + `shellcheck`,
  revue des manifests Android et des workflows GitHub Actions

## 1. Synthèse

La base est saine. Le projet est bien découpé (`protocol`, `core`, `shell`, `ui`,
`linux`, `windows`), les tests sont nombreux et déterministes, le manifeste Android
est minimal et cohérent avec la promesse « aucun réseau », et l'écriture des réglages
du bureau est déjà atomique.

La branche `cleanup` initiale contenait tous les correctifs mélangés. Elle a été
découpée en sept branches thématiques puis supprimée (locale et distante), sans PR
ouverte. Six de ces branches ont été fusionnées en amont ; `fix-gradle-inputs` a été
rejetée (voir R03). Les templates GitHub (issue/PR) et `.editorconfig` ont été
volontairement écartés ; `SECURITY.md` a été fusionné via `security-policy`.

Les principaux points restants ne sont pas des bugs bloquants :

1. la concurrence non structurée (`GlobalScope`) dans le code bureau ;
2. le module Linux natif (`:linux`) n'est pas couvert par la CI à cause du couple
   Kotlin/Native + glibc des runners ;
3. le générateur de noms de presets n'a pas de test alors qu'il réécrit des fichiers
   sources ;
4. la CI gagnerait à épingler ses actions par SHA (`actionlint` est déjà épinglé) ;
5. quelques finitions : TODO Linux, chemin Windows dans un outil (assumé).

Les correctifs ont été fusionnés en amont via les PR #147, #150, #152, #153, #155,
#156, #157, #158 et #159. Le PR #154 (`fix-gradle-inputs`) a été fermé sans merge.
`main` a été remis à jour sur `upstream/main` (`0a91cc9f`), et les branches fusionnées
ont été supprimées du fork. Il reste deux branches de suivi :
`fix-settings-test-temp-dirs` (correctif non fusionné) et `docs/review-progress`
(ce document).

## 2. Tableau de progression

| ID | Sujet | Gravité | État | Branche / commit |
|---|---|---|---|---|
| R01 | Fichiers morts à la racine (`Sync.txt`, `s_d.png`) | Faible | Fusionné (#156) | `hygiene-docs` `901a4383` (supprimée) |
| R02 | Notes de développement obsolètes | Faible | Fusionné (#156) | `hygiene-docs` (supprimée) |
| R03 | Entrées Gradle des looks et des illustrations | — | Rejeté (#154) | `fix-gradle-inputs` `549d0143` (supprimée) |
| R04 | `probe.py` : SET dangereux sans `--force` | Haute | Fusionné (#157) | `fix-probe-dangerous-sets` `432896d3` (supprimée) |
| R05 | Chaînes françaises restées en anglais, typos | Faible | Fusionné (#159) | `fix-french-strings` `fbe66076` (supprimée) |
| R06 | Adresses Bluetooth formatées selon la locale | Moyenne | Fusionné (#153) | `fix-locale-address` `08b02cf6` (supprimée) |
| R07 | Icône du packager Linux non fermée | Faible | Fusionné (#155) | `fix-linux-packager` `a393e5e2` (supprimée) |
| R08 | Politique de sécurité absente | Faible | Fusionné (#158) | `security-policy` `d29ec303` (supprimée) |
| R09 | Absence de CI | Moyenne | Fusionné (#152) | `ci` `98cb9633` (supprimée) |
| R10 | Tests de réglages qui polluent le dépôt | Faible | Branche prête (non fusionnée) | `fix-settings-test-temp-dirs` `185dc4e7` |
| R11 | `GlobalScope` dans le code bureau | Moyenne | À faire | — |
| R12 | TODO « Linux self-update cleanup » | Faible | À faire | — |
| R13 | Générateur de noms de presets non testé | Moyenne | À faire | — |
| R14 | Actions CI non épinglées (actionlint déjà épinglé) | Moyenne | Partiel | `upstream/main` |
| R15 | `:linux:linuxX64Test` absent de la CI | Moyenne | À faire | — |
| R16 | `actions/cache@v4` et l'avertissement Node 20 | Faible | Résolu en amont | `actions/cache@v6` |
| R17 | `gen_social_preview.py` dépend de `C:/Windows/Fonts` | Faible | Info (documenté Windows-only) | — |
| R18 | `VendorNamesTest` écrit dans `build/` | Info | OK | — |
| R19 | `ConnectionReceiver` exporté | Info | Vérifié, aucun changement | — |
| R20 | `MainActivity` accepte des ZIP externes | Info | À surveiller | — |

Légende :

- **Fusionné** : PR mergée en amont ; la branche a été supprimée.
- **Rejeté** : PR fermé sans merge, après analyse du maintainer.
- **Branche prête** : commit poussé sur le fork, pas encore de PR (sauf mention).
- **À faire** : piste identifiée, pas encore de branche.
- **Vérifié, aucun changement** : point examiné, le comportement actuel est justifié.
- **Info** : remarque sans impact fonctionnel.

## 3. Revue initiale

### R01 — Fichiers morts à la racine

`Sync.txt` et `s_d.png` ne sont référencés par aucun script, aucune documentation et
aucun build. Ils alourdissent la racine et donnent une fausse impression de fichiers
« à garder ».

Correctif `hygiene-docs` : suppression des deux fichiers, mise à jour de
`docs/DESIGN.md`, `docs/DEVELOPMENT.md` et de la description fastlane.

### R02 — Notes de développement obsolètes

Les notes de `docs/DEVELOPMENT.md` décrivaient encore une installation ou des chemins
qui ne correspondent plus au dépôt actuel. Le même commit `hygiene-docs` les remet à
jour.

### R03 — Entrées Gradle des looks et des illustrations (rejeté)

**Constat initial.** Les tâches qui génèrent `BuiltInLooks.kt` et les illustrations
d'appareils semblaient ne pas tenir compte du contenu de leurs entrées : Gradle
pouvait, pensait-on, considérer la sortie à jour alors qu'un JSON de look ou une image
avait changé.

**Réponse du maintainer (PR #154).** `@InputDirectory` et `@InputFile` fingerprintent
toujours le contenu des fichiers. `PathSensitivity` ne change que la façon dont les
noms ou les chemins relatifs entrent dans cette empreinte, pas le fait que le contenu
soit pris en compte. Modifier une couleur ou un chemin relançait donc déjà les
générateurs. Le PR a été fermé sans merge.

**Conclusion.** Ce n'était pas un bug. Le point reste dans ce document comme trace de
la revue, mais il n'y a pas de correctif à merger. Si un build incrémental produit
encore du Kotlin obsolète, la cause est ailleurs : une entrée non déclarée, par
exemple.

### R04 — `probe.py` : SET dangereux sans `--force`

L'outil `tools/probe.py` pouvait envoyer des commandes SET destructrices (remise à
zéro d'usine, redémarrage) sans confirmation explicite. C'est le point le plus
sensible de la revue : une commande envoyée par erreur peut réinitialiser les
écouteurs.

Correctif `fix-probe-dangerous-sets` : les commandes dangereuses sont refusées tant
que `--force` n'est pas passé, avec des tests dédiés dans `tools/test_probe.py`.

### R05 — Chaînes françaises restées en anglais, typos

Plusieurs chaînes visibles en français étaient encore en anglais, et quelques fautes
subsistaient. Correctif `fix-french-strings` : traductions et corrections, vérifiées
par `tools/test_translations.py`.

### R06 — Adresses Bluetooth formatées selon la locale

Le formatage des adresses Bluetooth utilisait la locale par défaut. Sur une locale
avec des chiffres non ASCII ou un séparateur de groupes différent, une adresse
affichée ou copiée pouvait ne plus être acceptée par un appareil ou un outil.

Correctif `fix-locale-address` : formatage indépendant de la locale, avec test.

### R07 — Icône du packager Linux non fermée

`tools/package_linux.py` ouvrait l'icône avec `Image.open(ICON)` sans fermer le
fichier. Correctif `fix-linux-packager` : `with Image.open(ICON) as image`, ce qui
ferme le descripteur même en cas d'erreur. `tools/test_package_linux.py` passe.

### R08 — Politique de sécurité absente

Le dépôt n'avait pas de `SECURITY.md`. Correctif `security-policy` : ajout d'un
document court qui dit comment signaler une vulnérabilité et ce que le projet
considère comme sensible (Bluetooth, rapports, mises à jour).

### R09 — Absence de CI

La branche `ci` ajoute `.github/workflows/ci.yml`, `requirements.txt` (Pillow) et
`.github/dependabot.yml`. Cinq jobs :

| Job | Contenu |
|---|---|
| `python` | tests des outils Python |
| `workflows` | `actionlint` (avec `shellcheck`) |
| `android` | `:protocol:test`, `:app:testDebugUnitTest`, `:app:lintDebug` |
| `desktop` (Linux) | `:shell:linuxX64Test`, `:ui:linuxX64Test` |
| `desktop` (Windows) | `:windows:mingwX64Test` |

Points corrigés pendant la mise en place :

- remplacement de `android-actions/setup-android@v3` par le SDK préinstallé du runner
  et acceptation des licences ;
- tentative d'ajout de `libc6-dev` et des en-têtes multiarch pour Kotlin/Native,
  finalement inutile après le retrait de `:linux:linuxX64Test` ;
- `actions/checkout@v5`, `actions/setup-java@v5` ;
- `SC2155` corrigé dans le script d'installation, avant le retrait du job cinterop ;
- `:linux:linuxX64Test` retiré de la CI : le cinterop GTK/BlueZ bute sur le glibc des
  runners. Le job garde `:shell` et `:ui`, et le test Linux natif reste à lancer
  localement (voir R15).

La CI est verte sur `98cb9633`. PR : #152.

Depuis, Dependabot a mis à jour les actions (`checkout@v7`, `setup-java@v6`,
`gradle/actions@v6`, `cache@v6`) et `actionlint` est épinglé à `1.7.7` dans
`upstream/main`.

### R10 — Tests de réglages qui polluent le dépôt

`SettingsTest` créait `settings-test-*` directement dans `desktop/shell/`, et ces
dossiers restaient après les tests. Correctif `fix-settings-test-temp-dirs` :

- dossier unique sous `build/settings-test-<nom>-<random>` ;
- suppression récursive dans un `finally` ;
- `build/` étant ignoré par Git, un arrêt brutal ne laisse au pire que des fichiers
  ignorés.

Vérifié localement : `:shell:linuxX64Test` passe et ne laisse plus aucun dossier
`settings-test-*` à la racine du module.

## 4. Nouvelles analyses

### R11 — Concurrence non structurée (`GlobalScope`)

**Constat.** Le code bureau lance du travail dans `GlobalScope` :

- `desktop/linux/src/linuxX64Main/kotlin/AppWindow.kt:304`
- `desktop/windows/src/mingwX64Main/kotlin/AppWindow.kt:384`
- `desktop/linux/src/linuxX64Main/kotlin/TonePlayer.kt:85`
- `desktop/windows/src/mingwX64Main/kotlin/WaveOutPlayer.kt:113`

**Impact.** Le travail lancé par `background()` et la lecture des tonalités n'est
rattaché à aucun cycle de vie. Il peut survivre à la fermeture de la fenêtre,
garder des callbacks vivants et compliquer l'arrêt propre ou les tests. Les compteurs
de génération protègent déjà contre les lectures obsolètes, mais pas contre la fuite
de la coroutine elle-même.

**Piste.** Créer un `CoroutineScope(SupervisorJob() + Dispatchers.Default)` possédé par
l'application ou la fenêtre, l'annuler à la fermeture, et le passer à
`TonePlayer`/`WaveOutPlayer` (ou leur donner un `CoroutineScope` en paramètre).
Garder `runOnUi` pour le retour sur le fil UI. Un test peut annuler le scope et
vérifier qu'aucun callback n'est appelé ensuite.

### R12 — TODO « Linux self-update cleanup »

**Constat.** `desktop/linux/src/linuxX64Main/kotlin/Platform.kt:41` contient
`// TODO: Linux self-update cleanup`, dans une fonction vide. Côté Linux,
`canInstallUpdates` vaut `false` et `installUpdate` répond « not supported ».

**Impact.** Aucun bug utilisateur aujourd'hui : le code est mort. Le TODO est
trompeur pour un futur contributeur et laisse croire qu'une mise à jour Linux existe.

**Piste.** Supprimer la fonction et le TODO tant que l'auto-mise à jour Linux n'est pas
implémentée, ou l'implémenter réellement (nettoyage des fichiers temporaires) et le
documenter dans `docs/LINUX.md`.

### R13 — Générateur de noms de presets non testé

**Constat.** `tools/gen_vendor_strings.py` réécrit deux fichiers sources :

- `android/app/src/main/res/values/strings.xml` ;
- `android/app/src/main/kotlin/.../ui/VendorNames.kt`.

Il n'a pas de `tools/test_gen_vendor_strings.py`. Il contient aussi un chemin de
secours propre à une machine : `E:/Builds/PairFree/android/app/build/vendor-names.tsv`
(`tools/gen_vendor_strings.py:26`).

**Impact.** Une régression dans le slug, les clés ou l'échappement XML peut corrompre
les ressources ou les noms affichés. Le chemin `E:` est silencieusement ignoré sur les
autres machines, ce qui rend le diagnostic plus difficile.

**Piste.** Tester les fonctions pures (`slug`, `keys`, `section`, `kotlin`) sur un petit
TSV et comparer à une sortie attendue ; remplacer le chemin `E:` par une variable
d'environnement ou le supprimer ; ajouter un mode `--check` qui échoue si les fichiers
générés ne sont pas à jour, utilisable en CI.

### R14 — Actions CI non épinglées (actionlint déjà corrigé)

**Constat.** Dans `.github/workflows/ci.yml` (`upstream/main`), les actions sont
référencées par tag (`actions/checkout@v7`, `actions/setup-python@v7`,
`actions/setup-java@v6`, `gradle/actions/setup-gradle@v6`, `actions/cache@v6`).
`actionlint` est maintenant épinglé à `1.7.7`.

**Impact.** Un tag peut être déplacé. Pour un projet qui manipule du Bluetooth et
publie des binaires, réduire la surface de supply-chain reste utile.

**Piste.** Épingler les actions à un SHA complet (Dependabot peut maintenir les SHA) et
ajouter `persist-credentials: false` au checkout des jobs qui ne poussent pas.

### R15 — `:linux:linuxX64Test` absent de la CI

**Constat.** Le job Linux exécute `:shell:linuxX64Test` et `:ui:linuxX64Test`, mais pas
`:linux:linuxX64Test`. Le commentaire du workflow explique pourquoi : le cinterop
GTK/BlueZ bute sur le glibc des runners avec Kotlin/Native.

**Impact.** Le code spécifique Linux (fenêtre GTK, BlueZ, diagnostic) n'est pas exercé
en CI. Les tests `:shell` et `:ui` couvrent la logique partagée, mais pas cette
intégration.

**Piste.** Ajouter un job dans un conteneur avec un glibc compatible et les paquets
`libgtk-4-dev`, `libbluetooth-dev`, `pkg-config`, ou attendre une version de
Kotlin/Native qui parse le glibc des runners. À défaut, documenter la commande locale
et garder ce point ouvert.

### R16 — `actions/cache@v4` et l'avertissement Node 20 (résolu)

**Constat initial.** Les annotations de la CI signalaient que `actions/cache@v4` et
`gradle/actions/setup-gradle@v4` ciblaient Node 20, forcé sur Node 24 par le runner.

**État.** `upstream/main` utilise `actions/cache@v6` et
`gradle/actions/setup-gradle@v6` ; l'avertissement a disparu. Aucun correctif à faire.

### R17 — `gen_social_preview.py` dépend de `C:/Windows/Fonts` (documenté)

**Constat.** `tools/gen_social_preview.py:12` définit
`FONTS = Path("C:/Windows/Fonts")`.

**État.** L'en-tête de l'outil dit explicitement « Needs Pillow and the Arial fonts of
Windows ». C'est donc un choix assumé, pas un bug. Aucun correctif requis, sauf si on
veut le rendre multiplateforme (paramètre `--fonts` ou fontconfig).

### R18 — `VendorNamesTest` écrit dans `build/`

**Constat.** `android/app/src/test/.../VendorNamesTest.kt:89-90` écrit
`build/vendor-names.tsv`. Le chemin est relatif au répertoire de travail du test.

**Impact.** Faible : `build/` est ignoré et Gradle lance les tests depuis le module.
Le fichier est un artefact de test assumé, consommé par `gen_vendor_strings.py`.

**Piste.** Aucun changement nécessaire ; si le chemin doit être plus explicite, le
passer par une propriété système ou `layout.buildDirectory`.

## 5. Points vérifiés sans changement

- **Manifeste Android** : `INTERNET` est retiré avec `tools:node="remove"`,
  `allowBackup="false"`, règles d'extraction des données, services non exportés,
  `BLUETOOTH_SCAN` avec `neverForLocation`. Le `ConnectionReceiver` exporté écoute des
  broadcasts protégés par le système ; le commentaire et `tools:ignore` le justifient.
- **Auto-mise à jour Windows** : `SelfUpdate.install` vérifie une signature ECDSA
  P-256 avant de remplacer le binaire. Bon point.
- **Réglages du bureau** : `DesktopSettings.save()` écrit un `.tmp` puis fait un
  `atomicMove`, et un fichier illisible est conservé en `.bad`. Bon point.
- **Tests** : les tests qui utilisent du hasard passent une graine (`Random(1)`,
  `Random(7)`), ce qui les rend reproductibles.
- **Dépendances** : catalogue de versions récent (AGP 9.4.1, Kotlin 2.4.21,
  Compose BOM 2026.09.00). Rien d'urgent.
- **`hiddenapibypass`** : usage limité et documenté pour `BluetoothSocket` ; pas de
  changement proposé.
- **`MainActivity` et les rapports ZIP** : l'activité accepte `application/zip` depuis
  d'autres applications, ce qui est voulu pour les rapports de bug. Aucune limite de
  taille n'est visible dans le manifeste ; à surveiller si les rapports deviennent un
  vecteur d'abus.

## 6. Vérifications locales

Commandes exécutées sur le fork :

```bash
# Outils Python (188 tests)
python -m unittest discover -s tools -v

# Lint du workflow
actionlint -color .github/workflows/ci.yml

# Tests du protocole
cd android && ./gradlew :protocol:test --no-configuration-cache

# Tests bureau Linux (shell + UI)
cd android && ./gradlew -p ../desktop :shell:linuxX64Test :ui:linuxX64Test --no-configuration-cache

# Tests du module Linux natif (nécessite GTK/BlueZ et un glibc compatible)
cd android && ./gradlew -p ../desktop :linux:linuxX64Test --no-configuration-cache
```

Résultats : tests Python OK, `actionlint` OK, `:protocol:test` OK,
`:shell:linuxX64Test` et `:ui:linuxX64Test` OK. `:linux:linuxX64Test` n'a pas été
retenu en CI à cause du cinterop ; il reste à valider localement ou dans un conteneur
adapté.

## 7. Reste à faire

1. Ouvrir une PR pour `fix-settings-test-temp-dirs`, seule branche de correctif non
   fusionnée.
2. Relire `docs/review-progress` et le merger si ce suivi doit vivre dans le dépôt.
3. Décider du sort de R11 à R15 ; R11 et R13 sont les deux plus rentables.
4. Ajouter une couverture CI pour `:linux:linuxX64Test` (R15) ou documenter clairement
   la commande locale.
5. Mettre à jour ce document au fur et à mesure des fusions.

## 8. Nettoyage des branches (2026-12-02)

`main` a été fast-forwardé sur `upstream/main` (`0a91cc9f`). Les branches fusionnées
ont été supprimées en local et sur le fork :

- `ci` (#152)
- `fix-locale-address` (#153)
- `fix-linux-packager` (#155)
- `hygiene-docs` (#156)
- `fix-probe-dangerous-sets` (#157)
- `security-policy` (#158)
- `fix-french-strings` (#159)
- `mise-setup` (#150)
- `linux-installer` (#147)

`fix-gradle-inputs` a aussi été supprimée : son PR #154 a été fermé sans merge, le
maintainer ayant montré que le changement ne corrigeait pas un bug.

Branches conservées : `main`, `fix-settings-test-temp-dirs`, `docs/review-progress`.
