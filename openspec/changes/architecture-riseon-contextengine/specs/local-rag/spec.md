## ADDED Requirements

### Requirement: Local semantic memory 
The solution SHALL embed documents and perform similarity search purely on the CPU using local ONNX models.

#### Scenario: Embed domain instructions
- **WHEN** the server mounts existing domain skill files
- **THEN** it generates embeddings entirely on CPU using Microsoft.ML.OnnxRuntime and loads them into a VolatileMemoryStore.

### Requirement: Filter relevant context
The solution SHALL filter and prune extensive contexts using semantic similarity before output.

#### Scenario: Load specialization with target focus
- **WHEN** AI specifies a `target_focus` array
- **THEN** the system filters the memory store against the focus terms and returns only relevant pruned paragraphs.
