#  Chatbot Personnalisé avec N8N - Projet d'Apprentissage
##  À Propos du Projet
Ce projet documente ma découverte et mon expérimentation avec **N8N.io** pour créer un chatbot intelligent.Ce mini-projet m'a permis d'explorer les capacités des workflows conversationnels et l'intégration des LLMs (Large Language Models).
##  Objectifs
- **Phase 1** : Créer un chatbot simple sans RAG 
- **Phase 2** : Intégrer le RAG pour des réponses contextuelles (en cours)
- Apprendre N8N et les workflows d'automatisation
- Comprendre l'architecture des agents IA conversationnels
##  Stack Technique
- **N8N.io** - Plateforme d'automatisation workflow
- **Groq** - Provider LLM (Llama 3.1 8B-instant)
- **Chat Trigger** - Interface conversationnelle
- **Simple Memory** - Gestion de la mémoire de conversation
##  Architecture du Workflow
### Phase 1 : Chatbot Sans RAG ( Complété)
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
## Prompts Système Testés
### Prompt 1 : Assistant Support 
<img width="456" height="285" alt="Capture d&#39;écran 2025-11-27 130413" src="https://github.com/user-attachments/assets/b0571f63-911d-4927-8b7b-dba7651c329c" />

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


##  Captures d'Écran

### 1. Configuration Initiale
<img width="1912" height="964" alt="Capture d&#39;écran 2025-11-27 094959" src="https://github.com/user-attachments/assets/360b7e34-081a-43ae-a1b1-a360b3ddd175" />

*Interface d'accueil de N8N avec l'option "Try an AI workflow"*
### 3. Création du Workflow
![Empty Workflow](screenshots/empty-workflow.png)
*Canvas vide avec options "Add first step" ou "Build with AI"*
### 4. Configuration Chat Trigger
<img width="1919" height="916" alt="Capture d&#39;écran 2025-11-27 100926" src="https://github.com/user-attachments/assets/c31d6b45-8156-45cb-82d9-eea42d836cab" />

*Paramètres du trigger avec webhook URL et message initial*

### 5. Sélection des Nodes
![Node Selection](screenshots/node-selection.png)
*Liste des nodes disponibles : AI Agent, OpenAI, Chat Memory Manager, etc.*

### 6. Configuration AI Agent
<img width="1919" height="932" alt="Capture d&#39;écran 2025-11-27 102535" src="https://github.com/user-attachments/assets/82c1aee2-7d99-41df-9141-7e22003d4558" />

*Configuration de l'AI Agent avec prompt système*

### 7. Configuration Groq
<img width="1918" height="923" alt="Capture d&#39;écran 2025-11-27 102744" src="https://github.com/user-attachments/assets/9473c586-0a55-413f-a348-78a4811c53be" />

*Configuration des credentials Groq avec API Key*
<img width="1336" height="722" alt="Capture d&#39;écran 2025-11-27 102933" src="https://github.com/user-attachments/assets/dae13ce9-1a59-4448-a1dc-0a7ce70a1afe" />

*Génération de la clé API sur console.groq.com*
<img width="1904" height="977" alt="Capture d&#39;écran 2025-11-27 103112" 0src="https://github.com/user-attachments/assets/0cae6192-c221-4464-a92d-5825d25945b4" />

<img width="1898" height="914" alt="Capture d&#39;écran 2025-11-27 103659" src="https://github.com/user-attachments/assets/35daaf1d-4790-4c3a-b117-024d3e241e70" />

*Sélection du modèle Llama-3.1-8b-instant*

<img width="1358" height="736" alt="Capture d&#39;écran 2025-11-27 103345" src="https://github.com/user-attachments/assets/9538ee77-928c-492b-a096-da4a9d5d63d2" />
*Confirmation : "Connection tested successfully"*

### 8. Configuration Memory
<img width="1917" height="972" alt="Capture d&#39;écran 2025-11-27 105148" src="https://github.com/user-attachments/assets/3c236e40-470a-4baa-bcd4-b43c327917af" />

*Options de mémoire disponibles : Simple Memory, MongoDB, PostgreSQL, etc.*

