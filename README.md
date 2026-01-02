# 🤖 Workshop : Agents d'Intelligence Artificielle avec LangChain et Google Gemini

## 📋 Description

Workshop pratique de **1h30** pour découvrir les agents d'intelligence artificielle et apprendre à créer des systèmes multi-agents avec LangChain et Google Gemini.

**Public cible** : Lycéens (Seconde, Première, Terminale)

## 🎯 Objectifs du Workshop

À la fin de ce workshop, les participants sauront :
- ✅ Pourquoi les LLMs seuls ne suffisent pas
- ✅ Comment créer un agent avec des outils
- ✅ Comment un agent raisonne et prend des décisions (cycle ReAct)
- ✅ Comment faire collaborer plusieurs agents ensemble

## 📚 Programme (1h30)

### **Partie 1 : Les Limites des LLMs Sans Outils (15 min)**
- Démonstration des échecs des LLMs seuls
- Tests pratiques : calculs, heure actuelle, infos en temps réel
- **Exercice participatif** : Les élèves testent les limites

### **Partie 2 : Créer un Agent avec des Outils (25 min)**
- Création de 4 outils (calculatrice, heure, aléatoire, capitales)
- Assemblage de l'agent avec LangChain
- Comparaison avant/après
- **Exercice participatif** : Tester l'agent

### **Partie 3 : Comprendre le Raisonnement d'un Agent (20 min)**
- Explication du cycle **ReAct** (Reasoning + Acting)
- Analyse pas-à-pas : Thought → Action → Observation → Answer
- Exemples simples et complexes
- **Exercice participatif** : Créer des questions complexes

### **Partie 4 : Système Multi-Agents (30 min)**
- Création de 3 agents spécialisés :
  - 🧮 Agent Mathématicien
  - 🌍 Agent Géographe
  - 🎯 Agent Coordinateur
- Démonstration de la collaboration
- Test avec questions nécessitant 2 agents
- **Exercice participatif** : Questions multi-agents

## 🛠️ Prérequis Techniques

### Logiciels nécessaires :
- Python 3.8+
- Jupyter Notebook ou Google Colab
- Connexion Internet

### Bibliothèques Python :
```bash
pip install langchain langchain-google-genai langchain-community python-dotenv
```

### Clé API Google Gemini :
1. Allez sur https://ai.google.dev/
2. Cliquez sur "Get API Key"
3. Créez une clé API (GRATUIT !)
4. Copiez la clé

## 🚀 Installation et Démarrage

### Option 1 : Jupyter Notebook (Local)

```bash
# 1. Cloner ou télécharger le workshop
git clone <repo-url>
cd workshop-agents-ia

# 2. Installer les dépendances
pip install -r requirements.txt

# 3. Créer un fichier .env avec votre clé
echo "GOOGLE_API_KEY=votre_clé_ici" > .env

# 4. Lancer Jupyter
jupyter notebook Workshop_Agents_IA_90min.ipynb
```

### Option 2 : Google Colab (Recommandé pour les débutants)

1. Téléchargez le fichier `Workshop_Agents_IA_90min.ipynb`
2. Allez sur https://colab.research.google.com/
3. File → Upload notebook → Sélectionnez le fichier
4. Dans la première cellule de code, ajoutez :
```python
import os
os.environ["GOOGLE_API_KEY"] = "votre_clé_ici"
```
5. Exécutez les cellules une par une

## 📁 Structure du Projet

```
workshop-agents-ia/
│
├── Workshop_Agents_IA_90min.ipynb  # Notebook principal du workshop
├── README.md                        # Ce fichier
├── requirements.txt                 # Dépendances Python
└── .env.example                     # Exemple de fichier de configuration
```

## 💡 Concepts Clés Abordés

### 1. LLM vs Agent
- **LLM** : Modèle de langage qui peut seulement "parler"
- **Agent** : LLM + Outils + Capacité de raisonnement

