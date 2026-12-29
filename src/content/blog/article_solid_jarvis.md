---
title: "JARVIS et SOLID : reconstruire mes moteurs pour les faire mûrir"
description: "Retour d'expérience sur le découpage de moteur_gemma et moteur_scoring sous AppDaemon, pour un code lisible, modifiable et évolutif."
pubDate: 2026-12-29
tags: ["home-assistant","appdaemon","jarvis","python","solid","architecture","domotique"]
---

## Une base qui fonctionne, et après ?

Après avoir revu la notion SOLID, j'ai voulu reconstruire mes fichiers. Mes deux moteurs fonctionnaient, mais chacun tenait dans un seul fichier qui faisait un peu tout.

Mes objectifs, dans l'ordre :

- un code **lisible** ;
- ensuite **modifiable** ;
- et enfin **évolutif**.

Je n'ai pas une vérité, j'ai un principe de fonctionnement. C'est cette idée que je veux faire mûrir, et pour cela il faut pouvoir y toucher sans tout casser.

## Moteur GEMMA : quel état ?

| Fichier | Sa responsabilité |
|---|---|
| `moteur_gemma.py` | orchestrer : lire, chronométrer, calculer, publier |
| `lecture_signaux.py` | lire Home Assistant (les nouveaux capteurs passeront par là) |
| `chronos.py` | depuis quand un signal est actif |
| `calcul_score.py` | les scores, en Python pur |
| `publication.py` | JSON, sensor et debug |
| `gemma_interfaces.py` | le I |

## Moteur de scoring : quelle action ?

| Fichier | Sa responsabilité |
|---|---|
| `moteur_scoring.py` | écouter et orchestrer |
| `environnement.py` | lire la présence, les états GEMMA et la météo |
| `arbitre.py` | décider qui gagne sur quel actionneur |
| `actionneur.py` | retrouver l'entité et la piloter |
| `extinction.py` | les minuteurs d'extinction par pièce |
| `scoring_interfaces.py` | le I |

## Le S avant le I

Je pensais appliquer le **I** (ségrégation des interfaces). En réalité, l'essentiel du travail relève du **S** : une responsabilité par module.

Le **I** se trouve dans les fichiers d'interfaces. Chaque composant déclare le minimum qu'il attend d'AppDaemon :

```python
class Planificateur(Journal, Protocol):
    def run_in(self, callback: Any, delay: int, **kwargs: Any) -> Any: ...
    def cancel_timer(self, handle: Any) -> Any: ...
```

Les minuteurs n'ont donc pas à savoir allumer ou éteindre une lumière. Attention : Python ne l'impose pas à l'exécution. C'est un vérificateur de types, comme Pylance, qui peut le signaler.

## Le piège dans apps.yaml

J'ai déclaré mes nouveaux fichiers sous `dependencies`. Résultat : un `KeyError` et AppDaemon à l'arrêt.

`dependencies` attend des noms d'**apps**, pas des modules Python. Les modules sont chargés par de simples `import`, et `apps.yaml` n'a pas besoin de changer.

## Où j'en suis

- **Scoring :** testé en conditions réelles dans la cuisine, avec extinction 5 minutes après la disparition de la pièce.
- **GEMMA :** démarré sans erreur avec ses 24 états ; son comportement reste à valider dans la durée.

## Ce qui reste imparfait

- Toutes les personnes présentes reçoivent aujourd'hui le même état.
- La recherche des signaux par suffixe peut attraper le mauvais capteur.
- Certains modules portent encore plusieurs rôles, comme `environnement.py`.

## L'avenir

J'estime n'être qu'à 10 ou 20 % de mes capteurs. Je vise à remplacer mes PIR Zigbee par des combos PIR/LD2450, et à exploiter une intégrale des vecteurs de mouvement comme indice supplémentaire dans le scoring.

Une base, une idée, et maintenant de la place pour la faire grandir...