### 9. Workflow Complet
<img width="851" height="574" alt="Capture d&#39;écran 2025-11-27 103934" src="https://github.com/user-attachments/assets/7fe3e5d9-a28c-40e0-a720-045a0a7b57d0" />

*Vue d'ensemble du workflow avec tous les nodes connectés*

### 10. Tests et Résultats
<img width="526" height="592" alt="Capture d&#39;écran 2025-11-27 131601" src="https://github.com/user-attachments/assets/7e68229c-b7aa-486c-8a3b-12c249774b05" />

*Test : "quel est le projet fikrbalance?" - Réponse contextuelle personnalisée*

<img width="521" height="342" alt="Capture d&#39;écran 2025-11-27 131631" src="https://github.com/user-attachments/assets/7b46d45c-b637-4826-9883-2c546c6ab7d2" />

*Test : "quel est mon statut?" - Le bot comprend le contexte de l'utilisateur*

<img width="536" height="522" alt="Capture d&#39;écran 2025-11-27 131705" src="https://github.com/user-attachments/assets/f57216b9-3d33-4fa7-841b-b012c4cf084f" />
*Test : "je cherche un emploi/stage PFE" - Conseils basés sur le profil*

<img width="549" height="404" alt="Capture d&#39;écran 2025-11-27 131732" src="https://github.com/user-attachments/assets/5bc6d392-ae45-45d3-bf3a-44aedcc5f621" />
*Test de limite : "quelle est ma couleur préférée?" - Le bot respecte les contraintes*

### 11. Workflow Activé
<img width="594" height="278" alt="Capture d&#39;écran 2025-11-27 130656" src="https://github.com/user-attachments/assets/82ac2f60-a548-4004-86d9-1909658e7ab9" />

*Notification de workflow activé avec compteur d'exécutions*

##  Réalisations Phase 1

-  Installation et configuration de N8N.io
-  Création du workflow conversationnel de base
- Intégration réussie de Groq (Llama 3.1 8Binstant)
- Configuration de la mémoire conversationnelle
-  Tests de différents prompts système
-  Validation du comportement avec contraintes
-  Interface de chat fonctionnelle et accessible

##  Phase 2 : Intégration RAG (En cours)

### Objectif
Enrichir le chatbot avec la capacité de récupérer des informations depuis des documents (PDF, base de connaissances) pour des réponses plus contextuelles et précises.

### Planification
- [ ] Configuration d'un vector store
- [ ] Intégration d'embeddings
- [ ] Upload de documents de référence
- [ ] Tests de récupération d'information
- [ ] Optimisation de la pertinence

##  Leçons Apprises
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

##  Installation et Utilisation
voila le workflow que j'ai fait pour l'indexation,mais il manque encore de configuration à faire 
<img width="1830" height="805" alt="Capture d&#39;écran 2025-11-27 151152" src="https://github.com/user-attachments/assets/7836899b-244c-46c4-afe3-2770430321fe" />


### Configuration Groq
1. Créer un compte sur [console.groq.com](https://console.groq.com)
2. Générer une API Key
3. Dans N8N : Credentials → Groq → Ajouter API Key
4. Tester la connexion

##  Ressources Utilisées

- [Documentation N8N](https://docs.n8n.io/)
- [Groq Documentation](https://console.groq.com/docs)
- [Guide : Créer un prompt système efficace](https://docs.n8n.io/guides/)
- Tutoriels YouTube sur N8N AI Agents

##  Contexte du projet
Ce mini-projet a été réalisé dans le cadre de développer mes compétences et se familiariser avec n8n.io

##  Auteur

**Amira Trabelsi**  
Étudiante en 3ème année Licence ingénierie des réseaux et systèmes informatiques  - Onstitut Supérieur d'Informatique  
Recherche de stage PFE en Intelligence Artificielle ,virtualisation et  Cloud

##  Licence

Projet éducatif à but d'apprentissage.

---

*Documentation réalisée le 27 novembre 2025*  
*Projet : Chatbot Personnalisé avec N8N - Phase 1 complétée ✅*
