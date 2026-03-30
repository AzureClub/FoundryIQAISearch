# Azure AI Search — Agentic Retrieval (Knowledge Agents)

Demo pokazujące pełny cykl pracy z **Knowledge Agents** w Azure AI Search (API `2025-08-01-preview`) z uwierzytelnianiem przez **Managed Identity** do Azure AI Foundry.

## Co zawiera repozytorium

Plik [`FoundryIQAISearch.http`](FoundryIQAISearch.http) — zestaw wywołań REST API do uruchomienia w VS Code z rozszerzeniem [REST Client](https://marketplace.visualstudio.com/items?itemName=humao.rest-client).

### Sekcje

| # | Opis | Metoda |
|---|------|--------|
| 1 | Przeglądanie knowledge sources, indeksów i agentów | `GET` |
| 2 | Tworzenie agenta w trybie **extractiveData** (surowe dane z indeksu) | `PUT` |
| 3 | Zapytanie grounding z kontekstem systemowym (assistant prompt) | `POST` |
| 4 | Przełączenie agenta na tryb **answerSynthesis** (odpowiedzi generowane przez LLM) | `PUT` |
| 5 | Proste zapytanie użytkownika | `POST` |

## Tryby pracy agenta

- **extractiveData** — zwraca surowe fragmenty dokumentów z indeksu bez przetwarzania przez LLM. Przydatne do grounding i weryfikacji źródeł.
- **answerSynthesis** — LLM generuje odpowiedź w języku naturalnym na podstawie wyszukanych dokumentów.

## Managed Identity

Połączenie z Azure OpenAI / AI Foundry odbywa się przez **Managed Identity** usługi AI Search — w payloadach nie ma kluczy API do modeli. AI Search uwierzytelnia się swoją tożsamością zarządzaną bezpośrednio do endpointu Foundry project.

## Wymagania

- **Azure AI Search** z włączonym System-Assigned Managed Identity
- **Azure AI Foundry project** z wdrożonym modelem (np. `gpt-4o`)
- **Knowledge source** utworzony w search service (np. Azure Blob Storage)
- Rola RBAC:
  - `Cognitive Services OpenAI User` — nadana MI search service'u na zasobie AI Services / Foundry project

## Konfiguracja

Przed użyciem uzupełnij zmienne na górze pliku `.http`:

```
@search-url=https://<your-search-service>.search.windows.net
@api-key=<your-search-api-key>
@aiservices-endpoint=https://<your-ai-foundry>.services.ai.azure.com/api/projects/<your-project>
@agent-name=<your-agent-name>
@index-name=<your-index-name>
```

## Użycie

1. Otwórz `FoundryIQAISearch.http` w VS Code
2. Uzupełnij zmienne konfiguracyjne
3. Klikaj **Send Request** nad każdym wywołaniem REST
