L'API de Gesform Evolution est prévue pour permettre des interactions entre le système métier et d'autres systèmes.

Le système temporaire de l'API de Gesform Evolution est une implantation incomplète de l'API destinée à fournir les ressources nécessaires au site institutionnel [ANFH.fr](http://www.anfh.fr). Ce système présente les ressources concernant les centres de bilans de compétences et les plans d'actions régionaux.

## Spécifications

La spécification de l'API est consignée dans le document [Gesform Evolution - API v1](https://docs.google.com/document/d/1mGhBQKpE_jTKBTFomEtEWp3L7fZFS5dYFgcQWklF6lk/edit?usp=sharing).

## Ressources disponibles dans le système temporaire

Parmi les ressources décrites dans la spécification, seules les ressources concernant les centres de bilans de compétences et les plans d'actions régionaux sont fournies par le système temporaire :

- Réferentiels ANFH
  - Centre BC : `/api/v1/anfh/centresbc`
- Plans Actions Régionaux (PAR)
  - Région Formation : `/api/v1/par/regions`
  - Action Formation : `/api/v1/par/actions`
  - Axe Formation : `/api/v1/par/axes`

## Accès

L'API est accessible à l'adresse <https://gesform-api.anfh.fr>.

On dispose donc des points d'accès suivants :

- Réferentiels ANFH
  - Centre BC : <https://gesform-api.anfh.fr/api/v1/anfh/centresbc>
- Plans Actions Régionaux (PAR)
  - Région Formation : <https://gesform-api.anfh.fr/api/v1/par/regions>
  - Action Formation : <https://gesform-api.anfh.fr/api/v1/par/actions>
  - Axe Formation : <https://gesform-api.anfh.fr/api/v1/par/axes>

## Exemples

### Référentiels ANFH : Centre BC

> Liste des 2 premiers centres de bilans de compétences de la délégation *Alpes* triée par raison sociale

https://gesform-api.anfh.fr/api/v1/anfh/centresbc?region=ALP&offset=0&limit=2&sortedBy=raisonSociale

```json
{
	"total": 5,
	"items": [
		{
			"id": 44798,
			"derniereModif": "2016-06-06T22:00:00.000Z",
			"region": "ALP",
			"idOrg": 481932,
			"raisonSociale": "ALPHA ET OMEGA GRENOBLE",
			"siret": "39214550400115",
			"nda": "11940479594",
			"site": "http://www.alphaetomega.com/",
			"adresse": {
				"nom": "ALPHA ET OMEGA",
				"voie": "18 Rue DU LAC SAINT ANDRE",
				"cpLocalite": "73370 LE BOURGET DU LAC"
			}
		},
		{
			"id": 44826,
			"derniereModif": "2016-06-07T22:00:00.000Z",
			"region": "ALP",
			"idOrg": 480198,
			"raisonSociale": "CENTRE INSTITUTIONNEL DE BILAN DE COMPETENCE ISERE",
			"siret": "35275702500031",
			"nda": "82380457538",
			"site": "http://www.cibc-isere.fr",
			"adresse": {
				"nom": "CIBC VIENNE",
				"voie": "30 AVENUE DU GENERAL LECLERC",
				"cpLocalite": "38200 VIENNE"
			}
		}
	]
}
```

> Centre de bilan de compétence d'identifiant `43238`

<https://gesform-api.anfh.fr/api/v1/anfh/centresbc/43238>

```json
{
	"id": 43238,
	"derniereModif": "2015-11-29T23:00:00.000Z",
	"region": "ALP",
	"idOrg": 455428,
	"raisonSociale": "GOELAN / MONTBONNOT ST MARTIN",
	"siret": "79017163100019",
	"nda": "82380545638",
	"adresse": {
		"nom": "GOELAN BOURGOIN JAILLEU",
		"cpLocalite": "38300 BOURGOIN JALLIEU"
	}
}
```

### PAR : Régions de formation

> Liste de toutes les régions de formation triée par dénomination

<https://gesform-api.anfh.fr/api/v1/par/regions?offset=0&limit=30&sortedBy=denomination>

```json
{
	"total": 26,
	"items": [
		{
			"code": "ALP",
			"denomination": "Alpes",
			"derniereModif": "2016-06-03T16:14:48.354Z"
		},
		{
			"code": "ALS",
			"denomination": "Alsace",
			"derniereModif": "2016-06-03T16:14:48.264Z"
		},
		{
			"code": "AQU",
			"denomination": "Aquitaine",
			"derniereModif": "2016-06-03T16:14:48.354Z"
		},
		{
			"code": "AUV",
			"denomination": "Auvergne",
			"derniereModif": "2016-06-03T16:14:48.429Z"
		},
		{
			"code": "BAS",
			"denomination": "Basse-Normandie",
			"derniereModif": "2016-06-03T16:14:48.355Z"
		},
		{
			"code": "BGN",
			"denomination": "Bourgogne",
			"derniereModif": "2016-06-03T16:14:48.429Z"
		},
		{
			"code": "BRE",
			"denomination": "Bretagne",
			"derniereModif": "2016-06-03T16:14:48.264Z"
		},
		{
			"code": "CEN",
			"denomination": "Centre",
			"derniereModif": "2016-06-03T16:14:48.368Z"
		},
		{
			"code": "CHA",
			"denomination": "Champagne-Ardenne",
			"derniereModif": "2016-06-03T16:14:48.368Z"
		},
		{
			"code": "COR",
			"denomination": "Corse",
			"derniereModif": "2016-06-03T16:14:48.368Z"
		},
		{
			"code": "FRA",
			"denomination": "Franche-Comté",
			"derniereModif": "2016-06-03T16:14:48.368Z"
		},
		{
			"code": "DGY",
			"denomination": "Guyane",
			"derniereModif": "2016-06-03T16:14:48.303Z"
		},
		{
			"code": "HAU",
			"denomination": "Haute-Normandie",
			"derniereModif": "2016-06-03T16:14:48.303Z"
		},
		{
			"code": "IDF",
			"denomination": "Ile-De-France",
			"derniereModif": "2016-06-03T16:14:48.264Z"
		},
		{
			"code": "LAN",
			"denomination": "Languedoc-Rousillon",
			"derniereModif": "2016-06-03T16:14:48.430Z"
		},
		{
			"code": "LIM",
			"denomination": "Limousin",
			"derniereModif": "2016-06-03T16:14:48.303Z"
		},
		{
			"code": "LOR",
			"denomination": "Lorraine",
			"derniereModif": "2016-06-03T16:14:48.304Z"
		},
		{
			"code": "DMA",
			"denomination": "Martinique",
			"derniereModif": "2016-06-03T16:14:48.264Z"
		},
		{
			"code": "MID",
			"denomination": "Midi-Pyrénées",
			"derniereModif": "2016-06-03T16:14:48.368Z"
		},
		{
			"code": "NOR",
			"denomination": "Nord-Pas de Calais",
			"derniereModif": "2016-06-03T16:14:48.264Z"
		},
		{
			"code": "REU",
			"denomination": "Océan Indien",
			"derniereModif": "2016-06-03T16:14:48.354Z"
		},
		{
			"code": "PAY",
			"denomination": "Pays de la Loire",
			"derniereModif": "2016-06-03T16:14:48.429Z"
		},
		{
			"code": "PIC",
			"denomination": "Picardie",
			"derniereModif": "2016-06-03T16:14:48.484Z"
		},
		{
			"code": "POI",
			"denomination": "Poitou-Charentes",
			"derniereModif": "2016-06-03T16:14:48.303Z"
		},
		{
			"code": "PRO",
			"denomination": "Provence-Alpes-Côte-d'Azur",
			"derniereModif": "2016-06-03T16:14:48.429Z"
		},
		{
			"code": "RHO",
			"denomination": "Rhône",
			"derniereModif": "2016-06-03T16:14:48.354Z"
		}
	]
}
```

### Axes de formation

> Liste des axes de formation 2017 de la délégation Picardie (`PIC`) triée par numéro d'axe.

<https://gesform-api.anfh.fr/api/v1/par/axes?region=PIC&exercice=2017&sortedBy=num>

```json
{
	"total": 6,
	"items": [
		{
			"region": "PIC",
			"exercice": 2017,
			"num": 1,
			"intitule": "Accompagner le parcours professionnel des agents",
			"derniereModif": "2016-06-03T16:14:48.800Z",
			"id": "AVPBu2uvE9FPTnNbTrm-"
		},
		{
			"region": "PIC",
			"exercice": 2017,
			"num": 2,
			"intitule": "Mettre en œuvre une politique GPMC",
			"derniereModif": "2016-06-03T16:14:48.431Z",
			"id": "AVPBvNTBE9FPTnNbTrm_"
		},
		{
			"region": "PIC",
			"exercice": 2017,
			"num": 3,
			"intitule": "Professionnaliser l'ensemble des acteurs de la formation",
			"derniereModif": "2016-06-03T16:14:48.996Z",
			"id": "AVPBvchiE9FPTnNbTrnA"
		},
		{
			"region": "PIC",
			"exercice": 2017,
			"num": 4,
			"intitule": "Prévention des Risques psychosociaux (RPS) et amélioration de la Qualité de vie au travail (QVT)",
			"derniereModif": "2016-06-03T16:14:48.996Z",
			"id": "AVPBvi0FE9FPTnNbTrnB"
		},
		{
			"region": "PIC",
			"exercice": 2017,
			"num": 5,
			"intitule": "Améliorer la connaissance des publics et des pathologies",
			"derniereModif": "2016-06-03T16:14:48.430Z",
			"id": "AVPBvwb-E9FPTnNbTrnC"
		},
		{
			"region": "PIC",
			"exercice": 2017,
			"num": 6,
			"intitule": "Bien connaître l'environnement hospitalier et l'évolution des conditions de travail",
			"derniereModif": "2016-06-03T16:14:48.430Z",
			"id": "AVPBwiY4E9FPTnNbTrnE"
		}
	]
}
```

### Actions de formation

> Liste des 2 premières actions de formation 2017 de la délégation Picardie (`PIC`) affectées sur l'axe d'identifiant `AVPBu2uvE9FPTnNbTrm-` (axe numéro 1) et triée par intitulé.

<https://gesform-api.anfh.fr/api/v1/par/actions?region=PIC&exercice=2017&axe.id=AVPBu2uvE9FPTnNbTrm-&offset=0&limit=2&sortedBy=intitule>

```json
{
	"total": 9,
	"items": [
		{
			"region": "PIC",
			"exercice": 2017,
			"code": "AFR 12",
			"axe": {
				"num": 1,
				"intitule": "Accompagner le parcours professionnel des agents",
				"id": "AVPBu2uvE9FPTnNbTrm-"
			},
			"intitule": "Formations des agents Contrat aidé",
			"contexte": "Les collectivités et les personnes morales de droit public mais aussi les personnes morales de droit privé chargées de la gestion d'un service public (régie de transport, établissement de soins) peuvent conclure des contrats uniques d'insertion (CUI), créés  par la loi du 1er décembre 2008 (en remplacement des contrats d'avenir et des contrats d'accompagnement dans l'emploi).\n\nLe contrat unique d'insertion - contrat d'accompagnement dans l'emploi (CUI-CAE) est ouvert aux \"personnes sans emploi rencontrant des difficultés sociales et professionnelles particulières d'accès à l'emploi\". Il est conclu pour une durée déterminée comprise en 6 et 24 mois et sa durée hebdomadaire de travail est au minimum de 20 heures.",
			"objectifs": "L' ANFH Picardie vous offre un dispositif financier vous permettant de proposer à vos agents en contrat aidé en projet de formation, individuel ou collectif, qui sera intégralement pris en charge par l'ANFH sur les fonds régionaux.\n\n**Attention cette enveloppe financière est limitée.**\n\n**Ce que nous finançons :**\n- Les frais pédagogiques\n- Les frais de déplacement",
			"autre": "**Comment en bénéficier**\n\nUne demande de prise en charge dûment signée par l'établissement est à  retourner à l'ANFH.\n\nPour recevoir la demande type de prise en charge, vous pouvez contacter : Cathy HAPPE",
			"typologie": {
				"code": "2",
				"libelle": "Formation continue ou Développement des connaissances et des compétences"
			},
			"nature": "R",
			"publics": [],
			"modules": [],
			"planifications": [],
			"derniereModif": "2016-06-03T16:14:53.859Z",
			"id": "AVP1fpu2IR9-2yyjW7SB"
		},
		{
			"region": "PIC",
			"exercice": 2017,
			"code": "AFR 13",
			"axe": {
				"num": 1,
				"intitule": "Accompagner le parcours professionnel des agents",
				"id": "AVPBu2uvE9FPTnNbTrm-"
			},
			"intitule": "Formations des agents Contrat avenir",
			"contexte": "Les emplois d’avenir ont pour ambition d’améliorer l’insertion professionnelle et l’accès à la qualification des jeunes peu ou pas qualifiés, confrontés à des difficultés particulières d’accès à l’emploi.\n\nLes emplois d’avenir (EA) doivent permettre aux jeunes d’accéder à une première expérience professionnelle reconnue sur le marché du travail et/ou acquérir des compétences leur permettant d’évoluer vers un autre emploi. \n\nPour plus d’informations, un site internet du Ministère du Travail et de l’Emploi dédié aux Emplois Avenir est consultable à l’adresse suivante : http://travail-emploi.gouv.fr/emplois-d-avenir,2189/\n\n**LE PARCOURS DE FORMATION :**\n\nChaque jeune devra se voir proposer une formation avec octroi à la fin de celle-ci d’une attestation de formation.\n\nCe parcours reposera sur un fort engagement des employeurs (tutorat, formation, capacité d’accompagnement, place…) et sur un accompagnement renforcé assuré essentiellement par les missions locales mais également Pôle emploi et Cap emploi (pour les travailleurs handicapés).\n\nVous trouverez les coordonnées des missions locales sur le site internet du réseau des Missions Locales de Picardie",
			"objectifs": "L’ANFH peut  aider les établissements hospitaliers dans le financement de  parcours de formation individualisés après concertation entre le jeune en Contrat Emploi d’Avenir, l’établissement employeur et la mission locale. Une enveloppe de crédits délégués par l’Etat avec un montant pour chaque région permet de vous proposer leur prise en charge.\n\n**1° Le financement des formations des jeunes en contrat EAV**\n**Peuvent être prises en charge des formations :** \n- de remise à niveau\n- des préparations aux concours\n- des formations qualifiantes et diplômantes.\n\n**2° Le financement des formations du tuteur**\n\n**ATTENTION **: Les prises en charge ne peuvent porter que sur des formations réalisées pendant la durée du contrat de travail avec l’établissement hospitalier employeur.",
			"autre": "**CE QUI EST FINANCE\n\nLa prise en charge sur les crédits spécifiques comprend :\n\nPour la formation du jeune :\n- Les frais pédagogiques\n- Les frais de déplacement\n- Les  25  %  du  salaire  restant  à  charge  de  l’établissement pour les formations diplômantes\n\nPour la formation du tuteur :\n- Les frais pédagogiques\n- Les frais de déplacement\n\nUne demande de prise en charge spécifique dûment signée par l’établissement est à retourner à l’ANFH accompagnée de la copie du contrat de travail de l’agent et de la convention de formation.\nIl est nécessaire d’établir une demande par agent",
			"typologie": {
				"code": "2",
				"libelle": "Formation continue ou Développement des connaissances et des compétences"
			},
			"nature": "R",
			"publics": [],
			"modules": [],
			"planifications": [],
			"derniereModif": "2016-06-03T16:14:54.938Z",
			"id": "AVP1fi7jIR9-2yyjW7SA"
		}
	]
}
```




> Une action factice mais plus complétée

```json
{
    "region": "PIC",
    "exercice": 2018,
    "code": "EXEMPLE SM",
    "axe": {
        "num": 1,
        "intitule": "Lorem ipsum dolor sit amet",
        "id": "AVPxNSgQIR9-2yyjW7RQ"
    },
    "intitule": "Prise en main des outils de bureautique",
    "contexte": "Lorem ipsum dolor sit amet, consectetur adipiscing elit. Curabitur at sapien orci. Aliquam tincidunt arcu nisl, in ornare magna pharetra sit amet. Fusce vitae egestas lorem. Donec congue ipsum quis dignissim dapibus. Ut quis sapien fringilla, luctus lectus non, accumsan sapien. In tempus ligula sit amet odio rhoncus, sed varius augue mollis. Curabitur blandit nisi sed erat eleifend, at malesuada nisl pretium. Praesent ipsum orci, lobortis semper nisi ac, laoreet ultricies elit. Etiam bibendum condimentum quam. Aenean ultricies lacus ante, ut ullamcorper arcu condimentum mattis. Vestibulum venenatis lorem nec tincidunt auctor. Cras ipsum risus, blandit sit amet eleifend at, pretium porta sapien. Aliquam condimentum dictum risus vitae venenatis. Nullam ornare efficitur lectus sit amet rutrum.",
    "objectifs": "In varius aliquam est et fermentum. Etiam eu gravida ligula, eget commodo est. Phasellus auctor odio in elementum efficitur. Fusce id risus eu risus auctor fringilla. Donec vel posuere eros, quis mattis velit. Aenean pharetra, lorem eget fringilla facilisis, tortor magna ornare dolor, maximus vestibulum nisl augue eget ante. Vivamus quis ligula sapien. Cras nec sagittis urna, bibendum posuere quam. Vivamus feugiat, sapien a consequat interdum, urna est dapibus nisi, porta blandit leo urna vel turpis. Fusce in blandit risus. Morbi sit amet urna id turpis aliquam ultrices. Donec vel malesuada arcu. Vivamus facilisis, elit at bibendum auctor, orci ante luctus lectus, ac dignissim odio erat sed lacus. Ut turpis diam, blandit sit amet condimentum eget, imperdiet eget dui. Sed a mi id lacus ullamcorper dignissim.",
    "autre": "Cras vitae euismod arcu. Nunc vitae gravida turpis, quis dapibus massa. Proin lacinia nulla non erat luctus, eu posuere orci tincidunt. Duis eget hendrerit tellus. In eu faucibus nunc, eget posuere est. Proin iaculis ante quis luctus auctor. Duis iaculis felis sit amet mauris congue, a sagittis ante aliquam. Vestibulum commodo elit est, at gravida augue ultricies viverra.",
    "typologie": {
        "code": "1",
        "libelle": "Formation professionnelle initiale"
    },
    "titulaire": "AFPA",
    "nature": "R",
    "publics": [
        "Agent(e) d'entretien des espaces verts",
        "Architecte / Urbaniste du SI",
        "Audioprothésiste"
    ],
    "modules": [
        {
            "num": 1,
            "intitule": "Initiation Excel",
            "contexte": "Suspendisse facilisis mollis diam, et blandit nunc consectetur at. Phasellus vestibulum vulputate nunc, non vulputate dui pulvinar id. Nam ut imperdiet libero, sed consequat risus. Maecenas ut neque neque. Duis quis ullamcorper massa. Maecenas et ex facilisis, vehicula nulla ac, interdum eros. In hac habitasse platea dictumst. In efficitur accumsan posuere. Nam ultrices maximus ipsum, sit amet vehicula urna vestibulum vel. Aliquam lorem augue, mollis in efficitur ut, semper in est. Pellentesque habitant morbi tristique senectus et netus et malesuada fames ac turpis egestas.",
            "objectifs": "Donec tincidunt elit enim, ac fermentum tortor mattis in. Vestibulum ut nisl quam. Etiam interdum augue non tellus scelerisque, in lobortis magna vulputate. Pellentesque fringilla libero ac tellus varius, et tempus sapien fermentum. Maecenas at nibh eu odio interdum cursus. Pellentesque consectetur tempor nulla et feugiat. Ut varius blandit lorem, at consequat urna iaculis volutpat. Proin varius sit amet libero quis venenatis. Vestibulum ullamcorper urna id sagittis mollis. Cras ornare est libero, sit amet congue diam sodales et.",
            "programme": "Lorem ipsum dolor sit amet, consectetur adipiscing elit. Curabitur at sapien orci. Aliquam tincidunt arcu nisl, in ornare magna pharetra sit amet. Fusce vitae egestas lorem. Donec congue ipsum quis dignissim dapibus. Ut quis sapien fringilla, luctus lectus non, accumsan sapien. In tempus ligula sit amet odio rhoncus, sed varius augue mollis. Curabitur blandit nisi sed erat eleifend, at malesuada nisl pretium. Praesent ipsum orci, lobortis semper nisi ac, laoreet ultricies elit. Etiam bibendum condimentum quam. Aenean ultricies lacus ante, ut ullamcorper arcu condimentum mattis. Vestibulum venenatis lorem nec tincidunt auctor. Cras ipsum risus, blandit sit amet eleifend at, pretium porta sapien. Aliquam condimentum dictum risus vitae venenatis. Nullam ornare efficitur lectus sit amet rutrum.",
            "duree": "P5D",
            "formateur": "AFPA",
            "publics": [
                "Agent(e) d'entretien des espaces verts",
                "Architecte / Urbaniste du SI"
            ]
        },
        {
            "num": 2,
            "intitule": "Initiation Word",
            "contexte": "In varius aliquam est et fermentum. Etiam eu gravida ligula, eget commodo est. Phasellus auctor odio in elementum efficitur. Fusce id risus eu risus auctor fringilla. Donec vel posuere eros, quis mattis velit. Aenean pharetra, lorem eget fringilla facilisis, tortor magna ornare dolor, maximus vestibulum nisl augue eget ante. Vivamus quis ligula sapien. Cras nec sagittis urna, bibendum posuere quam. Vivamus feugiat, sapien a consequat interdum, urna est dapibus nisi, porta blandit leo urna vel turpis. Fusce in blandit risus. Morbi sit amet urna id turpis aliquam ultrices. Donec vel malesuada arcu. Vivamus facilisis, elit at bibendum auctor, orci ante luctus lectus, ac dignissim odio erat sed lacus. Ut turpis diam, blandit sit amet condimentum eget, imperdiet eget dui. Sed a mi id lacus ullamcorper dignissim.",
            "objectifs": "Cras vitae euismod arcu. Nunc vitae gravida turpis, quis dapibus massa. Proin lacinia nulla non erat luctus, eu posuere orci tincidunt. Duis eget hendrerit tellus. In eu faucibus nunc, eget posuere est. Proin iaculis ante quis luctus auctor. Duis iaculis felis sit amet mauris congue, a sagittis ante aliquam. Vestibulum commodo elit est, at gravida augue ultricies viverra.",
            "programme": "Suspendisse facilisis mollis diam, et blandit nunc consectetur at. Phasellus vestibulum vulputate nunc, non vulputate dui pulvinar id. Nam ut imperdiet libero, sed consequat risus. Maecenas ut neque neque. Duis quis ullamcorper massa. Maecenas et ex facilisis, vehicula nulla ac, interdum eros. In hac habitasse platea dictumst. In efficitur accumsan posuere. Nam ultrices maximus ipsum, sit amet vehicula urna vestibulum vel. Aliquam lorem augue, mollis in efficitur ut, semper in est. Pellentesque habitant morbi tristique senectus et netus et malesuada fames ac turpis egestas.",
            "duree": "P5D",
            "formateur": "AFPA",
            "publics": [
                "Audioprothésiste"
            ]
        }
    ],
    "planifications": [
        {
            "calendrier": [
                {
                    "debut": "2018-05-07",
                    "fin": "2018-05-11",
                    "ville": "PARIS",
                    "detail": "Module 1"
                },
                {
                    "debut": "2018-05-14",
                    "fin": "2018-05-18",
                    "ville": "PARIS",
                    "detail": "Module 2"
                }
            ]
        },
        {
            "calendrier": [
                {
                    "debut": "2018-07-09",
                    "fin": "2018-07-13",
                    "ville": "Marseille",
                    "detail": "Module 1"
                },
                {
                    "debut": "2018-11-12",
                    "fin": "2018-11-16",
                    "ville": "Marseille",
                    "detail": "Module 2"
                }
            ]
        }
    ],
    "derniereModif": "2017-06-03T16:14:53.859Z",
    "id": "AVPxM__qIR9-2yyjW7RO"
}
```