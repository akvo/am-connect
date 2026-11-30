# **Data Service Documents as a Knowledge Base for Akvo RAG**

# **1\. Purpose and Scope**

This section designs the "Chat with your data" feature: a chatbot on the Platform that
answers questions from documents held in the Data Service (CKAN). It fills the section
"Access to RAG Knowledge Base (ChatBOT)" of the [main LLD](low-level-design.md). It is a
first draft for review.

The one hard rule: **a user gets answers only from documents that CKAN would let them
read.** Unauthorised content must not be retrieved, must not reach the LLM, and must not
appear in an answer or a citation.

**In scope:** ingestion, access representation, synchronisation, user scope, retrieval
filtering, API contracts, credentials, and the changes needed in the Platform, CKAN and
Akvo RAG.

**Out of scope:** chatbot UI, widgets, frontend code, deployment and presentation.

**Sources reviewed** (code, not only docs):

| Repository | Parts reviewed |
| :---- | :---- |
| `am-connect` | `backend/app/`, `frontend/src/auth.ts`, `frontend/src/lib/api.ts`, `ckan/ckanext-amconnect/`, `keycloak/realm-amconnect.json`, `docker-compose.yml`, ADR 0001 and 0002 |
| `akvo-rag` | `backend/app/api/api_v1/apps.py`, `jobs.py`, `app/services/chat_job_service.py`, `scoping_agent.py`, `query_answering_workflow.py`, `app/tasks/`, `mcp_clients/` |
| `vector-knowledge-base-mcp-server` | the knowledge base server that Akvo RAG calls (`main/app/`), reviewed because it stores the documents and runs the vector search |

Labels used below: **Exists** means it is in the code today. **Proposed** means this
design adds it.

# **2\. Current State**

## **AMConnect: who may read what in CKAN (exists)**

| Item | Behaviour | Where |
| :---- | :---- | :---- |
| Dataset visibility | CKAN's own `private` flag on the dataset. A public, active dataset is readable by everyone, including anonymous visitors. A private one is readable by members of its organisation and by sysadmins. | CKAN core |
| Country organisations | One organisation per Member State, named by its code (`id`, `vn`, ...), created at CKAN start. | `cli.py` `seed-countries` |
| Membership | Set from Keycloak roles at **each CKAN login**: `super-admin` becomes sysadmin, `asec` becomes editor of every country organisation, `aocp-<country>` editor of its own. Other organisations are not touched. | `keycloak.py` `_sync_access` |
| Who gets a CKAN account | Only `super-admin`, `asec` and `aocp-<country>` holders. AMVest users and visitors get none, so they see public datasets only. | `keycloak.py` `_has_access` |
| `access_level` field | A dataset extra with values `public-view`, `public-download`, `restricted`, `internal`. **Metadata only; CKAN does not enforce it.** | `plugin.py` `DATASET_FIELDS` |
| Documents | Resources. An uploaded file has `url_type = upload` and lives in CKAN storage. CKAN checks dataset access before it serves the download. | CKAN core |
| API facade | `/api/amconnect/...` runs CKAN actions as the current user, so CKAN's access rules apply. | `api.py` |
| Change hooks | None. Nothing tells other services that a dataset changed. | |

## **AMConnect: Platform authentication (exists)**

* Keycloak issues the tokens. The Platform backend checks each request's access token
  (signature, issuer, `azp = platform`) in `current_user`, and reads realm roles with
  `roles_of` (`backend/app/access.py`).
* The frontend keeps the access token in its session and refreshes it when it expires.
  The realm does not set token lifetimes, so Keycloak's default applies (access token
  5 minutes). Role changes and disabled accounts therefore take effect within about 5
  minutes on the Platform.
* Every backend endpoint needs a signed-in user. There is no endpoint for anonymous
  visitors yet.
* The Platform backend does not call CKAN today.

## **Akvo RAG (exists)**

Akvo RAG has two parts: the **Akvo RAG backend** (chat workflow, LLM calls, "apps") and
the **Knowledge Base server** (`vector-knowledge-base-mcp-server`: documents, chunks,
Chroma vector store, MinIO file store).

