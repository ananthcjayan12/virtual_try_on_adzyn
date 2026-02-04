# Project "FabricLens": Complete Virtual Try-On & Stylist Blueprint

This document provides the full project specification for **FabricLens**, a virtual try-on system designed for a fabric business. It incorporates the **"Hybrid Wardrobe"** logic (mixing user clothes with inventory) and the **"Face Shield"** architecture (identity preservation).

---

## 1. Executive Summary

**FabricLens** is an AI-powered styling platform where users upload photos of themselves and their wardrobe. An AI Agent orchestrator ("The Stylist") suggests outfits by mixing the user's existing clothes with the business's fabric inventory. A secondary AI Agent ("The Tailor") visualizes these outfits on the user's photo using generative AI, while a "Face Shield" mechanism guarantees the user's facial identity remains 100% authentic.

**Key Technologies:**

* **Reasoning:** Gemini 3 Flash (Stylist Agent)
* **Visuals:** Nano Banana / `gemini-2.5-flash-image` (Tailor Agent)
* **Search:** Vector Database with dual-source embeddings (Inventory Brain)
* **Storage:** Redis (session) + PostgreSQL (persistent) + Pinecone (vectors) + S3/GCS (images)

---

## 2. Technical Flowcharts

### A. User Journey Flowchart (User Experience)

This flow illustrates how the user interacts with the app, highlighting the "Hybrid" suggestion logic.

```mermaid
graph TD
    classDef user fill:#000,stroke:#fff,color:#fff,stroke-width:2px;
    classDef system fill:#000,stroke:#fff,color:#fff,stroke-width:2px;
    classDef output fill:#000,stroke:#fff,color:#fff,stroke-width:2px;

    subgraph Onboarding
        A(["User Logs In"]):::user
        B(["Upload Body Photo"]):::user
        C(["Upload Wardrobe Items"]):::user
    end

    subgraph Interaction
        D(["Chat with Stylist: 'I need a look for a party'"]):::user
        E(["AI Analyzes Request & Inventory"]):::system
    end

    subgraph Proposal_Logic
        F{"AI Suggestion Engine"}:::system
        F -->|Priority 1: User's Own| G(["Suggestion: Your Shirt + Your Pants"]):::output
        F -->|Priority 2: Hybrid Mix| H(["Suggestion: Your Shirt + <b>Warehouse Skirt</b>"]):::output
    end

    subgraph Visualization
        I(["User Selects Hybrid Option"]):::user
        J(["AI Generates Try-On Image"]):::system
        K(["View Final Look"]):::output
    end

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    H --> I
    I --> J
    J --> K

```

### B. Complete Technical Pipeline (System Architecture)

This detailed diagram shows the backend logic, model usage, and the **Face Shield** protection mechanism.

```mermaid
graph TD
    subgraph "1. Ingestion Layer"
        A["User Photo"] --> B["Face Detection + Mask Gen"]
        C["User Wardrobe"] --> D["Analyze + Embed + Store"]
        E["Warehouse Items"] --> F["Analyze + Embed + Store"]
    end
    
    subgraph "2. Stylist Agent"
        G["User Request"] --> H{"Parse Intent"}
        H --> I["Search User Wardrobe"]
        H --> J["Search Warehouse"]
        I --> K["Rank & Prioritize"]
        J --> K
        K --> L["Create Outfit Recipe"]
    end
    
    subgraph "3. Tailor Agent"
        L --> M["Generate Prompt"]
        M --> N["Mask-Guided Inpainting"]
        B --> N
        A --> N
    end
    
    subgraph "4. Face Shield"
        N --> O{"Verify Face Similarity"}
        O -->|≥ 0.85| P["Return Image"]
        O -->|< 0.85| Q["Pixel Fallback"]
        Q --> R["Gaussian Edge Blend"]
        R --> P
    end
    
    subgraph "5. Error Recovery"
        N -->|Fail| S["Retry with Backoff"]
        S -->|Max Retries| T["Notify User"]
        S --> N
    end
```

### C. Agent State Machine

```mermaid
stateDiagram-v2
    [*] --> IDLE
    
    IDLE --> ANALYZING: User sends request
    ANALYZING --> SEARCHING: Request parsed
    SEARCHING --> DECIDING: Items retrieved
    DECIDING --> GENERATING: Outfit recipe created
    GENERATING --> SHIELDING: Image generated
    SHIELDING --> COMPLETE: Face verified
    
    SEARCHING --> ERROR: No items found
    GENERATING --> ERROR: Generation failed
    SHIELDING --> GENERATING: Face mismatch (retry)
    
    ERROR --> IDLE: User notified
    COMPLETE --> IDLE: Result delivered
```

