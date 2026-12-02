# Comprendre les processeurs Intel, les GPU NVIDIA et le développement d'une IA locale

## 1. Évolution de la nomenclature Intel

Intel a progressivement changé la désignation de ses processeurs.

### Ancienne nomenclature
- Intel Core i3
- Intel Core i5
- Intel Core i7
- Intel Core i9

Exemple : Intel Core i9-12900K (12e génération).

### Nouvelle nomenclature
- Intel Core 3, 5, 7 et 9.
- Intel Core Ultra 5, 7 et 9.
- Intel Core Ultra X7 et X9 pour certaines références haut de gamme.

Les numéros de série et de modèle permettent toujours d'identifier les différentes générations et familles.

**À retenir :** Core Ultra représente la gamme premium d'Intel. Les anciennes références Core i9 existent toujours, mais Intel adopte une nouvelle nomenclature.

---

## 2. Intel Core Ultra Series 3 : Panther Lake

Intel a présenté sa gamme Core Ultra Series 3 au CES 2026.

Cette génération repose sur le procédé de fabrication Intel 18A.

### Les principales caractéristiques
- Intel 18A : procédé de fabrication du processeur.
- Panther Lake : nom de code de cette génération.
- Core Ultra X9 et X7 : modèles haut de gamme.
- Core Ultra : gamme premium.
- Intel Core : gamme grand public.

### Les trois composants essentiels

| Composant | Fonction |
|---|---|
| CPU | Calculs généraux et exécution des programmes |
| GPU | Graphismes, jeux et calculs parallèles |
| NPU | Accélération des tâches d'intelligence artificielle |

### Exemple : Intel Core Ultra X9 388H

| Caractéristique | Valeur |
|---|---:|
| Nombre total de cœurs CPU | 16 |
| Performance-cores | 4 |
| Efficient-cores | 8 |
| Low Power Efficient-cores | 4 |
| Threads | 16 |
| Fréquence maximale | 5,1 GHz |
| Cache | 18 Mo |
| Puissance de base | 25 W |
| Puissance Turbo maximale | 80 W |
| Gravure | Intel 18A |
| GPU intégré | Intel Arc B390 |
| Xe-cores | 12 |
| NPU | 50 TOPS |
| RAM maximale supportée | 96 Go |

### Signification des principales caractéristiques

- **Core :** cœur physique de calcul.
- **Thread :** unité logique d'exécution.
- **GHz :** fréquence de fonctionnement.
- **Cache :** mémoire rapide intégrée au processeur.
- **Turbo Boost :** augmentation automatique de la fréquence.
- **TDP / Processor Base Power :** indication de la puissance thermique et énergétique de référence.
- **PCIe :** interface permettant notamment de connecter des SSD et autres périphériques.
- **LPDDR5X :** technologie de mémoire vive.
- **FCBGA :** format de connexion du processeur, généralement soudé à la carte mère.

---

## 3. Intel Arc et NVIDIA GeForce RTX

Il faut distinguer le procédé de fabrication du GPU.

- Intel 18A désigne le procédé de fabrication.
- Intel Arc B390 désigne le GPU intégré au processeur.
- NVIDIA GeForce RTX désigne une famille de GPU dédiés.

Un ordinateur équipé d'une carte graphique NVIDIA haut de gamme sera généralement beaucoup plus performant graphiquement qu'un ordinateur utilisant uniquement un GPU Intel intégré.

### Pourquoi choisir NVIDIA ?

NVIDIA possède un écosystème logiciel particulièrement développé pour :
- Le Deep Learning.
- L'entraînement des modèles IA.
- L'inférence des modèles IA.
- Le calcul scientifique.
- La création 3D.

---

## 4. CUDA : qu'est-ce que c'est ?

CUDA signifie Compute Unified Device Architecture.

C'est une plateforme logicielle développée par NVIDIA qui permet aux applications d'utiliser les capacités de calcul parallèle des GPU NVIDIA.

**CUDA n'est pas un composant matériel.**

Pour l'utiliser, il faut généralement :
1. Un GPU NVIDIA compatible.
2. Un pilote NVIDIA.
3. Les bibliothèques CUDA nécessaires à l'application.

Exemple : PyTorch peut utiliser CUDA pour accélérer les calculs d'un réseau de neurones.

### Architecture simplifiée