| Capability | Behaviour | Where |
| :---- | :---- | :---- |
| App registration | `POST /api/apps/register` creates an app, its first (default) knowledge base and a bearer access token. **No authentication.** | `apps.py` |
| Knowledge base (KB) management | An app can create, list, update and delete its own KBs (`/api/apps/knowledge-bases`). | `apps.py` |
| Upload | `POST /api/apps/jobs` with `{"job": "upload", "knowledge_base_id": N}` and files. Accepts `.pdf`, `.docx`, `.md`, `.txt`. The callback fires when the KB server has **queued** the file, not when it is indexed. | `jobs.py`, `upload_task.py` |
| Document list and delete | `GET /api/apps/documents?kb_id=&search=`, `DELETE /api/apps/documents?kb_id=&doc_id=`. | `apps.py` |
| Chat | `POST /api/apps/jobs` with `{"job": "chat", "chats": [...], "knowledge_base_ids": [...]}`. The KB ids are limited to the app's own KBs. With no ids, the app's default KB is used. The answer is sent to the app's `chat_callback_url`. No streaming. | `jobs.py`, `chat_job_service.py` |
| Chat history | Not stored. The caller sends the whole conversation in `chats` each time. | `chat_job_service.py` |
| Answer format | `{"answer": "...", "citations": [{"document", "chunk", "page"}]}`. `document` is the file name. Citations are dropped when the answer has no `[citation:n]` marker. | `chat_job_service.py` |
| Tool and KB choice | An LLM "scoping agent" picks the MCP server, tool and tool input, **including `knowledge_base_ids`**. The app's KB ids are only a hint in the prompt. The result is checked against the tool's JSON schema, not against the allowed ids. | `scoping_agent.py` |
| Result cache | None in code. (`agent_docs/architecture.md` describes a Redis answer cache; it is not implemented.) | |

## **Knowledge Base server (exists)**

| Capability | Behaviour |
| :---- | :---- |
| Isolation unit | The KB. Each KB is one Chroma collection `kb_<id>`. |
| Search | MCP tool `query_knowledge_base(query, knowledge_base_ids, top_k)`. Searches each listed KB and merges by score. |
| Document metadata | File name, size, hash, KB id. **No caller metadata, no external id, no access fields.** |
| Query filter | **None.** No metadata filter, no document subset. |
| Update | **No replace.** Re-uploading a changed file with the same name fails. |
| Delete | Database rows go at once; Chroma chunks and the stored file are removed later by a Celery task. |
| Authentication | One API key type. **Any valid key can read, write and delete every KB.** |
| File store | MinIO bucket with an **anonymous public-read policy**, set at every start. Object paths are guessable (`kb_<id>/<file name>`). |

## **Gaps**

1. Nothing links a CKAN resource to a KB document, and nothing carries access rules
   into Akvo RAG.
2. Nothing tells Akvo RAG when a dataset is created, changed, made private or deleted.
3. Retrieval can be limited only by KB, not by document or metadata.
4. The scoping agent may choose KB ids other than the ones the caller allowed.
5. Stored files are publicly readable from MinIO.
6. The Platform has no anonymous endpoint and no chat endpoint.

# **3\. Recommended Architecture**

## **Summary**

* **One KB per access scope.** A `public` KB holds documents of public datasets. One KB
  per country organisation holds the documents of that organisation's private datasets.
  Access then reduces to "which KB ids may this user search", which Akvo RAG already
  supports.
* **The Platform backend is the only caller of Akvo RAG.** It decides the user's KB ids
  from the user's token on every question. The browser never sends KB ids.
* **CKAN is the source of document access.** A sync worker in the Platform backend reads
  CKAN and places each document in the KB of its access scope. CKAN notifies the
  Platform on changes; a periodic full check catches anything missed.
* **Defence in depth.** Akvo RAG is changed to enforce the allowed KB ids. The Platform
  checks every citation against current access before returning an answer.

