# BC360 — Assistant IA local pour le support ERP Microsoft Dynamics 365 Business Central

Système RAG entièrement auto-hébergé qui automatise le traitement des tickets de support Microsoft Dynamics 365 Business Central : un client pose sa question en langage naturel, le système va chercher la réponse dans la documentation et le code de l'ERP, et génère une réponse sourcée — sans qu'aucune donnée ne quitte l'infrastructure de l'entreprise.

Projet de fin d'études de Master Professionnel en Analyse de Données et Intelligence d'Affaires, réalisé chez **Dynamix Services**, partenaire Microsoft Dynamics 365 Business Central (février – juin 2026). Mention Excellent.



https://github.com/user-attachments/assets/e7bfd87a-610b-4b57-9a36-7d241b5ff68f



---

## Le problème

Chez un intégrateur ERP, chaque ticket client demande à un technicien de retrouver une information dispersée entre la documentation Business Central, le code source des extensions et l'historique des tickets déjà résolus. Le temps de traitement est long, et la connaissance accumulée reste dans la tête des techniciens expérimentés.

Une solution basée sur une API cloud (ChatGPT, Claude, Gemini) répondrait au besoin technique, mais pas à la contrainte réelle : **les tickets contiennent des données clients confidentielles** — configurations, données financières, processus métier. Les envoyer chez un tiers n'était pas envisageable.

D'où la contrainte structurante du projet : tout doit tourner en local, sur le matériel de l'entreprise, avec des modèles open source.

## L'architecture

<img width="940" height="600" alt="image" src="https://github.com/user-attachments/assets/12288995-a5b5-4d33-bfd0-84a0a1aee364" />

```
Ticket (texte ou image)
    │
    ├─ EasyOCR ─────────────► extraction du texte des captures d'écran
    ├─ BART-MNLI ──────────► classification zero-shot du ticket
    │
    ▼
Recherche vectorielle
    │
    ├─ BGE-M3 ─────────────► embedding de la question
    ├─ ChromaDB ───────────► récupération des chunks candidats
    ├─ BGE-Reranker-Large ─► réordonnancement par pertinence
    │
    ▼
Génération
    │
    └─ Phi-4 Mini (Ollama) ► réponse en streaming, contexte contraint
```

## Le corpus indexé

| Source | Volume | Stratégie de découpage |
|---|---|---|
| Documentation Business Central | 8 301 pages (11,82 Mo de texte) | Par paragraphe — 2 000 caractères, 10 % de recouvrement |
| Fichiers de code AL | 4 655 fichiers | Découpage par mots-clés structurants du langage |
| Code applicatif C# | 22 fichiers | Découpage *language-aware* — 1 800 caractères |

Le choix d'une stratégie de chunking différente par type de source est délibéré : découper du code comme du texte casse les unités logiques (procédures, tables, classes) et dégrade fortement la qualité de la recherche.

## Du prototype V1 au pipeline V2

C'est la partie la plus instructive du projet.

### V1 — ce qui ne marchait pas

Premier prototype : **Mistral + embeddings all-MiniLM**, sur un échantillon réduit.

Trois problèmes constatés à l'évaluation :

- **Hallucinations** — le modèle inventait des réponses plausibles plutôt que de signaler l'absence d'information dans le contexte fourni.
- **Latence** — plusieurs dizaines de secondes par réponse, incompatible avec un usage en support client.
- **Précision de la recherche** — all-MiniLM est entraîné principalement sur l'anglais et n'est pas spécialisé sur le vocabulaire ERP. Le contexte récupéré était fréquemment hors sujet.

### Ce que j'en ai déduit

Les trois problèmes n'étaient pas indépendants. Un retrieval faible produit un contexte pauvre, et un contexte pauvre pousse mécaniquement le LLM à combler les trous — c'est-à-dire à halluciner. Corriger les embeddings était donc prioritaire sur le changement de LLM, qui aurait été le réflexe le plus intuitif.

### V2 — les corrections

| Composant | V1 | V2 | Motif |
|---|---|---|---|
| Embeddings | all-MiniLM | **BGE-M3** | Multilingue, adapté au corpus mixte français/anglais |
| Reranking | aucun | **BGE-Reranker-Large** | Réordonne les chunks candidats par pertinence réelle |
| LLM | Mistral | **Phi-4 Mini** | Plus léger et plus rapide en inférence locale |
| Prompt | générique | contraintes explicites | Interdit toute réponse hors du contexte fourni |
| Restitution | attente complète | **streaming** | Réactivité perçue par l'utilisateur |

Objectif de génération fixé et tenu : **moins de 15 secondes** par réponse.

## Fonctionnalités

**Assistant conversationnel** — chat multi-tours avec conservation de l'historique, réponses en streaming, traitement des tickets multimodaux (texte + capture d'écran).

**Trois rôles applicatifs** — Manager, Client Business Central, Technicien, avec authentification JWT et cloisonnement des accès.

**Tableau de bord manager** — suivi en temps réel de l'activité de support.

**Prédiction de charge** — modèle de régression linéaire (scikit-learn, split 80/20) estimant les heures de traitement par client, exposé sous forme de microservice d'inférence.

**Spécialisation du modèle** — adaptateur LoRA de 7,4 Mo entraîné sur les tickets résolus (Phi-4 Mini quantifié en 4-bit, SFTTrainer/TRL, GPU T4).

**Chaîne décisionnelle Power BI** — entrepôt en schéma en flocon alimenté par ETL, mesures DAX et 5 indicateurs de pilotage : prévision de charge, taux de résolution IA vs technicien, charge par technicien, départements les plus sollicités, répartition géographique.

## Stack technique

| Couche | Technologies |
|---|---|
| IA / NLP | BGE-M3, BGE-Reranker-Large, Phi-4 Mini, Ollama, BART-MNLI, EasyOCR |
| Base vectorielle | ChromaDB |
| Machine learning | scikit-learn, PyTorch, PEFT, TRL |
| Back-end | ASP.NET Core, Python / FastAPI, JWT |
| Front-end | Angular 21 |
| Données | SQL Server, Power BI, ETL |
| Méthode | CRISP-DM couplé à Scrum — 4 sprints |

## Limites connues

- L'évaluation de la V2 est restée qualitative : le projet n'a pas produit de métrique chiffrée de précision ou de taux de résolution autonome. C'est le prolongement le plus utile à donner au travail.
- Le seuil de 15 secondes est une exigence non fonctionnelle fixée en amont, non une mesure de performance en production.
- L'adaptateur LoRA a été entraîné et exporté, mais n'a pas été évalué comparativement au modèle de base.
- Le système est spécialisé sur Business Central ; l'adapter à un autre ERP demanderait de reconstruire le corpus et les stratégies de chunking.


## Contact

Je reste disponible pour échanger sur ce projet — architecture RAG, choix des modèles, stratégies de chunking, fine-tuning LoRA — ainsi que pour toute opportunité professionnelle ou collaboration en Data Science, IA appliquée et Business Intelligence.

📧 **ibrahimbenhadhria@gmail.com**
📱 **+216 51 952 951**
💼 [linkedin.com/in/ibrahim-ben-hadhria](https://www.linkedin.com/in/ibrahim-ben-hadhria)

N'hésitez pas à me contacter pour toute question technique ou demande de démonstration détaillée.

## Encadrement

**Ibrahim Ben Hadhria** — conception et développement

Encadrante universitaire : Mme Nadia Hachani (ISET Bizerte)
Encadrant technique : M. Aymen Ben Zbiba (Dynamix Services)

ISET Bizerte — année universitaire 2025-2026.


