Ticket général : https://github.com/lod4hss-projects/Migration-BHP-to-RDF/issues/8

## Créateur
[#193](https://github.com/lod4hss-projects/Alignement_symogih.org/issues/193)

- BHP : `creator` (dans toutes les tables) [`creator` = `admin_users.pk_user`]
- RDF : crm:E1 CRM Entity _pav:Created by_ crm:E51 Person

### Utilisateurs symogih.org

- `admin_users`

Pour respecter la protection des données personnelles, il est recommandé de se limiter à n'identifier les utilisateurs que par leur pk_user.

## Date de création

- BHP : `creation_time` (dans toutes les tables)
- RDF : crm:E1 CRM Entity _pav:Created on_ crm:E61 Time

## Dernier modificateur
[#194](https://github.com/lod4hss-projects/Alignement_symogih.org/issues/194)

- BHP : `modifier` (dans toutes les tables) [`modifier` = `admin_users.pk_user`]
- RDF : crm:E1 CRM Entity _pav:Contributed by_ crm:E51 Person

## Dernière date de modification

- BHP : `creation_time` (dans toutes les tables)
- RDF : crm:E1 CRM Entity _pav:Last updated on_ crm:E61 Time

## Association à un projet
[#176](https://github.com/lod4hss-projects/Alignement_symogih.org/issues/176)

- BHP : `associate_project.fk_collective_actor` [`associate_project.fk_object` = `actor.concat_actr`]
- RDF : crm:E1 CRM Entity _prov:wasAttributedTo_ crm:E74 Group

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

## URIs

### URI symogih.org
[#195](https://github.com/lod4hss-projects/Alignement_symogih.org/issues/195)

- BHP : https://symogih.org/resource/identifiant_alphanumérique (Actr125, AbOb12, Info12589, etc.)
- RDF : crm:E1 CRM Entity _owl:sameAs_ https://symogih.org/resource/identifiant_alphanumérique

### Autres URIs
[#162](https://github.com/lod4hss-projects/Alignement_symogih.org/issues/162)

- BHP : l'URI est la concaténation de `resource_address.uri` et `documentation.identifier`.
  - Avec :
    - `documentation.fk_documented_object` = objet de départ
    - `documentation.fk_documenting_entity` = objet numérique correspondant à l'institution qui attribue l'autorité
    - `documentation.identifier` = l'identifiant dans le système d'autorité
    - `resource_adress_concatenation.fk_digital_object` = `documentation.fk_documenting_entity` [moins DiOb...]
    - `resource_adress_concatenation.fk_resource_address` = `resource_adress.pk_ressource_adress`
    - 'resource_adress.uri' = adresse du nom de domaine de l'URI
- RDF : crm:E1 CRM Entity _owl:sameAs_ `URI`