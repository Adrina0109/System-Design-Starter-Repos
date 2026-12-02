
## Retrieval-Model Decisions

### Decision 1: Embedding Storage
Spec said: Each incident's text must be divided into chunks, and every chunk must have its own 1,536-dimension embedding.

Schema decided: The embedding is stored in the `incident_chunks` table using `vector(1536) NOT NULL`.

Reason: The pgvector type supports vector similarity searches. Each chunk can be compared independently to find the most relevant part of a previous incident.

### Decision 2: ON DELETE Behaviour
Spec said: Every chunk must reference an existing incident and must not remain after its parent incident is deleted.

Schema decided: `incident_id BIGINT NOT NULL REFERENCES incidents(id) ON DELETE CASCADE`.

Reason: When an incident is deleted, all its related chunks are automatically deleted. This prevents orphaned retrieval data.

### Decision 3: Filter Metadata and Denormalisation
Spec said: Retrieval must support relational filtering using team and severity.

Schema decided: The `incident_chunks` table stores `team_id BIGINT NOT NULL` and `severity TEXT NOT NULL`.

Reason: These values are stored directly in each chunk so retrieval can filter by team and severity without joining the incidents table for every search. The values must be kept consistent with the authoritative incident record.

## Rejected Shape

### Shape: Single Embedding Column on Incidents
What it was: Adding one `embedding TEXT` column directly to the `incidents` table.

Why rejected: An incident description can contain multiple paragraphs and different topics. It needs to be split into smaller chunks, with a separate embedding for each chunk.

What would break: One embedding for the entire incident loses chunk-level retrieval granularity. The system cannot independently identify and rank the most relevant paragraph or passage. This can cause relevant resolutions to be missed during similarity search.