```mermaid
flowchart LR
  U[User or visitor] --> FE[Platform frontend]
  FE -->|question + Keycloak token, optional| BE[Platform backend]
  BE -->|chat job + allowed KB ids| RAG[Akvo RAG backend]
  RAG -->|query_knowledge_base| KBS[Knowledge Base server]
  RAG -->|answer callback| BE
  CKAN[CKAN Data Service] -->|dataset changed| BE
  BE -->|read datasets and files, sync user token| CKAN
  BE -->|upload / delete documents| RAG
  KC[Keycloak] -. roles in token .-> BE
```

## **Component responsibilities**

| Component | Responsibility | Status |
| :---- | :---- | :---- |
| CKAN + `ckanext-amconnect` | Holds datasets, resources and the `private` flag. Sends a change notice with only the dataset id. | Exists; notice proposed |
| Platform backend: KB sync | Reads CKAN, decides each document's access scope, uploads to and deletes from Akvo RAG, keeps the mapping table. | Proposed |
| Platform backend: chat API | Works out the user's access scope, sends chat jobs, receives answers, checks citations, stores the conversation. | Proposed |
| Akvo RAG backend | Runs the chat workflow over the KB ids it is given, and only those. | Exists; enforcement proposed |
| Knowledge Base server | Stores and searches chunks per KB. | Exists; hardening proposed |
| Keycloak | Issues tokens with realm roles. | Exists, unchanged |

## **Alternatives considered**

| Option | How it works | Verdict |
| :---- | :---- | :---- |
| **A. One KB per access scope** (recommended) | Public KB plus one private KB per country organisation. User searches the KBs of their scope. | Uses existing KB isolation and Akvo RAG's `knowledge_base_ids`. The vector search never sees other scopes. A visibility change means re-uploading the document into another KB (re-embedding); at the expected volume this is cheap. About 12 KBs. |
| B. One KB with access metadata on chunks | Store `scope` on every chunk, filter in the vector search. | Cleaner for many scopes (for example per-user sharing) and visibility changes without re-embedding. Needs new features in the KB server: metadata at upload, a filter in the query tool, a metadata update endpoint. The filter would be built by Akvo RAG's scoping LLM unless also enforced. More change, more risk. Revisit if scopes grow beyond organisations. |
| C. Filter after retrieval | Search everything, drop unauthorised chunks before the LLM. | Rejected. Unauthorised text leaves the store and passes through Akvo RAG; top-k results can be filled by documents the user cannot see, which degrades answers and is easy to get wrong. |
| D. Ask CKAN per question | For each retrieved document, call `package_show` as the user. | Rejected as the main control: adds a CKAN round trip per chunk and still retrieves the text first. Kept in a light form as the citation check (section 7). |
| E. User scope from CKAN membership tables | Ask CKAN which organisations the user belongs to. | Rejected. CKAN updates membership only at the user's CKAN login, and users who never opened CKAN have no CKAN account. Roles in the current token are fresher (section 5). |

# **4\. Documents and Access Representation**

## **Which documents are indexed (proposed)**

A CKAN resource is indexed when all of these hold:

| Rule | Reason |
| :---- | :---- |
| Dataset `state = active` and not a harvest source (`dataset_type != harvest`) | Drafts and deleted datasets are not readable. |
| Resource `url_type = upload` | The file is held by CKAN, so CKAN's access rules cover it. Links to outside sites are skipped (see Open Questions). |
| Format is PDF, DOCX, Markdown or plain text, and the file is under the size limit (proposed 50 MB) | The formats Akvo RAG accepts. |
| Public dataset, **or** private dataset owned by a country organisation | Private datasets in other organisations are skipped (fail closed, see below). |
| Not a public dataset whose `access_level` is `restricted` or `internal` | The label and the flag disagree. Skip and log it until an editor fixes it (fail closed). |

