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

> Liste des axes de formation 2017 de la délégation Picardie (`PIC`).

<https://gesform-api.anfh.fr/api/v1/par/axes?region=PIC&exercice=2017>

```json
{
    "total": 6,
    "items": [
        {
            "region": "PIC",
            "exercice": 2017,
            "num": 2,
            "intitule": "bien connaitre l'environnement hospitalier et l'évolution des conditions de travail",
            "id": "AVPBvNTBE9FPTnNbTrm_"
        },
        {
            "region": "PIC",
            "exercice": 2017,
            "num": 5,
            "intitule": "accompagner le parcours professionnel des agents",
            "id": "AVPBvwb-E9FPTnNbTrnC"
        },
        {
            "region": "PIC",
            "exercice": 2017,
            "num": 6,
            "intitule": "prévention des Risques Psycho-Sociaux (RPS) et amélioration de la Qualité de Vie au Travail (QVT)",
            "id": "AVPBwiY4E9FPTnNbTrnE"
        },
        {
            "region": "PIC",
            "exercice": 2017,
            "num": 1,
            "intitule": "améliorer la connaissance des publics et des pathologies",
            "id": "AVPBu2uvE9FPTnNbTrm-"
        },
        {
            "region": "PIC",
            "exercice": 2017,
            "num": 3,
            "intitule": "mettre en oeuvre une politique GPMC",
            "id": "AVPBvchiE9FPTnNbTrnA"
        },
        {
            "region": "PIC",
            "exercice": 2017,
            "num": 4,
            "intitule": "professionnaliser l'ensemble des acteurs de la formation",
            "id": "AVPBvi0FE9FPTnNbTrnB"
        }
    ]
}
```

### Actions de formation

> Liste des 2 premières actions de formation 2016 de la délégation Picardie (`PIC`).

<https://gesform-api.anfh.fr/api/v1/par/actions?region=PIC&exercice=2016&offset=0&limit=2>