### 2. Outils (Tools)
Fonctions Python que l'agent peut utiliser :
- Calculatrice
- Date/Heure
- Générateur de nombres aléatoires
- Base de données (capitales)

### 3. Cycle ReAct
```
Thought (Pensée) → Action (Outil) → Observation (Résultat) → Answer (Réponse)
```

### 4. Système Multi-Agents
Architecture où plusieurs agents spécialisés collaborent via un coordinateur.

## 🎓 Pour Aller Plus Loin

### Projets suggérés :

**Niveau Débutant :**
- Assistant d'étude avec quiz
- Organisateur de planning
- Traducteur avec détection de langue

**Niveau Intermédiaire :**
- Assistant de recherche qui résume des articles
- Système multi-agents pour présentations
- Agent de recommandation de films/livres

**Niveau Avancé :**
- Agent de code avec débogage
- Système de gestion de projet
- Agent conversationnel avec mémoire

### Ressources recommandées :

**Documentation :**
- LangChain : https://python.langchain.com/
- Google Gemini : https://ai.google.dev/
- Tutoriels LangChain : https://python.langchain.com/docs/tutorials/

**Communautés :**
- Discord LangChain : https://discord.gg/langchain
- Reddit : r/LangChain
- Twitter : #LangChain #AIAgents

**Papers importants :**
- ReAct: Synergizing Reasoning and Acting in Language Models
- Reflexion: Language Agents with Verbal Reinforcement Learning
- AutoGPT: An Autonomous GPT-4 Experiment

## ❓ FAQ

### Q : Google Gemini est-il vraiment gratuit ?
**R :** Oui ! L'API Gemini 1.5 Flash a un quota gratuit généreux, parfait pour apprendre.

### Q : Puis-je utiliser un autre LLM ?
**R :** Oui ! Le code peut être adapté pour OpenAI (GPT), Anthropic (Claude), ou des modèles locaux avec Ollama.

### Q : Combien coûte l'exécution du workshop ?
**R :** Avec Gemini gratuit : 0€. Le workshop utilise moins de 1000 tokens par étudiant.

### Q : Que faire si j'ai des erreurs ?
**R :** Vérifiez :
1. Votre clé API est correcte
2. Les bibliothèques sont installées
3. Votre connexion Internet fonctionne

### Q : Puis-je adapter ce workshop ?
**R :** Oui ! Le contenu est libre d'utilisation pour l'éducation.

## 🤝 Contribution

Ce workshop est ouvert aux contributions ! N'hésitez pas à :
- Signaler des bugs
- Proposer des améliorations
- Ajouter de nouveaux exemples
- Traduire dans d'autres langues

## 📝 Licence

Ce projet est sous licence MIT - vous êtes libre de l'utiliser, le modifier et le distribuer.

## 👨‍🏫 Pour les Formateurs

### Conseils pédagogiques :

1. **Préparation** :
   - Testez le notebook avant le workshop
   - Préparez des clés API de secours
   - Ayez une solution de backup (slides PDF)

2. **Pendant le workshop** :
   - Encouragez l'expérimentation
   - Circulez pour aider individuellement
   - Valorisez les erreurs comme opportunités d'apprentissage

3. **Gestion du temps** :
   - Soyez flexible sur les exercices
   - Priorisez la compréhension sur la vitesse
   - Gardez 10 min pour les questions finales

4. **Engagement** :
   - Posez des questions ouvertes
   - Encouragez les discussions entre élèves
   - Demandez des exemples d'usage personnel

### Matériel complémentaire suggéré :
- Slides de présentation (optionnel)
- Exemples de projets finis
- Liste de ressources imprimée

## 📧 Contact et Support

Pour toute question ou support :
- Créez une issue sur GitHub
- Contactez l'équipe pédagogique
- Rejoignez la communauté Discord

---

**Créé avec ❤️ pour rendre l'IA accessible à tous**

*Dernière mise à jour : Janvier 2025*
*Version : 1.0*
*Modèle utilisé : Google Gemini 1.5 Flash*
