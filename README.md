# Activité Pratique N°5 — Agentic AI : LangChain, LangGraph, MCP

Ce dépôt contient les quatre parties du travail demandé :

| Partie | Contenu | Fichiers |
|---|---|---|
| **A — LangChain** | agent simple, mémoire, tools, DuckDuckGo / Tavily / PythonREPLTool, middlewares (dynamic_model, dynamic_prompt, tool error handling, guardrails, Human In The Loop), chatbot RAG agentique | `partie_A_langchain/` |
| **B — LangGraph** | bases de LangGraph (state, nodes, edges, reducers, branches, boucles, parallélisme, mémoire, HITL, streaming) + chatbot **Agentic RAG** (LangGraph Studio + Streamlit) | `partie_B_langgraph/` |
| **C — MCP** | serveur MCP avec 2 tools (streamable-http), test avec MCP Inspector, agent LangGraph client MCP, agent n8n client MCP | `partie_C_mcp/` |
| **D — Synthèse** | SAV multi-agents : orchestrateur LangGraph, agent documentaire (tool MCP distant `rag_multimodal`, RAG multimodal), agent garantie (tool local `consulter_garantie`, registre en lecture seule) | `partie_D_synthese/` |

```
AI_Activité N°5/
├── common/                      # configuration LLM / embeddings + RAG partagé
│   ├── llm.py                   # get_llm(), get_embeddings() (Ollama par défaut, OpenAI possible)
│   └── rag.py                   # index FAISS du support de cours (PDF)
├── data/pdfs/                   # corpus du chatbot RAG (PDF à placer ici, non versionné)
├── partie_A_langchain/
│   ├── agent_langchain.ipynb    # notebook exécuté (avec les sorties)
│   └── chatbot_rag_agentique.py # chatbot RAG agentique en console
├── partie_B_langgraph/
│   ├── langgraph_bases_et_agentic_rag.ipynb
│   ├── langgraph.json           # configuration LangGraph Studio
│   └── agentic_rag/
│       ├── graph.py             # graphe Agentic RAG
│       └── app_streamlit.py     # interface web
├── partie_C_mcp/
│   ├── mcp_server.py            # serveur MCP (get_employee_infos, web_search)
│   ├── agent_mcp_client.py      # agent LangGraph client MCP (streamable-http)
│   └── n8n/agent_n8n_mcp.json   # workflow n8n à importer (+ README)
└── partie_D_synthese/
    ├── data/                    # manuels, figures, photo client, registre SQLite
    ├── rag_multimodal.py        # agent RAG multimodal (vision + passages + figures)
    ├── mcp_server_rag.py        # serveur MCP qui publie rag_multimodal
    ├── garantie.py              # tool local consulter_garantie (lecture seule)
    ├── orchestrateur.py         # graphe LangGraph orchestrateur
    ├── demo_sav.ipynb           # démonstration exécutée
    ├── test_exemples.py         # exécute et vérifie les 2 exemples de l'énoncé
    └── langgraph.json
```

## Installation

```bash
python -m venv .venv
.venv\Scripts\activate          # Windows
pip install -r requirements.txt
copy .env.example .env          # puis adapter
```

### Corpus du chatbot RAG (parties A et B)