```json
{
    "total": 55,
    "items": [
        {
            "region": "PIC",
            "intitule": "MAINTIEN DANS L'EMPLOI, RECLASSEMENT PROFESSIONNEL ET RECONVERSION : OUTILS, DISPOSITIFS ET ACCOMPAGNEMENT",
            "nature": "C",
            "contexte": "Un nombre important de dossiers traités en commissions départementales de réformes, en comité médical départemental, par les services de médecine du travail, l’encadrement, les DRH ou les directions fonctionnelles témoignent de l’usure au travail.\n\nCe constat montre qu’il est nécessaire de mettre en place et/ou renforcer la mise en place de dispositifs pour maintenir et reclasser les personnels de la Fonction Publique Hospitalière.",
            "objectifs": "*   **S’approprier** les outils et dispositifs existants.\n*   **Mener** une réflxion et mettre en place un dispositif dans son établissement.\n*   **Accompagner** les agents concernés à chaque étape de changement de son parcours professionnel",
            "titulaire": "ADECCO TRAINING",
            "publics": [
                "Personnels de la DRH, membres du CHSCT, médecins du travail, directions des soins"
            ],
            "modules": [
                {
                    "num": 1,
                    "intitule": "MAINTIEN DANS L'EMPLOI, RECLASSEMENT PROFESSIONNEL ET RECONVERSION : OUTILS, DISPOSITIFS ET ACCOMPAGNEMENT",
                    "programme": "**JOUR 1**\n\n**Les textes en vigueur :**\n\n• Partage des définitions des différents termes (ex: incapacité/invalidité/inaptitude ; reconversion/reclassement).\n\n• Les obligations respectives de l’employeur public et des agents concernés.\n\n• Dispositifs existants.\n\n• Exemples concrets.\n\n• Opportunités et contraintes de mise en œuvre.\n\n• Diagnostic : typologie des agents en situation d’usure professionnelle, dispositifs associés.\n\n• Travail individuel d’analyse.\n\n• Grille de questionnement.\n\n• Forces et priorités d’action.\n\n• Dispositifs, aides fiancières, réseaux régionaux.\n\n• Étude de cas.\n\n• Fiches de synthèse.\n\n**JOUR 2**\n\n**Cas concrets :**\n\n• La posture en situation.\n\n• Les techniques d’écoute, de questionnement de coaching.\n\n• Les différentes étapes de l’entretien.\n\n• La communication non violente.\n\n• Simulations d’entretiens.\n\n• Accueil d’un agent en situation de souffrance.\n\n• Gestion de conflt.\n\n• Retour d’un agent après une longue maladie.\n\n• Traitement d’une situation de mobilité insatisfaisante.\n\n• Stratégies et Plans d’action.\n\n**Situations prioritaires, plan d’action :**\n\n• Agent concerné.\n\n• Problématique clé.\n\n• Solutions envisagées.\n\n• Dispositifs activables.\n\n• Acteurs, partenaire à solliciter.\n\n• Prochaines étapes.",
                    "duree": "P2D"
                }
            ],
            "planifications": [],
            "exercice": 2016,
            "code": "AFC22",
            "id": "12539"
        },
        {
            "region": "PIC",
            "intitule": "VERS LE BIEN-ÊTRE AU TRAVAIL",
            "nature": "R",
            "contexte": "Diverses situations de stress, de risques, la plupart du temps induites par des patients en situation de détresse tant au niveau social, économique qu’au niveau psychologique, peuvent modifier l’équilibre physique et mental des professionnels de la FPH. L’évolution du contexte économique et social impacte l’organisation du travail (restructuration, délocalisation, réorganisation territoriale...) modifie la perception qu’a le salarié de sa place et de son rôle dans l’établissement. La médiatisation des faits dramatiques survenus dans certaines entreprises, a mis en évidence la nécessité d’appréhender et de prévenir les risques psychosociaux. La jurisprudence progressivement s’est adaptée à la réalité, conduisant les pouvoirs publics à réglementer et encadrer cette approche de la souffrance au travail.\n\nIl est donc nécessaire de pouvoir identifier et prévenir les risques psychosociaux afin d’améliorer les conditions de travail des agents de la FPH.",
            "objectifs": "*   **Clarifier** la représentation des notions de stress, mal-être et bien-être.\n*   **Définir** les composantes de la souffrance au travail, de l’usure professionnelle et apprendre à y remédier.\n*   **Identifier** les leviers de bien-être au plan individuel et collectif.",
            "titulaire": "DEMETER SANTE",
            "publics": [
                "Tout public\n\n**DATES ET LIEU**\n\n**ANFH PICARDIE**\n\n**Groupe 1**\n\n20.21.22|04|2016\n\n20|05|2016\n\n**Groupe 2**\n\n14.15.16|09|2016\n\n03|10|2016\n\n**Groupe 3**\n\n08.09.10|11|2016\n\n01|12|2016"
            ],
            "modules": [
                {
                    "num": 1,
                    "intitule": "VERS LE BIEN-ÊTRE AU TRAVAIL",
                    "programme": "**JOUR 1**\n\n**Comprendre et promouvoir le cheminement qui conduit des RPS au bien-être au travail.**\n\n• Mal-être et souffrances au travail : état des lieux.\n\n• Les RPS aujourd’hui, les 4 groupes de RPS.\n\n• L’usure professionnelle, naissance de la notion d’usure professionnelle au burn-out.\n\n• Les mécanismes qui conduisent à l’usure professionnelle.\n\n• Les facteurs de la souffrance au travail et de l’usure professionnelle.\n\n• Identification des facteurs de risques personnels.\n\n**JOUR 2**\n\n**Comprendre et promouvoir le cheminement qui conduit des RPS au bien-être au travail.**\n\n• Le stress, le moteur de l’action.\n\n• Les apports de neurosciences à la compréhension du stress.\n\n• Sortir du mal-être au travail.\n\n• La définition de la qualité de vie au travail.\n\n• Les leviers du bien-être au travail.\n\n• Les ressources propres au milieu du travail.\n\n**JOUR 3**\n\n**Développer ses compétences pour gérer les émotions négatives et renforcer les habiletés pour favoriser les émotions positives.**\n\n• Les apports pratiques de la psychologie positive.\n\n• Les techniques physiques d’apaisement, de retour au calme intérieur.\n\n• Les 2 modes de traitement des informations sources de stress.\n\n• Le stress au travail, les grandes catégories de stress.\n\n• Le ré-encodage des situations stressantes ou contrariantes.\n\n**JOUR 4**\n\n**Comprendre les liens entre bien-être et bien faire au travail.**\n\n• Les pistes d’action pour un renouvellement des pratiques.\n\n• Le travail à cœur et le cœur de métier.\n\n**Développer des expériences professionnelles porteuses de sens.**\n\n• Les expériences professionnelles porteuses de sens.\n\n• Les 3 dimensions du sens et du temps.\n\n• L’issue pratique : la pensée réflexive.\n\n• L’ouverture à la pensée élargie",
                    "duree": "P4D"
                }
            ],
            "planifications": [],
            "exercice": 2016,
            "code": "AFR35",
            "id": "12526"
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
    "id": "AVPxM__qIR9-2yyjW7RO"
}
```