**Why private datasets outside country organisations are skipped:** in CKAN, their
readers are hand-made members or sysadmins. The Platform cannot see hand-made
memberships from the token. Skipping them keeps the chatbot from showing them to the
wrong people. Today the only such organisation is the demo `amconnect` organisation.

## **Access scope**

Each indexed document has exactly one **access scope**:

| CKAN state | Access scope | KB |
| :---- | :---- | :---- |
| `private = false` | `public` | `amconnect-public` |
| `private = true`, `owner_org = <country code>` | `org:<country code>` | `amconnect-org-<country code>` |

The scope is decided from CKAN at every sync, never stored as truth anywhere else.

## **Mapping table (proposed, Platform database)**

`kb_document`, one row per indexed CKAN resource:

| Column | Meaning |
| :---- | :---- |
| `ckan_resource_id` (key) | CKAN resource id |
| `ckan_dataset_id`, `owner_org` | For change handling and logs |
| `scope` | `public` or `org:<code>` |
| `rag_kb_id`, `rag_document_id` | Where the document is in Akvo RAG |
| `rag_file_name` | `<resource id>-<first 8 of sha256>.<ext>`: unique per version, and lets a citation be traced back to the resource |
| `content_sha256`, `ckan_last_modified` | Change detection |
| `status` | `uploading`, `indexed`, `removing`, `failed` |
| `error`, `synced_at` | Operations |

`kb_scope`: `scope` → `rag_kb_id`, filled once when the KBs are created.

`kb_sync_request`: dataset ids waiting to be synced, written by the CKAN notice.

The file name holds a content hash, so a changed file is a new document. This avoids the
KB server's failing same-name replace.

# **5\. User Access Scope**

The Platform backend computes the scope on **every question**, from the Keycloak access
token it already verifies. It uses the same rule as CKAN's `_countries` in
`ckanext-amconnect`, so the chatbot grants exactly what the user's next CKAN login would
grant:

| Token roles | Access scopes |
| :---- | :---- |
| no token (anonymous visitor) | `public` |
| any signed-in user without the roles below (for example `amvest-user`) | `public` |
| `aocp-<country>` (one or more) | `public`, `org:<country>` for each |
| `asec` | `public`, every `org:<country>` |
| `super-admin` | `public`, every `org:<country>` |

Then: KB ids = `kb_scope` rows for those scopes.

**Proposed:** move the "roles to country organisations" rule into one function in
`backend/app/access.py`, next to `COUNTRIES`, with a test that it matches
`ckanext-amconnect`'s rule. The two `COUNTRIES` lists already must be kept in step (ADR
0001).

**Why the token and not CKAN:** CKAN's memberships are themselves copied from these roles,
but only at CKAN login. Reading the token means a revoked role stops chatbot access at
the next token refresh (about 5 minutes), sooner than in CKAN itself.

# **6\. Synchronisation**

## **Triggers (proposed)**

1. **Change notice from CKAN.** A small plugin in `ckanext-amconnect` implements
   `IPackageController` (after dataset create, update, delete) and `IResourceController`
   (after resource create, update, delete). It sends `POST /internal/kb-sync/datasets/<id>`
   to the Platform backend with a 2-second timeout. The body has the dataset id only, no
   content. A failed notice is logged and left to the full check. Making a dataset
   private, moving it to another organisation, or deleting it all go through these hooks.
2. **Full check.** Every 5 minutes (configurable) the sync worker lists all eligible
   datasets from CKAN and compares them with `kb_document`. Fixes anything a notice
   missed: lost notices, failed uploads, purged datasets.
3. **Orphan check.** Daily, the worker lists each AMConnect KB's documents in Akvo RAG
   and deletes any that `kb_document` does not know.

## **Sync worker (proposed)**

A new compose service `kb-sync` runs from the backend image (for example
`python -m app.kb_sync`). It loops: take pending `kb_sync_request` rows, and run the full
check when due. No new queue is needed; the database table is the queue.

For one dataset, the worker:

1. Reads the dataset with `package_show` as the CKAN sync user (section 8). Not found or
   deleted: every resource of the dataset goes to **remove**.