```text
Application IA
      |
      v
PyTorch / Bibliothèques compatibles
      |
      v
CUDA
      |
      v
GPU NVIDIA
```

---

## 5. Développer une IA localement

Il est possible d'exécuter des modèles d'intelligence artificielle directement sur son ordinateur, sans nécessairement utiliser une API payante.

### Les modèles disponibles

| Modèle | Développeur |
|---|---|
| Qwen | Alibaba |
| Llama | Meta |
| DeepSeek | DeepSeek |

Ces modèles proposent différentes versions téléchargeables, avec des licences et conditions d'utilisation variables.

### Ollama

Ollama est un outil permettant de télécharger, gérer et exécuter des modèles IA localement.

Exemple :

```bash
# Télécharger Qwen
ollama pull qwen3

# Exécuter Qwen
ollama run qwen3
```

Ollama permet ainsi d'interroger un modèle directement depuis son ordinateur.

Il peut exploiter un GPU compatible pour accélérer l'exécution.

**Important :** Ollama sert principalement à exécuter les modèles, pas à les entraîner.

---

## 6. Comment créer sa propre IA ?

Il existe trois grandes approches.

### A. RAG (Retrieval-Augmented Generation)

Le RAG consiste à connecter un modèle existant à ses propres documents et données.

Exemple :
- Tu disposes de documents PDF.
- Tu les indexes dans une base vectorielle.
- L'utilisateur pose une question.
- Le système retrouve les passages pertinents.
- Le modèle utilise ces informations pour répondre.

Le modèle n'est pas réentraîné : il exploite des connaissances externes.

### B. Fine-tuning

Le fine-tuning consiste à adapter un modèle existant avec un jeu de données supplémentaire.

Cela permet notamment de :
- Personnaliser son comportement.
- Adapter son style de réponse.
- Améliorer certaines tâches spécifiques.
- L'adapter à un domaine particulier.

Outils possibles :
- Unsloth.
- LLaMA Factory.

### C. Entraînement from scratch

Cette approche consiste à entraîner un modèle depuis zéro.

Elle nécessite :
- D'importantes quantités de données.
- Des GPU puissants.
- Beaucoup de mémoire vidéo (VRAM).
- Un budget informatique conséquent.

Ce n'est pas l'approche recommandée pour commencer.

---

## 7. Intégrer une IA locale dans Spring Boot

Il est tout à fait possible d'intégrer un modèle IA local dans une application Java Spring Boot.

### Architecture possible

```text
Frontend Next.js
       |
       v
Backend Spring Boot
       |
       v
Spring AI / LangChain4j
       |
       v
API HTTP Ollama
       |
       v
Modèle Qwen / Llama / DeepSeek
       |
       v
GPU NVIDIA + CUDA
```

On peut également ajouter :

```text
PostgreSQL + pgvector
```

Cette base permet de stocker les embeddings et les connaissances nécessaires au RAG.

### Technologies à apprendre

| Technologie | Utilité |
|---|---|
| Python | Écosystème IA et Machine Learning |
| Ollama | Exécution locale des modèles |
| PyTorch | Développement et entraînement IA |
| CUDA | Accélération GPU NVIDIA |
| Spring AI | Intégration IA dans Spring Boot |
| LangChain4j | Framework IA pour Java |
| PostgreSQL + pgvector | Stockage vectoriel et RAG |

---

## 8. Parcours d'apprentissage recommandé

Pour développer progressivement tes compétences :

1. Installer Ollama.
2. Télécharger et exécuter Qwen localement.
3. Comprendre les LLM, les tokens et les embeddings.
4. Apprendre le fonctionnement du RAG.
5. Intégrer Ollama dans Spring Boot avec Spring AI.
6. Construire une application IA personnalisée.
7. Apprendre le fine-tuning.
8. Étudier CUDA et PyTorch pour exploiter les GPU NVIDIA.
9. Déployer son propre serveur IA.

## Conclusion

L'objectif n'est pas nécessairement de créer un modèle de langage depuis zéro.

Une approche pragmatique consiste à partir d'un modèle existant comme Qwen, à lui fournir des connaissances spécifiques avec le RAG, à le personnaliser éventuellement avec du fine-tuning, puis à l'intégrer dans une application Spring Boot.

Cela permet de construire une véritable application IA personnalisée, avec une infrastructure que tu contrôles.