---

## 3. Agent Tool Definitions

### Stylist Agent Tools

| Tool Name              | Description                       | Input                                           | Output            |
| ---------------------- | --------------------------------- | ----------------------------------------------- | ----------------- |
| `search_user_wardrobe` | Search user's uploaded clothes    | `{query: string, category?: string}`            | `WardrobeItem[]`  |
| `search_inventory`     | Vector search warehouse fabrics   | `{query: string, top_k: int, threshold: float}` | `InventoryItem[]` |
| `get_user_profile`     | Retrieve user preferences/history | `{user_id: string}`                             | `UserProfile`     |
| `create_outfit_recipe` | Combine items into outfit         | `{items: Item[], occasion: string}`             | `OutfitRecipe`    |

### Tailor Agent Tools

| Tool Name              | Description               | Input                                                | Output           |
| ---------------------- | ------------------------- | ---------------------------------------------------- | ---------------- |
| `generate_tryon_image` | Create virtual try-on     | `{user_photo: url, outfit: OutfitRecipe, mask: url}` | `GeneratedImage` |
| `apply_face_shield`    | Fallback face restoration | `{generated: url, original: url, bbox: number[]}`    | `FinalImage`     |

---

## 4. Storage Architecture

```mermaid
graph TB
    subgraph "Ephemeral - Redis"
        A["Session State"]
        B["Conversation History"]
        C["Generated Image Cache - 24h TTL"]
    end
    
    subgraph "Persistent - PostgreSQL"
        D["User Profiles"]
        E["User Wardrobe Items"]
        F["Saved Outfits"]
    end
    
    subgraph "Vector DB - Pinecone"
        G["Warehouse Inventory Embeddings"]
        H["User Wardrobe Embeddings"]
    end
    
    subgraph "Object Storage - S3/GCS"
        I["User Photos"]
        J["Wardrobe Images"]
        K["Generated Try-Ons"]
    end
```

---

## 5. Detailed Step-by-Step Implementation Plan

### Phase 1: Ingestion & Analysis (The "Eyes")

**Goal:** Convert raw images into structured data the AI can understand.

1. **Warehouse Ingestion (One-time/Batch):**
   * **Input:** Fabric images from your inventory.
   * **Action:** Use **Gemini 3 Flash** to describe the fabric (color, texture, pattern).
   * **Embedding:** Use `text-embedding-004` to create a vector from the description.
   * **Storage:** Save vector + image URL in **Pinecone** with `source: "warehouse"`.

2. **User Wardrobe Ingestion (Real-time, Persistent):**
   * **Input:** User uploads photos of their own clothes.
   * **Action:** Use **Gemini 3 Flash** to analyze and tag items (e.g., "White linen shirt", "Blue denim jeans").
   * **Embedding:** Use `text-embedding-004` to create a vector (same model as warehouse for cross-search).
   * **Storage:** Save metadata in **PostgreSQL** + vector in **Pinecone** with `source: "user_wardrobe", user_id: "<id>"`.

3. **Face Detection & Mask Generation (Real-time):**
   * **Input:** User's body photo.
   * **Action:** Use **Gemini 3 Flash** to detect the bounding box of the user's face `[ymin, xmin, ymax, xmax]`.
   * **Mask Creation:** Generate binary mask where face region = 0 (protected), body = 1 (editable).
   * **Output:** Save coordinates + mask for generation step.

### Phase 2: The Stylist Agent (The "Brain")

**Goal:** Decide *what* to wear based on the user's request and available items.

1. **Input:** User query (e.g., "I need an outfit for a beach wedding").
2. **Logic (Gemini 3 Flash with Function Calling):**
   * **Step 1:** Call `search_user_wardrobe(query)` → Check if user owns suitable items.
   * **Step 2:** Call `search_inventory(query)` → Find complementary warehouse items.
   * **Step 3:** Call `create_outfit_recipe(items, occasion)` → Combine with priority ranking:
     - User's own items ranked first
     - Warehouse items as complements

### Phase 3: The Tailor Agent (The "Hands")

**Goal:** Visually create the outfit using generative AI with identity protection.

1. **Model:** `gemini-2.5-flash-image` (Nano Banana).
2. **Prompt Strategy:** Use **Mask-Guided Inpainting**.

   ```
   Edit this image. Replace ONLY the clothing on the body with [outfit description].
   CRITICAL: Do NOT modify the face, hair, skin tone, or facial expression.
   The face region is protected by the provided mask.
   Match the lighting and shadows of the original photo.
   ```

3. **Input:** Pass User Photo, Face Mask, and selected clothing images.

