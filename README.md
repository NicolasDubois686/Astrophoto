# ASTROPHOTO

## Ciel profond
### Siril : pré-traitement
> **Vocabulaire** : les différent préfixes et suffixes attachés aux noms du fichier 
>   - `stacked` : il s'agit d'une image de plusieurs images empilées
>   - `pp` : il s'agit d'une image prétraitée avec tout ou partie des DOF
>   - `bkg` : il s'agit d'une image ou le gradient a été traité
>
>   - `r`: il s'agit d'une image pour la quelle l'alignement des étoiles a été réalisé. Toutes les images avec ce préfixe sont sur le même alignement

> **Astuce** : Les bulles infos permettent de rappeler les paramètres à sélectionner

La formule directrice du traitement est :
$$
\sum
\frac
    {\big[Brutes\big] - \big[Darks\big]}{\big[Flats - Offsets\big]}
$$ 

\
* **Etape 1 :** _Créer l'offset maitre qui sera ensuite retiré de chaque flat_

    $$
    \sum\frac{\big[Brutes\big] - \big[Darks\big]}{\bigg[Flats - \fcolorbox{orange}{transparent}{Offsets}\bigg]}
    $$ 
    ```mermaid
    flowchart LR
        A["Offset1.raw<br>Offset2.raw<br>..."] -->|Conversion| B["Offset1.fit<br>Offset2.fit<br>...<hr>Offset.seq"]
        B -->|Empilement| C["Offset_stacked.fit"]
    ```

    > **Important** : Réaliser l'empilement avec le paramètre "aucune normalisation" 

    > **Astuce** : Séléctionner tous les fichiers avec `ctrl + A`

* **Etape 2 :** _Créer le flat maitre qui sera ensuite divisé à notre brute_

    $$
    \sum\frac{\big[Brutes\big] - \big[Darks\big]}{\bigg[\fcolorbox{orange}{transparent}{Flats - Offsets}\bigg]}
    $$ 
    ```mermaid
    flowchart LR
        A["Flat1.raw<br>Flat2.raw<br>..."] -->|Conversion| B["Flat1.fit<br>Flat2.fit<br>...<hr>Flat.seq"]
        B -->|Calibration| C["pp_Flat1;fit<br>pp_Flat2.fit<br>...<hr>pp_Flat.seq"]
        C -->|Empilement| D["pp_Flat_stacked.fit"]
    ```

    > **Important** : Réaliser la calibration avec le fichier `offset_stacked.fit`

* **Etape 3 :** _Créer le dark maitre qui sera ensuite retiré de chaque brute_

    $$
    \sum\frac{\big[Brutes\big] - \bigg[\fcolorbox{orange}{transparent}{Darks}\bigg]}{\big[Flats - Offsets\big]}
    $$ 
    ```mermaid
    flowchart LR
        A["Dark1.raw<br>Dark2.raw<br>..."] -->|Conversion| B["Dark1.fit<br>Dark2.fit<br>...<hr>Dark.seq"]
        B -->|Empilement| C["Dark_stacked.fit"]
    ```

* **Etape 4 :** _Créer les brutes qui seront empilés_

    $$
    \sum\fcolorbox{orange}{transparent}{$\frac{\big[Brutes\big]-\big[Darks\big]}{\big[Flats-Offsets\big]}$}
    $$ 
    ```mermaid
    flowchart LR
        A["Light1.raw<br>Light2.raw<br>..."] -->|Conversion| B["Light1.fit<br>Light2.fit<br>...<hr>Light.seq"]
        B -->|Calibration| C["pp_Light1.fit<br>pp_Light2.fit<br>...<hr>pp_Light.seq"]
    ```

    > **Important** : Réaliser la calibration avec les fichiers `dark_stacked.fit` et `pp_flat_stacked.fit`. Il faut aussi sélectionner le paramètre "dématriçage"

* **Etape 5 :** _Améliorer les brutes (gradient) et les aligner avant de les empiler_

    $$
    \sum\fcolorbox{orange}{transparent}{$\frac{\big[Brutes\big]-\big[Darks\big]}{\big[Flats-Offsets\big]}$}
    $$ 
    ```mermaid
    flowchart LR
        A["pp_Light1.raw<br>pp_Light2.raw<br>...<hr>pp_Light.seq"] -->|Extraction du gradient| B["bkg_pp_Light1.fit<br>bkg_pp_Light2.fit<br>...<hr>bkg_pp_Light.seq"]
        B -->|Alignement| C["r_bkg_pp_Light1.fit<br>r_bkg_pp_Light2.fit<br>...<hr>r_bkg_pp_Light.seq"]
    ```

    > **Important** : La fonction "Extraction du gradient" se trouve dans "Traitement de l'image"

* **Etape 6 :** _Empiler les Light_

    $$
    \fcolorbox{orange}{transparent}{$\sum$}\frac{\big[Brutes\big]-\big[Darks\big]}{\big[Flats-Offsets\big]}
    $$ 
    ```mermaid
    flowchart LR
        A["r_bkg_pp_Light1.raw<br>r_bkg_pp_Light2.raw<br>...<hr>r_bkg_pp_Light.seq"] -->|Empilement| B["r_bkg_pp_Light_stacked.fit"]
    ```

* **Etape 7 :** _Appliquer le traitement SiRil spécifique astro avant de passer au post-traitement sur darktable_

    - Redécoupage
    - Fond du ciel & étalonnage des couleurs (auto par photométrie ou manuel en séléctionnant du noir et du blanc)
    - Histogramme
    - Asinh
    - Suppression du bruit vert

### Darkatable : post-traitement
## Planétaire
Autostakkert
Registax
## Timelapse & Circumpolaire
Virtual dub
StarstaX
Sequator