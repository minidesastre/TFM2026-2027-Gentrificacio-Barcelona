
# Anàlisi espaciotemporal de la gentrificació a Barcelona mitjançant indicadors socioeconòmics i demogràfics

Treball Final de Màster en Data Science – Universitat Oberta de Catalunya (UOC).

**Autora:** Ester Giorgina Carlini Salguero  
**Directora del treball:** Anna Muñoz Bollas  
**Curs acadèmic:** 2026–2027

## Descripció del treball

Aquest repositori recull els fitxers utilitzats durant el desenvolupament del Treball Final de Màster, el qual té com a objectiu estudiar l'evolució de la gentrificació als 73 barris de Barcelona durant el període comprès entre els anys 2015 i 2023.

Per dur a terme el treball s'han seleccionat quatre factors d'estudi: l'edat, el nivell educatiu, el lloc de naixement i la renda de la població. A partir d'aquests factors s'ha elaborat un índex de gentrificació, s'han agrupat els barris en funció de les seves característiques i s'ha desenvolupat un model predictiu amb un horitzó de quatre anys per estimar la classe de l'índex l'any 2027.

Per a l'elaboració de l'índex de gentrificació s'ha pres com a referència l'enfocament proposat per [López-Gay et al. (2021)](https://doi.org/10.3989/estgeogr.202195.095). A partir d'aquest enfocament, s'ha adaptat el càlcul de l'índex als factors seleccionats en el treball, tenint en compte tant el nivell dels indicadors (1/3 del pes) com la seva variació temporal (2/3 del pes).

El tractament i l'anàlisi de les dades s'han realitzat mitjançant el llenguatge de programació R i l'entorn RStudio. Finalment, s'ha desenvolupat una visualització interactiva amb Microsoft Power BI per facilitar la consulta dels resultats obtinguts.

## Font de les dades

Els conjunts de dades originals procedeixen del portal Open Data BCN de l'Ajuntament de Barcelona. S'han utilitzat dades obertes relatives al padró municipal d'habitants i a la renda mitjana per persona. El fitxer `pad_dimensions.csv` recull el diccionari de categories del padró.

## Estructura del repositori

```text
development/
data/
    edad/
    nivel_educativo/
    nacionalidad/
    renta/
    pad_dimensions.csv
    processades/
        rf_4_anys/
    powerbi_4_anys/
models/
powerbi/
    cartografia/
README.md
LICENSE
```

- `development/`: documents R Markdown corresponents a les diferents fases del desenvolupament del treball.
- `data/`: conjunts de dades originals, dades processades i fitxers CSV preparats per a Power BI. La carpeta `nacionalidad/` correspon a les dades de lloc de naixement.
- `models/`: models Random Forest desats en format RDS, corresponents a la prova retrospectiva de 2023 i a la projecció de 2027.
- `powerbi/`: informe desenvolupat amb Power BI i fitxers cartogràfics utilitzats per representar els barris de Barcelona.

## Fases del desenvolupament

Els documents R Markdown estan numerats segons l'ordre de les fases del treball:

| Fitxer | Descripció |
| --- | --- |
| `01_EDA_dades_originals.Rmd` | Anàlisi exploratòria inicial dels conjunts de dades originals. |
| `02_Unificacio_dades.Rmd` | Tractament de les dades, càlcul dels indicadors i unificació dels conjunts de dades. |
| `03_EDA_dades_unificades.Rmd` | Anàlisi exploratòria dels indicadors i de les relacions entre els factors d'estudi. |
| `04_Index_gentrificacio.Rmd` | Construcció de l'índex de gentrificació i anàlisi de sensibilitat. |
| `05_Clustering.Rmd` | Agrupació dels barris mitjançant l'algorisme K-means i anàlisi dels perfils obtinguts. |
| `06_Random_Forest_4_anys.Rmd` | Desenvolupament del model predictiu, avaluació retrospectiva de 2023 i projecció per a 2027. |
| `07_Exportacio_resultats_4_anys.Rmd` | Preparació i exportació dels resultats per a la seva visualització amb Power BI. |

## Execució i consulta dels resultats

Per executar el codi és necessari disposar de R i de les llibreries utilitzades en els documents, entre les quals hi ha `tidyverse`, `data.table`, `lubridate`, `cluster`, `ranger`, `rmarkdown` i `knitr`.

Els documents R Markdown s'han d'executar seguint l'ordre de numeració establert. S'han utilitzat rutes relatives per facilitar l'execució del codi en altres entorns, sempre que es mantingui l'estructura de carpetes del repositori.

Cal tenir present que el document 02 requereix els objectes generats en el document 01, motiu pel qual s'han d'executar en una mateixa sessió de R.

Per consultar la visualització interactiva cal obrir l'informe amb Power BI Desktop. Si es vol actualitzar l'informe, cal revisar les connexions als fitxers CSV de la carpeta `data/powerbi_4_anys/`.

## Consideracions sobre els resultats

L'índex elaborat és una aproximació relativa a la gentrificació dels barris i no permet identificar directament el desplaçament de la població. Així mateix, la projecció de 2027 té caràcter exploratori i no correspon a dades observades. L'avaluació del model correspon a la prova retrospectiva de 2023.

## Llicència

Les condicions d'ús del treball i del codi es recullen al fitxer `LICENSE` del repositori. Les dades originals estan subjectes a les condicions d'ús de les seves fonts respectives.