### Phase 4: Face Shield (The "Safety Net")

**Goal:** Guarantee identity preservation with multi-layer protection.

```mermaid
graph LR
    A["Generated Image"] --> B{"Face Similarity Check"}
    B -->|≥ 0.85| C["Accept - Return Image"]
    B -->|< 0.85| D["Pixel Fallback"]
    D --> E["Extract Original Face"]
    E --> F["Gaussian Edge Blend"]
    F --> G["Composite onto Generated"]
    G --> C
```

1. **Primary Protection:** Mask-guided generation keeps face untouched.
2. **Verification:** Compare generated face to original using embedding similarity.
3. **Fallback (if similarity < 0.85):**
   * Extract original face using saved bounding box
   * Apply Gaussian blur to edges (5px feather)
   * Composite onto generated image
4. **Result:** Perfect virtual try-on with zero risk of identity loss.

---

## 6. Error Handling & Recovery

### Error Matrix

| Error Type          | Detection                 | Action                        | User Message                                                  |
| ------------------- | ------------------------- | ----------------------------- | ------------------------------------------------------------- |
| Safety Filter       | `error.code === 'SAFETY'` | Retry with softer prompt (3x) | "Let me try a different approach..."                          |
| No Inventory Match  | `results.length === 0`    | Expand search threshold       | "I couldn't find an exact match. Here are similar options..." |
| Face Detection Fail | `bbox === null`           | Request new photo             | "Could you upload a clearer photo of yourself?"               |
| Generation Timeout  | `timeout > 30s`           | Retry with smaller image      | "This is taking longer than expected. Trying again..."        |
| Face Mismatch       | `similarity < 0.85`       | Apply Face Shield fallback    | *(silent fallback, no user notification)*                     |

### Retry Strategy

```python
MAX_RETRIES = 3
RETRY_DELAYS = [1, 2, 4]  # Exponential backoff (seconds)

async def generate_with_retry(params):
    for attempt in range(MAX_RETRIES):
        try:
            result = await generate_tryon(params)
            if validate_face_similarity(result) >= 0.85:
                return result
            return apply_face_shield(result, params.original)
        except SafetyFilterError:
            params.prompt = soften_prompt(params.prompt)
        except TimeoutError:
            params.image_size = reduce_size(params.image_size)
        await asyncio.sleep(RETRY_DELAYS[attempt])
    raise GenerationFailedError("Max retries exceeded")
```

---

## 7. Vector Search Strategy

### Hybrid Search (User Wardrobe + Warehouse)

```python
EMBEDDING_MODEL = "text-embedding-004"

async def find_matching_items(query: str, user_id: str):
    query_vector = await embed(query, model=EMBEDDING_MODEL)
    
    # Search both sources
    results = await vector_db.query(
        vector=query_vector,
        top_k=10,
        filter={
            "$or": [
                {"source": "warehouse"},
                {"source": "user_wardrobe", "user_id": user_id}
            ]
        },
        threshold=0.75
    )
    
    # Prioritize user's own items
    return sorted(results, key=lambda x: (
        0 if x.metadata.source == "user_wardrobe" else 1,
        -x.score
    ))
```

---

## 8. State Payload Schema

```typescript
interface AgentState {
  phase: 'IDLE' | 'ANALYZING' | 'SEARCHING' | 'DECIDING' | 'GENERATING' | 'SHIELDING' | 'ERROR' | 'COMPLETE';
  user_id: string;
  session_id: string;
  
  // Accumulated context
  user_request?: string;
  parsed_intent?: {occasion: string, style: string, constraints: string[]};
  wardrobe_matches?: WardrobeItem[];
  inventory_matches?: InventoryItem[];
  outfit_recipe?: OutfitRecipe;
  generated_image?: string;
  final_image?: string;
  
  // Retry tracking
  retry_count: number;
  max_retries: 3;
  error?: {code: string, message: string, recoverable: boolean};
}
```

---

## 9. Summary

| Component            | Technology                        | Purpose                          |
| -------------------- | --------------------------------- | -------------------------------- |
| **Stylist Agent**    | Gemini 3 Flash + Function Calling | Reasoning & outfit selection     |
| **Tailor Agent**     | Gemini 2.5 Flash Image            | Mask-guided try-on generation    |
| **Face Shield**      | OpenCV + Embedding Similarity     | Identity verification & fallback |
| **Vector Search**    | Pinecone + text-embedding-004     | Dual-source semantic search      |
| **Session Store**    | Redis (30min TTL)                 | Conversation & state management  |
| **Persistent Store** | PostgreSQL                        | User profiles & wardrobe         |
| **Image Store**      | S3/GCS                            | Photos & generated images        |