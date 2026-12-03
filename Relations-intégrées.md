:warning: En cours de mise à jour :warning: 

## Valeurs des colonnes communes à plusieurs entités

### notes_begin et notes_end
1. Jusqu'à (inclus)
1. Exact
1. Autour de
1. À partir de (inclus)

### certainty_begin, certainty_end et certainty_date
1. certain
1. reconstituée
1. postulée

### property_type
Liste fermée :
- notice : correspond à la définition de l'objet.
- notice_web : correspond à la définition de l'objet avec l'autorisation de la publier sur le site web. Il a été décidé que toutes les définitions étaient publiables, notice et notice_web sont donc équivalentes.
- complément : notes complémentaires. Elles n'ont pas valeur de définition mais viennent la compléter.

## Notices texte
- Les objets BHP sont définis par des notices (appelées "Propriétés texte") qui peuvent être de plusieurs types : notices, notices web, compléments et notes.
- cf. [#162](https://github.com/Semantic-Data-for-Humanities/Alignement_symogih.org/issues/162)

- Alignement :
  - notice web ou notice : if `[objet]_text_property.property_type` = notice_web OR notice -> crm:E1 [crm:P129 is subject of](https://ontome.net/property/117) crm:E33 [crm:P2 has type](https://ontome.net/ontology/p2) "Notice"
  - complément : if `[objet]_text_property.property_type` = complément -> crm:E1 [crm:P129 is subject of](https://ontome.net/property/117) crm:E33 [crm:P2 has type](https://ontome.net/ontology/p2) "Complément"
  - notes : if exists `[objet].notes` -> crm:E1 [crm:P129 is subject of](https://ontome.net/property/117) crm:E33 [crm:P2 has type](https://ontome.net/ontology/p2) "Notes"
  - contenu de la propriété texte : crm:E33 [crm:P190 has symbolic content](https://ontome.net/ontology/p1916) crm:E62 ; crm:E62 = `[objet]_text_property.text`
  - langue : crm:E33 [crm:P72 has language](https://ontome.net/ontology/p63) crm:E56 ; crm:E56 = `[object].text_property.lang_iso_code` [défaut fra] (cf. [#6](https://github.com/lod4hss-projects/Migration-BHP-to-RDF/issues/6))

## Notices d'autorité
- Propriété : [crm-sup:P8 same as URI](https://ontome.net/property/1943) (cf. [#162](https://github.com/lod4hss-projects/Alignement_symogih.org/issues/162))
- URI C30 de l'autorité : concaténation de `resource_address.uri` et `documentation.identifier`
  - Avec :
    - `documentation.fk_documented_object` = objet de départ
    - `documentation.fk_documenting_entity` = objet numérique correspondant à l'institution qui attribue l'autorité
    - `documentation.identifier` = l'identifiant dans le système d'autorité
    - `resource_adress_concatenation.fk_digital_object` = `documentation.fk_documenting_entity` [moins DiOb...]
    - `resource_adress_concatenation.fk_resource_address` = `resource_adress.pk_ressource_adress`
    - 'resource_adress.uri' = adresse du nom de domaine de l'URI

## Compléments sur les dates

### Type de date

- Dans la BHP, les dates peuvent être typées : 
  - La plus simple, une date unique :
    - Date unique : `information_date.fk_abob_type_information_date` = 246 -> [P82 at some time within](https://ontome.net/property/72)
  - Si la date unique n'est pas exactement connue, l'utilisateur a pu préciser un intervalle :
    - Date unique (à partir de, inclus) : `information_date.fk_abob_type_information_date` = 1125 -> [P82a begin of the begin](https://ontome.net/property/152)
    - Date unique (jusqu'à, inclus) : `information_date.fk_abob_type_information_date` = 1126 -> [P82b end of the end](https://ontome.net/property/153)
  - Si on connaît une période intermédiaire sûre :
    - Période intermédiaire (à partir de, inclus) : `information_date.fk_abob_type_information_date` = 1289 -> [P81a end of the begin](https://ontome.net/property/150)
    - Période intermédiaire (jusqu'à, inclus) : `information_date.fk_abob_type_information_date` = 1290 -> [P81b begin of the end](https://ontome.net/property/151)
- Autres types voir tableau

| Type date symogih | pk abob symogih | propriété GV |
| ------------ | ---------- | ----- |
| Date unique  | 246        | P82   |
| Date unique (à partir de, inclus) | 1125 | P82a |
| Date unique (jusqu'à, inclus) | 1126 | P82b |
| Date intermédiaire | 258 | P81 |
| Période intermédiaire (à partir de, inclus) | 1289 |P81a |
| Période intermédiaire (jusqu'à, inclus) | 1290 | P81b |
| Date de début |1321|P82a|
| Date de début (à partir de, inclus) | 1322 | P82a |
| Date de début (jusqu'à, inclus) | 1323 | P81a |
| Date de fin |256|P82b|
| Date de fin (à partir de, inclus) | 1127 | P81b |
| Date de fin (jusqu'à, inclus) | 1128 | P82b |

### Indication de fiabilité
- Dans la BHP, il est possible aussi de préciser la fiabilité de la date, ce qui n'est pas possible dans GV. Si elle est exacte, aucun problème. Si elle est postulée ou reconstituée, il faut garder la trace de cette précision en ajoutant un commentaire dans l'événement. Cf. https://github.com/geovistory/symogih/wiki/Compl%C3%A9ments
  - TeEn [geov:P19 has comment](https://ontome.net/property/1763) [geov:C20 Comment](https://ontome.net/class/900) avec pour valeur "Date reconstituée" (certainty_date = 2) ou "Date postulée" (certainty_date = 3).
  - Pour indiquer qu'il ne s'agit pas d'un commentaire sur l'entité temporelle mais bien sur la date de cette entité, ajouter un type un comment type : [geov:C20 Comment](https://ontome.net/class/900) [geov:P22 has comment type](https://ontome.net/property/1866) "Commentaire sur la date" (id GV 7953586).

### Compléments et notes
- Dans la BHP, il est possible d'ajouter des compléments ou des notes sur les dates des entités temporelles, ce qui n'est pas possible dans GV. Il faut pouvoir cependant conserver cette information en ajoutant un commentaire dans l'événement. Ces données se trouvent dans les colonnes `information_date.complement`, `information_date.notes` et `information_date.date_hour_label`.
  - cas 1 : `information_date.complement` et `information_date.date_hour_label`
    - TeEn [geov:P19 has comment](https://ontome.net/property/1763) [geov:C20 Comment](https://ontome.net/class/900) [geov:P22 has comment type](https://ontome.net/property/1866) "Compléments sur la date" (id GV 8065621).
  - cas 2 : `information_date.notes`
    - TeEn [geov:P19 has comment](https://ontome.net/property/1763) [geov:C20 Comment](https://ontome.net/class/900) [geov:P22 has comment type](https://ontome.net/property/1866) "Notes sur la date" (id GV 8065632).

### Qualification des dates d'un PeIt
- Certains PeIt n'ont pas d'information de début d'existence et/ou de fin d'existence mais uniquement des dates `[object].begin_year` et `[object].end_year` indiquées dans leur table principale. Ces deux dates correspondent chacune à un événement différent (sauf exception), elles expriment donc la temporalité de ces événements.
- Ces dates peuvent être qualifiées par les colonnes `[object].notes_begin` et `[object].notes_end`. Cette qualification permet d'indiquer quelle propriété du time-span utiliser :

| notes_begin / notes_end | valeur correspondante | propriété GV |
| ----------- | ------------ | ------------ |
| 1 | Jusqu'à (inclus) | P82b |
| 2 | Exact | P82 |
| 3 | Autour de | P81 |
| 4 | À partir de (inclus) | P82a |
| vide | vide | P82 |

### Indication de fiabilité des dates d'un PeIt
- De même que les TeEn, il est possible dans la BHP d'indiquer la fiabilité des dates de début/fin d'existence pour les PeIt dans les champs `[object]_certainty_begin` et `[object]_certainty_end`. Si elle est exacte, aucun problème. Si elle est postulée ou reconstituée, il faut garder la trace de cette précision en ajoutant un commentaire dans l'événement. Cf. https://github.com/geovistory/symogih/wiki/Compl%C3%A9ments
- TeEn [geov:P19 has comment](https://ontome.net/property/1763) [geov:C20 Comment](https://ontome.net/class/900) avec le commentaire suivant :

| certainty_begin | certainty_end | Commentaire |
|--|--|--|
| 2 | | Date de début reconstituée |
|  | 2 | Date de fin reconstituée |
| 3 | | Date de début postulée |
|  | 3 | Date de fin postulée |

## Compléments sur les noms

### Nom standard
- Les objets peuvent avoir plusieurs noms mais un seul nom standard qui correspond au "favorite" de la BHP.
  - `[object].name.is_standard_name` = TRUE

### Type de nom
- Dans la BHP, les noms peuvent être typés :
  - Pour les acteurs : `actor_name.fk_abob_name_type`
  - Pour les autres objets : `[objet]_name.fk_abob_[objet]_name_type`
- Alignement GV :
  - Pour les acteurs : [sdh:C38 Person Appellation in a Language](https://ontome.net/class/868) [sdh:P14 has appellation for language type](https://ontome.net/property/1430) [sdh:C39 Person Appellation in a Language Type](https://ontome.net/class/869/namespace/3)
  - Pour les autres objets : [sdh:C11 Appellation in a Language](https://ontome.net/class/365) [sdh:P14 has appellation for language type](https://ontome.net/property/1430) [sdh:C12 Appellation in a Language Type](https://ontome.net/class/630)

#### Alignement des types

- Person Appellation in a Language Type

| Type symogih | pk abob symogih | pk GV |
| ------------ | ---------- | ----- |
| Surnom       | 1063       | 874320 |
| Pseudonyme   | 1062       | 8067002 |
| Nom de fonction | 1061    | 8067013 |
| Nom de religion | 1059    | 8067024 |
| Nom de baptême | 1060     | 8067035 |
| Nom civil    | 1058       | 8067046 |
| Nom d'usage  | 1368       | 8067059 |

En cas d'absence de type, on considère qu'il s'agit d'un "Nom civil".

- Appellation in a Language Type

| Type symogih | pk abob symogih | pk GV |
| ------------ | ---------- | ----- |
| Surnom       | 1063            | 8067077 |
| Sigle        | 1270            | 1661195 |
| Nom          | 1253            | 1645890 |

En cas d'absence de type, on considère qu'il s'agit d'un "Nom".

### Temporalité des noms

- Dans la BHP, l'utilisation des noms peut être associée à une temporalité avec une date de début et une date de fin : 
  - Date de début : `[object].name.begin_year` -> [sdh:C38 Person Appellation in a Language](https://ontome.net/class/868) OU [sdh:C11 Appellation in a Language](https://ontome.net/class/365) [crm:P82a begin of the begin](https://ontome.net/property/152) "`[object].name.begin_year`"
  - Date de fin : `[object].name.end_year` -> [sdh:C38 Person Appellation in a Language](https://ontome.net/class/868) OU [sdh:C11 Appellation in a Language](https://ontome.net/class/365) [crm:P82b end of the end](https://ontome.net/property/153) "`[object].name.begin_year`"
- Ces dates peuvent être commentées :
  - Commentaire sur la date de début : `[object].name.comment_begin_year` -> [sdh:C38 Person Appellation in a Language](https://ontome.net/class/868) OU [sdh:C11 Appellation in a Language](https://ontome.net/class/365) [geov:P19 has comment](https://ontome.net/property/1763) [geov:C20 Comment](https://ontome.net/class/900) [`[object].name.comment_begin_year`] [geov:P22 has comment type](https://ontome.net/property/1866) "Commentaire sur la date de début" (id GV 8257279).
  - Commentaire sur la date de fin : `[object].name.comment_end_year` -> [sdh:C38 Person Appellation in a Language](https://ontome.net/class/868) OU [sdh:C11 Appellation in a Language](https://ontome.net/class/365) [geov:P19 has comment](https://ontome.net/property/1763) [geov:C20 Comment](https://ontome.net/class/900) [`[object].name.comment_end_year`] [geov:P22 has comment type](https://ontome.net/property/1866) "Commentaire sur la date de fin" (id GV 8257290).

## Association à un projet

- BHP : `associate_project.fk_collective_actor` [`associate_project.fk_object` = `actor.concat_actr`]
- RDF : crm:E1 CIDOC CRM Entity prov:wasAttributedTo crm:E74 Group

### Issues
- [#176](https://github.com/lod4hss-projects/Alignement_symogih.org/issues/176)
- [#8](https://github.com/lod4hss-projects/Migration-BHP-to-RDF/issues/8)

### Règles d'association
```mermaid
flowchart LR
    n0(["Entité symogih"])
    n1{"L'entité est-elle déjà<br/>associée au projet<br/>dans le graphe ?"}
    n2["Associer<br/>l'entité temporelle et<br/>toutes ses entités liées."]
    n3{"L'entité symogih est-elle<br/>liée à une entité temporelle<br/>non associée ?"}
    n4["Associer l'entité<br/>persistante liée."]
    n5{"L'entité symogih est-elle<br/>liée à une entité persistante<br/>non associée ?"}
    n6["STOP"]
    n7{"Une des entités liées<br/>est-elle une<br/>entité temporelle ?"}
    n8["Associer l'entité<br/>au projet dans le graphe."]

    n0 --> n1
    n1 -- oui --> n3
    n3 -- oui --> n2
    n5 -- oui --> n4
    n4 --> n6
    n5 -- non --> n6
    n8 --> n3
    n2 --> n7
    n7 -- oui --> n3
    n1 -- non --> n8
    n7 -- non --> n5
    n3 -- non --> n5

    linkStyle 0,4,6 stroke:#000080,color:#000080
    linkStyle 1,2,3,7 stroke:#008000,color:#008000
    linkStyle 5,8,9,10,11 stroke:#993300,color:#993300

    style n0 fill:#99CCFF,stroke:#000000,stroke-width:1px,color:#000000
    style n1 fill:#C0C0C0,stroke:#000000,stroke-width:1px,color:#000000
    style n2 fill:#FFFF99,stroke:#000000,stroke-width:1px,color:#000000
    style n3 fill:#C0C0C0,stroke:#000000,stroke-width:1px,color:#000000
    style n4 fill:#FFFF99,stroke:#000000,stroke-width:1px,color:#000000
    style n5 fill:#C0C0C0,stroke:#000000,stroke-width:1px,color:#000000
    style n6 fill:#FF9999,stroke:#000000,stroke-width:1px,color:#000000
    style n7 fill:#C0C0C0,stroke:#000000,stroke-width:1px,color:#000000
    style n8 fill:#FFFF99,stroke:#000000,stroke-width:1px,color:#000000
```

### Projets symogih.org

|`collective_actor.pk_collective_actor`|`collective_actor.concat_standard_name`|
|--|--|
|12114|Tiers-Ordre régulier de Saint-François|
|12781|Sippaf|
|12782|Scholasticon|
|13250|Mosare|
|13683|Arrash|
|13691|Couvent Saint Louis|
|14136|Evolution historique des territoires|
|14158|Histoire intellectuelle dans l'Europe moderne|
|14411|Privilèges (projet ANR)|
|14545|Géocatalogue Géo-larhra|
|14632|Livres de piété|
|14638|SIG Avesnois -CR du Nord-Pas-de-Calais|
|14662|Pôle histoire numérique (LARHRA)|
|14679|Groupe du Pôle Histoire Numérique sur le Web de données [à identifier]|
|14698|Monastica|
|14829|Edition du journal de Léonard Michon (1715-1743)|
|14841|Siprojuris|
|15644|Projet correspondance Déléage (1914-1918)|
|15646|LODOCAT|
|15753|Society Religion Science (SRS). Digital intellectual history|
|15788|"Zone" de Paris|
|15789|Etablissements d'enseignement technique|
|15912|Réfugiés huguenots du Dauphiné|
|15960|Correspondance de Jacob Spon (1647-1685)|
|16631|Récits d'émigration du clergé français|
|16959|Réformation et votation|
|20890|Thèse forêts et sociétés|
|21223|Phonobase|
|21341|Recensement forestier de Despine|
|21357|Cimetières et sépultures en France|
|21753|Les représentations iconographiques des territoires de montagne aux XVIe et XVIIe siècles|