2. Works out each resource's eligibility and scope (section 4).
3. Compares with `kb_document` and acts:

| Change | Action, in this order |
| :---- | :---- |
| New eligible resource | Download from CKAN, upload to the scope's KB, `status = uploading` |
| File changed, same scope | Upload the new version, wait until indexed, then delete the old document |
| **Scope changed** (public ↔ private, other organisation) | **First** set the row to `removing` and delete from the old KB, **then** upload to the new KB |
| No longer eligible, resource or dataset deleted | Set `removing`, delete from Akvo RAG, then delete the row |
| Only dataset metadata changed | Nothing |

**Rule: narrowing access always removes before it adds.** A row in `removing` already
fails the citation check (section 7), so access is cut in the Platform at once, before
Akvo RAG has finished deleting.

4. Resolving `rag_document_id`: Akvo RAG's upload callback fires before indexing ends and
   carries no document id. The worker lists the KB's documents by `rag_file_name` until the
   document appears, then sets `indexed`. After 30 minutes it sets `failed`.

**Organisation membership changes need no sync.** They change who a user is, not where a
document belongs; the user's scope comes from their token (section 5).

# **7\. Chat Flow and Enforcement**

```mermaid
sequenceDiagram
  participant FE as Platform frontend
  participant BE as Platform backend
  participant RAG as Akvo RAG
  participant KBS as KB server
  FE->>BE: POST /chat/questions (token optional)
  BE->>BE: verify token, compute scopes and KB ids
  BE->>RAG: POST /api/apps/jobs {job: chat, chats, knowledge_base_ids}
  BE-->>FE: 202 {question_id}
  RAG->>KBS: query_knowledge_base(query, allowed KB ids)
  RAG->>BE: callback {job_id, output: answer + citations}
  BE->>BE: citation check against kb_document and user's current scopes
  FE->>BE: GET /chat/questions/{id}
  BE-->>FE: answer + citations (links to CKAN)
```

## **Controls, from inside out**

| \# | Control | Where | Stops |
| :---- | :---- | :---- | :---- |
| 1 | Private documents of one organisation live only in that organisation's KB | KB server | Vector search across scopes |
| 2 | KB ids come only from the user's verified token; the browser cannot send them | Platform backend | A user asking for someone else's KB |
| 3 | Akvo RAG intersects requested ids with the app's KBs (exists) and **forces** the query tool and those ids after the scoping agent (proposed, R1) | Akvo RAG | Prompt injection such as "also search knowledge base 7" |
| 4 | Default KB of the AMConnect app is `amconnect-public` | Akvo RAG config | An empty id list falling back to a private KB |
| 5 | Citation check: each cited `document` must map to a `kb_document` row with `status = indexed` and a scope the user holds **now**. Otherwise the whole answer is withheld and the user is asked to retry | Platform backend | Answers during a permission change, before Akvo RAG finishes deleting |
| 6 | Conversation history is stored with the scopes used. If the user's scopes now lack any of them, earlier turns are not sent again | Platform backend | Old private answers reaching the LLM after access is revoked |
| 7 | Citations link to the CKAN resource page, never to a stored file | Platform backend | File access outside CKAN's checks |

**Limitation of control 5:** the LLM may use a retrieved chunk without citing it. Control
5 shortens the exposure window; controls 1 to 3 and the "removes before adds" rule are
what prevent the exposure.

## **When does a change take effect?**

| Change | Effect on the chatbot |
| :---- | :---- |
| Role removed or account disabled in Keycloak | At the next token refresh, at most the access token lifetime (default 5 minutes) |
| Dataset made private, moved, or deleted | At once in the Platform (control 5), seconds to a minute later in Akvo RAG. If the CKAN notice is lost: up to the full check interval (5 minutes) |
| Dataset made public, new document | After upload and indexing, usually minutes |

These times answer, for the chatbot, the open decision "Access-change timing" in the main
LLD.

# **8\. API Contracts and Credentials**

## **Platform backend endpoints for the chatbot (proposed)**

