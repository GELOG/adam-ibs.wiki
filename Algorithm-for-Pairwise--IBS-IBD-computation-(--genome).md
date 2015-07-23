# Description de la commande: --genome 


* **Description:** Calcule la distance IBS/IBD entre les individus (permet de trouver les liens de parenté). 
* **Input**: Les fichiers crées avec la commande --make-bed (.bed, .bim et .fam).
* **Output:** Le fichier .genome
* **Référence:** 

 * [Lien vers la documentation de Plink](http://pngu.mgh.harvard.edu/~purcell/plink/strat.shtml#cluster)
 * [Lien vers la documentation de la version 1.9](https://www.cog-genomics.org/plink2/ibd)

# Description des champs du fichier .genome

Chaque champs du fichier .genome est décrit succinctement ci-dessous, plus de détails seront fournis pour chacun des champs dans la section suivante.  

* FID1:   Family ID for first sample
* IID1:   Individual ID for first sample
* FID2:   Family ID for second sample
* IID2:   Individual ID for second sample
* RT:   Relationship type inferred from .fam/.ped file
* EZ:   IBD sharing expected value, based on just .fam/.ped relationship
* Z0:   P(IBD=0)
* Z1:   P(IBD=1)
* Z2:   P(IBD=2)
* PI_HAT:   Proportion IBD, i.e. P(IBD=2) + 0.5*P(IBD=1)
* PHE:   Pairwise phenotypic code (1, 0, -1 = AA, AU, and UU pairs, respectively)
* DST:   IBS distance, i.e. (IBS2 + 0.5*IBS1) / (IBS0 + IBS1 + IBS2)
* PPC:   IBS binomial test
* RATIO	HETHET:   IBS0 SNP ratio (expected value 2)

# Correspondance avec le modèle de donnée créer



# Algorithme de la commande --genome

Les 4 premiers champs (FID1, IID1, FID2 et IID2) sont récupérés de la classe Individual qui possède l'ensemble des informations par rapport à un individu (l'id de sa famille, son propre id, son génome etc.)


## RT

**Référence:** fichier helper.cpp, la fonction relType() à la ligne 3468 à 3493.

**Description:**


Le champ RT est "calculé" en comparant les ID des familles (FID) des deux individus, les ID de leurs parents, vérifies si se sont des "founder" (c'est à dire que se sont des parents), et leurs ID individuels (IID). Cette comparaison va permettre de déterminer si les deux individus sont: 

* UN: unrelated
* FS: sibling
* HS: half-sibling
* PO: parent-offspring
* OT: other


**Algorithme:**

**Input:** Individial a, Individual b 

_Note: La classe "Individual" possède l'ensemble des attributs nécessaire pour identifier un individu (FID, IID, IDPat, IDMat etc.)_

**Output:** RT

`Début`
    `Si (a.FID != b.FID)`

        `retourner "UN"`

    `Si( !( a.founder || b.founder) ) `

        `Si (a.IDPAT == b.IDPAT && a.IDMAT == b.IDMAT)`

            `retourner "FS"`

        `else if(a.IDPAT == b.IDPAT || a.IDMAT == b.IDMAT)`

            `retourner "HS"`

    `Si ( a.IDPAT == b.IID || a.IDMAT == b.IID ||`

        `b.IDPAT == a.IID || b.IDMAT == a.IID )`

        `retourner "PO"`

    `retourner "OT" `




EZ:   IBD sharing expected value, based on just .fam/.ped relationship

Z0:   P(IBD=0)
* Z1:   P(IBD=1)
* Z2:   P(IBD=2)
* PI_HAT:   Proportion IBD, i.e. P(IBD=2) + 0.5*P(IBD=1)
* PHE:   Pairwise phenotypic code (1, 0, -1 = AA, AU, and UU pairs, respectively)
* DST:   IBS distance, i.e. (IBS2 + 0.5*IBS1) / (IBS0 + IBS1 + IBS2)
* PPC:   IBS binomial test
* RATIO	HETHET:   IBS0 SNP ratio (expected value 2)


##  Autres informations pertinentes
 