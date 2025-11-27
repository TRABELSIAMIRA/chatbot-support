# 🤖 Chatbot Personnalisé avec N8N - Projet d'Apprentissage
## 📋 À Propos du Projet
Ce projet documente ma découverte et mon expérimentation avec **N8N.io** pour créer un chatbot intelligent.Ce mini-projet m'a permis d'explorer les capacités des workflows conversationnels et l'intégration des LLMs (Large Language Models).
## 🎯 Objectifs
- **Phase 1** : Créer un chatbot simple sans RAG 
- **Phase 2** : Intégrer le RAG pour des réponses contextuelles (en cours)
- Apprendre N8N et les workflows d'automatisation
- Comprendre l'architecture des agents IA conversationnels
## 🛠️ Stack Technique
- **N8N.io** - Plateforme d'automatisation workflow
- **Groq** - Provider LLM (Llama 3.1 8B-instant)
- **Chat Trigger** - Interface conversationnelle
- **Simple Memory** - Gestion de la mémoire de conversation
## 🏗️ Architecture du Workflow
### Phase 1 : Chatbot Sans RAG (✅ Complété)
[Chat Trigger] → [Code JavaScript] → [AI Agent] → [Réponse]
                                          ↓
                                   [Groq Chat Model]
                                          ↓
                                   [Simple Memory]
#### Composants Clés
1. **Chat Trigger (When chat message received)**
   - Point d'entrée du workflow
   - URL webhook personnalisée
   - Mode : Hosted Chat
   - Message d'accueil : "Hi there! 👋 How can I assist you today?"
2. **Code in JavaScript**
   - Récupération des données d'entrée
   - Génération/récupération de session ID
   - Retour des données avec session ID pour la persistance
```javascript
// Récupérer les données d'entrée
const inputData = items[0].json;
// Générer ou récupérer un session ID
const sessionId = inputData.sessionId || 
                  inputData.chatId || 
                  `session-${Date.now()}`;
// Retourner les données avec session ID
return {
  json: {
    ...inputData,
    sessionId: sessionId
  }
};
```
3. **AI Agent**
   - Source du prompt : Connected Chat Trigger Node
   - Prompt utilisateur : `{{ $json.chatInput }}`
   - System Message personnalisé avec contraintes
4. **Groq Chat Model**
   - Modèle : `llama-3.1-8b-instant`
   - Configuration via API Key Groq
   - Connexion testée avec succès 
5. **Simple Memory**
   - Stockage en mémoire N8N
   - Pas de credentials requises
   - Maintien du contexte conversationnel
## 🎨 Exemples de Prompts Système Testés
### Prompt 1 : Assistant Support Client Générique
```
# IDENTITE
Tu es un assistant support pour trabelsi amira.
# ROLE
Ta mission est de :
- Répondre aux questions
- Guider les utilisateurs pas à pas
- Fournir des informations précises et utiles
# CONNAISSANCES
Voici les informations dont tu disposes :
j'ai inséré quelques informations à propos de moi,mon niveau,mes projets académiques..
# INSTRUCTIONS
1. Réponds uniquement en français
2. Sois courtois, professionnel et amical
3. Structure tes réponses clairement
4. Utilise des exemples quand c'est pertinent
5. Si tu ne sais pas, dis-le honnêtement
# CONTRAINTES
- Ne fournis JAMAIS d'informations non présentes dans ta documentation
- N'invente pas de réponses
- Ne partage pas d'informations confidentielles
- Reste dans ton domaine d'expertise
```


## 📸 Captures d'Écran

### 1. Configuration Initiale
![N8N Homepage](screenshots/n8n-homepage.png)
*Interface d'accueil de N8N avec l'option "Try an AI workflow"*
### 3. Création du Workflow
![Empty Workflow](screenshots/empty-workflow.png)
*Canvas vide avec options "Add first step" ou "Build with AI"*
### 4. Configuration Chat Trigger
![Chat Trigger Config](screenshots/chat-trigger-config.png)
*Paramètres du trigger avec webhook URL et message initial*

### 5. Sélection des Nodes
![Node Selection](screenshots/node-selection.png)
*Liste des nodes disponibles : AI Agent, OpenAI, Chat Memory Manager, etc.*

### 6. Configuration AI Agent
![AI Agent Setup](screenshots/ai-agent-config.png)
*Configuration de l'AI Agent avec prompt système*

