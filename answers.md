# Reflection Questions

## Q1: Difference Between IndexFlatL2 and IndexFlatIP

### IndexFlatL2

Uses Euclidean Distance (L2 Distance).

Formula:

distance = √Σ(xi − yi)²

Lower distance means higher similarity.

Use when actual vector distance is important.

### IndexFlatIP

Uses Inner Product.

Formula:

similarity = Σ(xi × yi)

Higher score means higher similarity.

When vectors are normalized, Inner Product becomes equivalent to Cosine Similarity.

Use when semantic similarity search is required.

---

## Q2: Why Normalize Embeddings?

Cosine similarity measures the angle between vectors rather than their magnitude.

Formula:

Cosine Similarity = A·B / (||A|| × ||B||)

By normalizing vectors to unit length:

||A|| = ||B|| = 1

The formula becomes:

Cosine Similarity = A·B

Normalization ensures that similarity depends only on semantic direction and not vector magnitude.

This improves retrieval quality in semantic search systems.

---

## Q3: What Does Approximate Mean in ANN Search?

ANN stands for Approximate Nearest Neighbour.

Instead of checking every vector in the database, FAISS uses optimized indexing structures to quickly locate vectors that are very close to the query.

Approximate means:

* Results may not always be the exact nearest neighbour.
* Search speed is dramatically faster.
* Memory usage is reduced.

Why acceptable?

For large-scale systems containing millions or billions of vectors, exact search becomes computationally expensive.

A small trade-off in accuracy is acceptable because users typically receive highly relevant results while search remains extremely fast.

This is why ANN is widely used in production Retrieval-Augmented Generation (RAG) systems.