| Endpoint | Auth | Request | Response |
| :---- | :---- | :---- | :---- |
| `POST /chat/questions` | Bearer Keycloak access token, **optional** | `{"question": "...", "conversation_id": "<uuid>"?}`; question up to 2,000 characters | `202 {"question_id": "<uuid>", "conversation_id": "<uuid>"}` |
| `GET /chat/questions/{question_id}` | Same as the question: same user, or for anonymous the unguessable ids | none | `{"status": "pending" \| "completed" \| "failed", "answer": "...", "citations": [{"dataset_id", "resource_id", "title", "page", "url"}]}` |
| `DELETE /chat/conversations/{conversation_id}` | Owner | none | `204` |

* A new `optional_user` dependency returns the verified claims, or none when no
  `Authorization` header is sent. An invalid or expired token is still `401`; it never
  falls back to anonymous.
* Anonymous questions are rate-limited per IP address (proposed 20 per hour), because each
  one costs LLM tokens.
* Conversations of anonymous visitors expire after 24 hours.
* The response never includes KB ids, chunk text from other scopes, or Akvo RAG ids.

## **Internal endpoints (proposed)**

| Endpoint | Caller | Auth | Body |
| :---- | :---- | :---- | :---- |
| `POST /internal/kb-sync/datasets/{dataset_id}` | CKAN | Header `X-AMConnect-Secret: <KB_SYNC_NOTIFY_SECRET>` | none; `202` |
| `POST /internal/rag/callback/chat` | Akvo RAG | Header with the app's callback token (needs R2) | Akvo RAG callback: `{"job_id", "status", "output": {"answer", "citations"}, "error", "callback_params"}` |
| `POST /internal/rag/callback/upload` | Akvo RAG | Same | Same shape; output is the upload result |

The reverse proxy must not expose `/internal/*` to the internet.

## **Calls to Akvo RAG (exist)**

All with `Authorization: Bearer <RAG_APP_TOKEN>`.

| Purpose | Call |
| :---- | :---- |
| One-time setup | `POST /api/apps/register` with `app_name: amconnect`; creates the default KB, used as `amconnect-public`. Then `POST /api/apps/knowledge-bases` once per country organisation (`amconnect-org-<code>`, `is_default: false`) |
| Upload | `POST /api/apps/jobs`, multipart: `payload = {"job": "upload", "knowledge_base_id": N, "callback_params": {"resource_id": "..."}}`, `files = <rag_file_name>` |
| Find document id | `GET /api/apps/documents?kb_id=N&search=<rag_file_name>` |
| Delete | `DELETE /api/apps/documents?kb_id=N&doc_id=M` |
| Chat | `POST /api/apps/jobs`, multipart: `payload = {"job": "chat", "chats": [{"role": "user" \| "assistant", "content": "..."}], "knowledge_base_ids": [..], "callback_params": {"question_id": "..."}, "trace_id": "<question_id>"}`. No `callback_url` and no `prompt`; the AMConnect prompt is set once as the app's `default_chat_prompt` |

## **Calls to CKAN (exist)**

All with `Authorization: <CKAN_SYNC_TOKEN>`, from the backend over the internal network.

| Purpose | Call |
| :---- | :---- |
| Full check | `package_search` with `include_private=true`, `fq=-dataset_type:harvest`, paged, fields `id`, `private`, `owner_org`, `state`, `access_level`, `metadata_modified`, `resources` |
| One dataset | `package_show?id=<id>` |
| File | The resource `url` (CKAN download route) |

## **Credentials**