Le support du cours n'est pas versionné. Copier
`Support détaillé Agentic AI et MCP - Pr. YOUSSFI.pdf` dans **`data/pdfs/`** avant de lancer
les notebooks des parties A et B, `chatbot_rag_agentique.py`, LangGraph Studio ou l'interface Streamlit.
(La partie D n'en a pas besoin : ses manuels, figures et registre sont dans `partie_D_synthese/data/`.)

### Modèle utilisé

Par défaut tout tourne **en local et gratuitement** avec **Ollama** et le modèle `qwen3.5:4b`
(qui gère les tools **et** la vision, nécessaire pour la photo de la partie D) :

```bash
ollama pull qwen3.5:4b
```

Pour utiliser OpenAI comme dans le cours : `LLM_PROVIDER=openai` et `OPENAI_API_KEY=...` dans `.env`
(`OPENAI_MODEL=gpt-4o-mini`, embeddings `EMBEDDINGS_PROVIDER=openai`).
Les embeddings sont par défaut calculés en local (`sentence-transformers/all-MiniLM-L6-v2`).
La recherche Tavily nécessite `TAVILY_API_KEY` (sinon l'exemple est ignoré, DuckDuckGo fonctionne sans clé).

---

## A — LangChain

Ouvrir `partie_A_langchain/agent_langchain.ipynb`.

> **Tavily** : dans le notebook livré, la cellule Tavily affiche « TAVILY_API_KEY absente du .env : exemple
> Tavily ignoré » parce que le notebook a été exécuté **sans clé** Tavily. Tavily a ensuite été testé
> **en dehors du notebook**, avec le même code et une clé dans `.env` : l'appel direct de `TavilySearch`
> renvoie 5 résultats, et l'agent appelle bien le tool `tavily_search` pour répondre à
> « Quel temps fait-il aujourd'hui à Casablanca ? ». Pour voir la sortie dans le notebook, ajouter
> `TAVILY_API_KEY` dans `.env` et réexécuter le notebook.

Chatbot RAG agentique en console :

```bash
python partie_A_langchain/chatbot_rag_agentique.py
```

## B — LangGraph

- Bases + Agentic RAG : `partie_B_langgraph/langgraph_bases_et_agentic_rag.ipynb`
- **LangGraph Studio** :
  ```bash
  cd partie_B_langgraph
  langgraph dev
  ```
  puis ouvrir `https://smith.langchain.com/studio/?baseUrl=http://127.0.0.1:2024` (graphe `agentic_rag`).
- **Interface Streamlit** :
  ```bash
  streamlit run partie_B_langgraph/agentic_rag/app_streamlit.py
  ```

Graphe Agentic RAG : `generate_query_or_respond` → (tool call ?) → `retrieve` → `grade_documents`
→ `generate_answer` ou `rewrite_question` (boucle, 2 reformulations max).

## C — MCP

```bash
# 1. serveur MCP (streamable-http) -> http://localhost:24000/mcp
python partie_C_mcp/mcp_server.py

# 2. test avec l'inspecteur MCP (UI web) : Transport "Streamable HTTP", URL http://localhost:24000/mcp
npx @modelcontextprotocol/inspector
#    ou en ligne de commande :
npx @modelcontextprotocol/inspector --cli http://localhost:24000/mcp --transport http --method tools/list
npx @modelcontextprotocol/inspector --cli http://localhost:24000/mcp --transport http --method tools/call --tool-name get_employee_infos --tool-arg name=Hassan

# 3. agent LangGraph client MCP (create_agent + StateGraph écrit à la main)
python partie_C_mcp/agent_mcp_client.py "Quel est le poste et le salaire de Hassan ?"

# 4. agent n8n : voir partie_C_mcp/n8n/README.md (importer agent_n8n_mcp.json)
```

Tests réalisés :

- **MCP Inspector** (`@modelcontextprotocol/inspector` v2.18.0, mode CLI, transport `http`) : `tools/list`
  renvoie les 2 tools ; `get_employee_infos(Hassan)` et `web_search` répondent sans erreur.
- **Agent n8n** (n8n 2.50.7, Ollama `qwen3.5:4b`) : la question sur le salaire de Mohamed appelle
  `get_employee_infos('Mohamed')` et donne la bonne réponse ; la mémoire fonctionne.
  La question sur le **protocole A2A** appelle bien le tool `web_search`, mais **la réponse du petit modèle
  est hors sujet** (il a retenu un résultat de recherche sans rapport) : c'est une limite du modèle 4B,
  pas du workflow ni du serveur MCP.
- Dans n8n, l'URL du MCP Client doit être `http://127.0.0.1:24000/mcp` et non `localhost`
  (voir `partie_C_mcp/n8n/README.md`).

## D — Synthèse : SAV multi-agents

```bash
python partie_D_synthese/data/generer_donnees.py   # (re)génère figures, photo, registre
python partie_D_synthese/mcp_server_rag.py         # serveur MCP rag_multimodal -> :24001
python partie_D_synthese/test_exemples.py          # exécute les 2 exemples de l'énoncé
```

```
START → orchestrateur ──documentation──▶ agent_documentaire ──(tool MCP rag_multimodal)──┐
             ▲   │                                                                          │
             │   └──────garantie────────▶ agent_garantie ──(tool local consulter_garantie)──┤
             └──────────────────── rend la main ◀──────────────────────────────────────────┘
        orchestrateur ──(réponse finale disponible)──▶ END
```

Résultat de `test_exemples.py` :

| Exemple | Catégorie | Agent | Tools appelés |
|---|---|---|---|
| 1 — « Mon imprimante PX-200 affiche un voyant clignotant… » + `img_px200_01` | documentation ✅ | agent_documentaire ✅ | `rag_multimodal` (MCP) → vision + `rechercher_passages` + `rechercher_figures` |
| 2 — « …encore sous garantie ? … PX200-0042 » | garantie ✅ | agent_garantie ✅ | `consulter_garantie` |

LangGraph Studio pour l'orchestrateur : `cd partie_D_synthese && langgraph dev`
(entrée : `{"question": "...", "image_ref": "img_px200_01"}`).