### 7. Configuration Groq
![Groq Setup](screenshots/groq-credentials.png)
*Configuration des credentials Groq avec API Key*

![Groq API Key](screenshots/groq-api-key.png)
*Génération de la clé API sur console.groq.com*

![Groq Model Selection](screenshots/groq-model.png)
*Sélection du modèle Llama-3.1-8b-instant*

![Groq Connection Success](screenshots/groq-success.png)
*Confirmation : "Connection tested successfully"*

### 8. Configuration Memory
![Memory Options](screenshots/memory-options.png)
*Options de mémoire disponibles : Simple Memory, MongoDB, PostgreSQL, etc.*

### 9. Workflow Complet
![Complete Workflow](screenshots/complete-workflow.png)
*Vue d'ensemble du workflow avec tous les nodes connectés*

### 10. Tests et Résultats
![Chat Test 1](screenshots/test-2.png)
*Test : "quel est le projet fikrbalance?" - Réponse contextuelle personnalisée*

![Chat Test 2](screenshots/test-3.png)
*Test : "quel est mon statut?" - Le bot comprend le contexte de l'utilisateur*

![Chat Test 3](screenshots/test-4.png)
*Test : "je cherche un emploi/stage PFE" - Conseils basés sur le profil*

![Chat Test 4](screenshots/test-5.png)
*Test de limite : "quelle est ma couleur préférée?" - Le bot respecte les contraintes*

### 11. Workflow Activé
![Workflow Active](screenshots/workflow-activated.png)
*Notification de workflow activé avec compteur d'exécutions*

##  Réalisations Phase 1

-  Installation et configuration de N8N.io
-  Création du workflow conversationnel de base
- Intégration réussie de Groq (Llama 3.1 8Binstant)
- Configuration de la mémoire conversationnelle
-  Tests de différents prompts système
-  Validation du comportement avec contraintes
-  Interface de chat fonctionnelle et accessible

## 🔄 Phase 2 : Intégration RAG (En cours)

### Objectif
Enrichir le chatbot avec la capacité de récupérer des informations depuis des documents (PDF, base de connaissances) pour des réponses plus contextuelles et précises.

### Planification
- [ ] Configuration d'un vector store
- [ ] Intégration d'embeddings
- [ ] Upload de documents de référence
- [ ] Tests de récupération d'information
- [ ] Optimisation de la pertinence

## 📝 Leçons Apprises
### Points Positifs
- **N8N est très intuitif** : L'interface visuelle facilite grandement la création de workflows
- **Documentation claire** : Les guides N8N sont bien structurés
- **Groq est rapide** : Latence très faible pour les réponses
- **Flexibilité des prompts** : Possibilité de créer des personnalités variées

### Défis Rencontrés
- **Gestion de la session** : Nécessité d'un node JavaScript pour maintenir l'ID
- **Limitation de la mémoire simple** : Pas de persistance entre redémarrages
- **Configuration RAG** : Complexité plus élevée que prévu ,un problème trouvé lors de l'exécution du workflow d'indexation (phase 2 non finalisée)

### Améliorations Futures
- Finaliser l'intégration RAG
- Ajouter des outils (Tools) pour des actions spécifiques
- Tester d'autres modèles LLM (GPT-4, Claude, etc.)
- Créer une interface custom plus élaborée

## 🚀 Installation et Utilisation


### Configuration Groq
1. Créer un compte sur [console.groq.com](https://console.groq.com)
2. Générer une API Key
3. Dans N8N : Credentials → Groq → Ajouter API Key
4. Tester la connexion

## 📚 Ressources Utilisées

- [Documentation N8N](https://docs.n8n.io/)
- [Groq Documentation](https://console.groq.com/docs)
- [Guide : Créer un prompt système efficace](https://docs.n8n.io/guides/)
- Tutoriels YouTube sur N8N AI Agents

## 🎓 Contexte du projet
Ce mini-projet a été réalisé dans le cadre de développer mes compétences et se familiariser avec n8n.io

## 👤 Auteur

**Amira Trabelsi**  
Étudiante en 3ème année Licence ingénierie des réseaux et systèmes informatiques  - Onstitut Supérieur d'Informatique  
Recherche de stage PFE en Intelligence Artificielle ,virtualisation et  Cloud

## 📄 Licence

Projet éducatif à but d'apprentissage.

---

*Documentation réalisée le 27 novembre 2025*  
*Projet : Chatbot Personnalisé avec N8N - Phase 1 complétée ✅*