| Credential | Held by | Used for | Notes |
| :---- | :---- | :---- | :---- |
| Keycloak access token | Frontend session (exists) | Chatbot → Platform backend | Unchanged |
| `CKAN_SYNC_TOKEN` | Platform backend, `kb-sync` | Read datasets and files | API token of a new CKAN user `rag-sync`, **`member` (read-only) of every country organisation**, not sysadmin. Created by `ckan amconnect seed-countries`. Excluded from the role sync, which only touches users who log in through Keycloak |
| `KB_SYNC_NOTIFY_SECRET` | CKAN and Platform backend | CKAN change notice | Random, from `.env` |
| `RAG_APP_TOKEN` | Platform backend | All calls to Akvo RAG | From app registration; rotate with `POST /api/apps/rotate` |
| `RAG_CALLBACK_TOKEN` | Akvo RAG and Platform backend | Callbacks to the Platform | Set at registration (`callback_token`); sent only after R2 |
| KB server API key | Akvo RAG only (exists) | Akvo RAG → KB server | The Platform never holds it |

# **9\. Required Changes**

## **Platform backend (proposed)**

| \# | Change |
| :---- | :---- |
| P1 | Tables `kb_scope`, `kb_document`, `kb_sync_request`, `chat_conversation`, `chat_question` (Alembic migration) |
| P2 | `optional_user` dependency and the chat endpoints in section 8 |
| P3 | Scope function in `access.py` and its consistency test |
| P4 | Clients for CKAN and Akvo RAG (`httpx`, as `keycloak.py` does) |
| P5 | `kb-sync` service: notice handling, full check, orphan check |
| P6 | Callback endpoints and citation check |
| P7 | Settings: `CKAN_INTERNAL_URL`, `CKAN_SYNC_TOKEN`, `KB_SYNC_NOTIFY_SECRET`, `RAG_URL`, `RAG_APP_TOKEN`, `RAG_CALLBACK_TOKEN`, `PLATFORM_INTERNAL_URL` |

## **CKAN / `ckanext-amconnect` (proposed)**

| \# | Change |
| :---- | :---- |
| C1 | Change-notice plugin (`IPackageController`, `IResourceController`), config `ckanext.amconnect.kb_sync.notify_url` and secret. Disabled when the URL is not set |
| C2 | `seed-countries` also creates the `rag-sync` user, adds it as `member` of every country organisation, and prints or stores its API token |

No change to CKAN's access rules or to the Keycloak login sync.

## **Keycloak**

None.

## **Akvo RAG backend**

| \# | Priority | Change | Reason |
| :---- | :---- | :---- | :---- |
| R1 | **Must** | For app chat jobs, after the scoping agent, force `tool_name = query_knowledge_base` on the KB server and set `knowledge_base_ids` to the validated list, whatever the LLM returned | Today the LLM chooses the ids; a crafted question can widen the search to any KB on the server (`scoping_agent.py`) |
| R2 | **Must** | Send the app's `callback_token` in a header on every callback | Today callbacks carry no credential, so the Platform cannot tell a real answer from a forged one |
| R3 | **Must** | Ignore `callback_url` in the job payload, or allow only the app's registered domain | Today any caller can redirect the answer, with private content, to any URL |
| R4 | Should | Protect `POST /api/apps/register` (admin key or network rule) | Anyone who reaches it can register an app |
| R5 | Should | `GET /api/apps/jobs/{id}` checks the job belongs to the app; `GET /api/apps/knowledge-bases` intersects caller `kb_ids` with the app's KBs | Reading other apps' job status and KB list |
| R6 | Should | Do not log the full prompt, query and state at INFO level; set a retention period for `jobs.input_data` and `jobs.output` | Private content in logs and in the jobs table |

## **Knowledge Base server**

| \# | Priority | Change | Reason |
| :---- | :---- | :---- | :---- |
| M1 | **Must** | Remove the public-read bucket policy; make the bucket private; serve files only through authenticated, signed URLs or not at all | Today every stored file, private CKAN documents included, is readable by anyone who reaches MinIO |
| M2 | **Must** | Do not publish MinIO, Chroma, Postgres, RabbitMQ and Flower ports; replace default passwords | These bypass every API check |
| M3 | **Must** | Run a dedicated Akvo RAG + KB server deployment for AMConnect, or add KB ownership per API key | Any API key can read every KB, so another tenant's key could read AMConnect's private KBs |
| M4 | Should | Delete Chroma chunks synchronously in document delete (or report when done) | Shortens the window after a document is removed |

R1 to R3 and M1 to M3 must be done **before any private document is ingested**. Public
documents alone can go live without them, but R1 still matters if other apps share the
deployment.

# **10\. Security Considerations**

| Risk | Mitigation |
| :---- | :---- |
| Prompt injection widens the search | Separate KBs per scope; R1 forces the ids; ids come from the token |
| Visibility narrowed after ingestion | Change notice, "removes before adds", citation check, 5-minute full check |
| Role revoked after a conversation started | Scope computed per question; history not reused when scopes shrink |
| Stored files read directly | M1, M2; citations link to CKAN |
| Forged answer callback | R2; callback accepted only for a `chat_question` in `pending` state with a matching `job_id` |
| Forged sync notice | Shared secret; the notice carries only an id, and the worker reads the truth from CKAN |
| Over-privileged sync account | `rag-sync` is read-only `member`, not sysadmin |
| Anonymous abuse and cost | Rate limit, question length limit |
| Third parties | The LLM and embedding providers receive chunks of private documents. Akvo RAG operators can read all indexed text. Both need partner approval (Open Questions) |

# **11\. Assumptions**

1. CKAN's `private` flag and `owner_org` fully describe who may read a dataset. Dataset
   collaborators (`ckan.auth.allow_dataset_collaborators`) are off, as CKAN's default.
2. Anonymous visitors may use the chatbot on public documents. If not, `optional_user`
   becomes the normal `current_user` and nothing else changes.
3. Chatbot documents are files uploaded to CKAN. Harvested datasets usually link to
   outside files and are not indexed.
4. `public-view` and `public-download` datasets are both indexed: quoting short passages
   is treated like viewing.
5. Document volume is in the hundreds to low thousands, so the full check every 5 minutes
   and re-embedding on visibility change are cheap.
6. AMConnect gets its own Akvo RAG deployment (M3).
7. Answers arrive by callback within about 30 seconds; no streaming in the first version.

# **12\. Open Questions**

| Question | Affects |
| :---- | :---- |
| Should anonymous visitors use the chatbot? | P2, rate limits |
| What do `public-view` and `public-download` mean for quoting document text? Should `restricted` and `internal` imply private? | Section 4 rules |
| Should private datasets outside country organisations be included, and who should read them? | Section 4 |
| Should ASEC users get answers from every country's private documents? (open in the main LLD) | Section 5 table |
| Are sending private document text to an external LLM and embedding provider, and hosting it in Akvo RAG, acceptable? Is a self-hosted model needed? | Deployment, M3 |
| Should linked (non-uploaded) resources and dataset descriptions be indexed? | Section 4 |
| Is a 5-minute delay acceptable for role revocation and missed notices? | Section 7 timings |
| Is answer streaming needed? Akvo RAG's app API has only callbacks today. | Chat API, Akvo RAG |
| Expected number and size of documents, and scanned PDFs (the KB server has no OCR)? | Size limit, sync timing |

# **13\. Implementation Tasks**

| \# | Task | Deliverable | Effort |
| ----- | :---- | :---- | :---- |
| 1 | Akvo RAG security fixes | R1, R2, R3 (Akvo RAG repository) | 1–1.5 days |
| 2 | KB server hardening and AMConnect deployment | M1, M2, M3 | 1–1.5 days |
| 3 | CKAN change notice and sync user | C1, C2 | 1 day |
| 4 | Platform data model and clients | P1, P4, P7 | 1 day |
| 5 | Sync worker | P5, with tests for "removes before adds" | 2–3 days |
| 6 | Chat API and enforcement | P2, P3, P6 | 2 days |
| 7 | End-to-end check | Script like `scripts/e2e-issue-*.sh`: public, private per country, visibility change, role revocation, anonymous | 1 day |
|  | **Total estimated effort** |  | **9–11 days** |

Tasks 1 to 3 can run in parallel. Public documents can go live after tasks 3 to 6; private
documents only after tasks 1 and 2.
