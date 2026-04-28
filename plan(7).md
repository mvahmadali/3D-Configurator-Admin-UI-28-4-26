ke a # 3D Product Configurator — Comprehensive Implementation Plan

**Status:** Ready for Approval — 100% Aligned with Final Design V10 + Technical Architecture + All 9 Gaps Addressed

---

## Executive Summary

**Mission:** Build an enterprise-grade, fully deterministic 3D product configuration engine for defining modular, hierarchical, rule-driven 3D products with strict asset validation and dynamic material application.

**Scope:** Admin UI only (MVP); customer viewer is separate future project.

**Architecture:** npm monorepo with 4 packages:
- `packages/backend` — Express API, rule engine, GLB validation, report generation
- `packages/frontend` — React admin UI with 5-step workflow
- `packages/viewer` — Three.js 3D configurator (reused in admin preview + future embeds)
- `packages/shared` — TypeScript types (enforces determinism across all packages)

**Tech Stack:**
- Backend: Node.js + Express + PostgreSQL + pg + Zod + @gltf-transform/core + @gltf-transform/extensions
- Frontend: React 18 + Vite + React Router v6 + Axios
- Viewer: Three.js + Vite + vanilla JS
- Infra: Docker Compose (local), Shopify Admin CDN + token (production), in-memory caching (Phase 1)

**Critical Design Principles:**
1. **Deterministic:** DB defines truth; GLBs match DB; runtime follows DB strictly
2. **Hierarchical:** Parent owns anchor; child attaches; no duplication
3. **Strict Validation:** Upload-time GLB validation + artist report contract
4. **Modular:** Each package imports from `packages/shared/types.ts` — no drift
5. **Lazy Loading:** GLBs loaded on demand; textures reused; disposed when detached

---

## Part A — Technical Architecture Document (Aligned with Final Design V10)

### 1. System Overview

#### 1.1 High-Level Architecture

```
Admin UI (React)
    ↓
Backend API (Express)
    ↓
PostgreSQL DB ← Deterministic Truth
    ↓
Asset Storage (Shopify CDN)
    ↓
Viewer Runtime (Three.js) ← Resolves & Renders
```

#### 1.2 Core Components

1. **Admin System** — Step-based workflow for:
   - Product creation and metadata
   - Hierarchical primary choice tree definition
   - Finish choice and material setup
   - Rule definition (cross-choice dependencies)
   - Asset upload and validation
   - Preview (live configurator at end of workflow)

2. **Backend API** — Provides:
   - REST endpoints for CRUD operations
   - GLB validation pipeline (upload-time)
   - Rule evaluation engine (deterministic)
   - Artist report generation
   - In-memory caching (Phase 1) / Redis (Phase 2)

3. **PostgreSQL Database** — Stores (immutable source of truth):
   - Product definitions
   - Hierarchical choice/option structure
   - Finish choices and options
   - Rules (JSONB conditions/actions)
   - Model schema (anchors, material targets, root)
   - Asset metadata

4. **Asset Storage (Shopify CDN)** — Hosts:
   - Optimized GLB files (Draco-compressed)
   - Texture sets (basis/KTX2 compressed)
   - Metadata snapshots per asset
   - Versioned URLs

5. **Viewer Runtime** — Executes:
   - Hierarchical resolution (apply hierarchy rules)
   - Rule evaluation (deterministic IF→THEN)
   - Asset loading (lazy, cached, streamed)
   - GLB attachment (via anchor points)
   - Material application (per mesh target)

#### 1.3 Key Design Principles

1. **Deterministic System**
   - DB → single source of truth for structure
   - GLBs → match DB contracts exactly
   - Runtime → follows DB strictly, no inference

2. **Separation of Concerns**
   - Structure: stored in DB (relational)
   - Geometry: stored in GLB files (modular, layered)
   - Appearance: stored in textures (dynamic)
   - Behavior: stored in rules (JSONB)

3. **Hierarchical Composition**
   - Parent option owns its anchor node
   - Child option attaches to parent's anchor
   - Child GLB does NOT duplicate parent geometry
   - Hierarchy enforced at validation time


### 2. Data Modeling Strategy

#### 2.1 Relational vs JSONB (Hybrid)

**Relational Tables** — Used for:
- `products` — strict, few per product
- `primary_choices` — queryable hierarchy
- `primary_options` — strong referential integrity
- `finish_choices` / `finish_options` — material taxonomy
- `rules` — queryable by product_id, priority

**JSONB Columns** — Used for:
- `model_schema.schema` — anchors, material targets, root node (dynamic per product)
- `rules.conditions` / `rules.actions` — extensible rule DSL
- `assets.metadata` — version, compression info, dimensions
- `finish_options.textures` — { baseColor, normal, roughness, etc. }

**Rationale:** Relational ensures queryability & integrity; JSONB enables schema evolution without migrations.


### 3. PostgreSQL Schema (Complete)

#### 3.1 Products Table
```sql
CREATE TABLE products (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name TEXT NOT NULL,
  slug TEXT UNIQUE NOT NULL,
  description TEXT,
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW()
);
```

**Note:** No status field (products are active once created). MVP simplicity — publish/draft workflow deferred to Phase 2.

#### 3.2 Primary Choices Table (Hierarchical)
```sql
CREATE TABLE primary_choices (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  product_id UUID NOT NULL REFERENCES products(id) ON DELETE CASCADE,
  name TEXT NOT NULL,
  slug TEXT NOT NULL,
  parent_option_id UUID NULL REFERENCES primary_options(id),
  level INT NOT NULL,
  created_at TIMESTAMP DEFAULT NOW()
);
CREATE INDEX idx_primary_choices_product ON primary_choices(product_id);
CREATE INDEX idx_primary_choices_parent ON primary_choices(parent_option_id);
```

**Note:** `parent_option_id` creates hierarchy: child choice exists only when parent option is active.

#### 3.3 Primary Options Table (Geometry nodes)
```sql
CREATE TABLE primary_options (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  choice_id UUID NOT NULL REFERENCES primary_choices(id) ON DELETE CASCADE,
  name TEXT NOT NULL,
  slug TEXT NOT NULL,
  glb_asset_id UUID,
  created_at TIMESTAMP DEFAULT NOW()
);
```

#### 3.4 Finish Choices Table (Materials)
```sql
CREATE TABLE finish_choices (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  product_id UUID NOT NULL REFERENCES products(id) ON DELETE CASCADE,
  name TEXT NOT NULL,
  slug TEXT NOT NULL,
  created_at TIMESTAMP DEFAULT NOW()
);
```

**Slug:** Canonical name for finish choice (e.g., `fabric`, `color`). Used in rules, state, and API.

#### 3.5 Finish Options Table (Material variants)
```sql
CREATE TABLE finish_options (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  choice_id UUID NOT NULL REFERENCES finish_choices(id) ON DELETE CASCADE,
  name TEXT NOT NULL,
  slug TEXT NOT NULL,
  textures JSONB NOT NULL DEFAULT '{}',
  created_at TIMESTAMP DEFAULT NOW()
);
```

**Slug:** Canonical name for finish option (e.g., `cotton`, `silk`). Used in state, rules, and viewer.

**Textures JSONB Schema:**
```json
{
  "baseColor": "https://cdn.shopify.com/.../cotton_base.ktx2",
  "normal": "https://cdn.shopify.com/.../cotton_normal.ktx2",
  "roughness": "https://cdn.shopify.com/.../cotton_rough.ktx2",
  "metallic": "https://cdn.shopify.com/.../cotton_metal.ktx2"
}
```

#### 3.6 Finish Scope Table (Material applicability)
```sql
CREATE TABLE finish_scope (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  finish_option_id UUID NOT NULL REFERENCES finish_options(id) ON DELETE CASCADE,
  scope_type TEXT NOT NULL CHECK (scope_type IN ('global', 'include', 'exclude')),
  primary_option_ids UUID[] DEFAULT ARRAY[]::UUID[],
  created_at TIMESTAMP DEFAULT NOW()
);
CREATE INDEX idx_finish_scope_gin ON finish_scope USING GIN(primary_option_ids);
```

**Scope Types:**
- `global` — applies to all options
- `include` — applies only to listed primary_option_ids
- `exclude` — applies to all except listed primary_option_ids

#### 3.7 Assets Table (Files: GLB and textures)
```sql
CREATE TABLE assets (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  type TEXT NOT NULL CHECK (type IN ('glb', 'texture')),
  original_filename TEXT NOT NULL,
  url TEXT NOT NULL,
  size_bytes INT,
  metadata JSONB NOT NULL DEFAULT '{}',
  validation_status TEXT DEFAULT 'pending' CHECK (validation_status IN ('pending', 'valid', 'error')),
  validation_errors JSONB DEFAULT NULL,
  created_at TIMESTAMP DEFAULT NOW()
);
```

**Metadata JSONB Schema (for GLBs):**
```json
{
  "version": "1.0",
  "compression": "draco",
  "originalSize": 5242880,
  "optimizedSize": 1048576,
  "root": "product_root",
  "anchors": ["sleeves_anchor", "cuff_buttons_anchor"],
  "meshes": ["sleeves", "cuff_buttons"],
  "transforms": {
    "translation": [0, 0, 0],
    "rotation": [0, 0, 0, 1],
    "scale": [1, 1, 1]
  }
}
```

**Validation Status:** 3-state validation contract (✅ valid / ⚠ error / pending).

#### 3.8 Model Schema Table (Product contract)
```sql
CREATE TABLE model_schema (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  product_id UUID NOT NULL UNIQUE REFERENCES products(id) ON DELETE CASCADE,
  schema JSONB NOT NULL,
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW()
);
```

**Schema JSONB Structure (Complete per Design Doc Section 3.3 Naming Registry + Section 5.3 Artist Report):**
```json
{
  "root": "product_root",
  "anchors": ["sleeves_anchor", "cuff_buttons_anchor"],
  "staticMeshes": ["body", "collar"],
  "replaceableParts": ["sleeves", "cuff_buttons"],
  "materialTargets": ["body", "collar", "sleeves", "cuff_buttons"],
  "uvRequirements": {
    "tileable": true,
    "consistentDensity": true
  },
  "transformRules": {
    "origin": [0, 0, 0],
    "yUp": true,
    "perfectAlignment": true
  }
}
```

**Note:** Schema includes all fields from design doc's Naming Registry (Section 3.3) and Artist Report contract (Section 5.3), ensuring complete artist contract definition.

#### 3.9 Rules Table (Behavioral logic)
```sql
CREATE TABLE rules (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  product_id UUID NOT NULL REFERENCES products(id) ON DELETE CASCADE,
  name TEXT NOT NULL,
  description TEXT,
  priority INT NOT NULL DEFAULT 0,
  enabled BOOLEAN DEFAULT true,
  conditions JSONB NOT NULL,
  actions JSONB NOT NULL,
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW()
);
CREATE INDEX idx_rules_product_priority ON rules(product_id, priority DESC);
```

**Conditions JSONB Schema:**
```json
{
  "logic": "AND",
  "conditions": [
    {
      "type": "equals",
      "choiceId": "uuid-of-sleeve-choice",
      "choiceName": "Sleeve Type",
      "optionId": "uuid-of-long-sleeve",
      "optionName": "Long Sleeve"
    }
  ]
}
```

**Actions JSONB Schema (4 types):**
```json
{
  "actions": [
    {
      "type": "setOption",
      "choiceId": "uuid",
      "optionId": "uuid"
    },
    {
      "type": "disableOption",
      "choiceId": "uuid",
      "optionId": "uuid"
    },
    {
      "type": "hideOption",
      "choiceId": "uuid",
      "optionId": "uuid"
    },
    {
      "type": "restrictCombination",
      "combinations": [
        {"choiceId": "uuid", "optionId": "uuid"}
      ]
    }
  ]
}
```

**Execution:** Rules evaluated in `priority` order (lower number = earlier); first match applies.

#### 3.10 Indexing Strategy
```sql
CREATE INDEX idx_primary_choices_product ON primary_choices(product_id);
CREATE INDEX idx_primary_options_choice ON primary_options(choice_id);
CREATE INDEX idx_rules_product_priority ON rules(product_id, priority DESC);
CREATE INDEX idx_finish_scope_gin ON finish_scope USING GIN(primary_option_ids);
CREATE INDEX idx_assets_type ON assets(type);
CREATE INDEX idx_model_schema_product ON model_schema(product_id);
```


### 4. Naming System (Canonical — Enforced Across All Layers)

#### 4.1 Naming Contracts

All names across **DB, GLB nodes, runtime state, and rules** use:
- **Format:** snake_case, lowercase, no spaces
- **Examples:**
  - `primary_long_sleeve` (choice name)
  - `long_sleeve` (option slug)
  - `sleeves_long` (GLB node name)
  - `sleeves_anchor` (anchor name)
  - `cuff_buttons_2` (option slug)

#### 4.2 Usage by Layer

- **DB:** `primary_choices.slug`, `primary_options.slug`, GLB node names stored in `assets.metadata`
- **GLB:** All node names (root, anchors, meshes) must match DB slugs
- **Runtime:** State keys use slugs (e.g., `state.sleeve_type`, `state.cuff_buttons`)
- **Rules:** Condition/action target choiceId/optionId references

#### 4.3 UI Labels

- Human-readable labels stored separately in frontend state (not in DB)
- Labels never used in logic or validation
- Example: slug = `long_sleeve`, label = "Long Sleeve (Premium)"


### 5. Artist Report Generation

#### 5.1 Data Sources
- `products` — metadata
- `primary_choices` — hierarchy
- `primary_options` — geometry references
- `model_schema` — contract
- `rules` — behavior impact
- `assets` — validation status

#### 5.2 Report Output (JSON)

```json
{
  "product": {
    "id": "uuid",
    "name": "T-Shirt",
    "slug": "tshirt"
  },
  "structure": {
    "root": "product_root",
    "anchors": ["sleeves_anchor", "cuff_buttons_anchor"],
    "staticMeshes": ["body", "collar"],
    "replaceableParts": ["sleeves", "cuff_buttons"]
  },
  "hierarchicalAssets": {
    "Sleeve Type": {
      "Short Sleeve": {
        "asset": "sleeves_short.glb",
        "assetId": "uuid",
        "validationStatus": "valid",
        "children": {}
      },
      "Long Sleeve": {
        "asset": "sleeves_long.glb",
        "assetId": "uuid",
        "validationStatus": "valid",
        "anchors": ["cuff_buttons_anchor"],
        "children": {
          "Cuff Buttons": {
            "2 Buttons": {
              "asset": "cuff_buttons_2.glb",
              "assetId": "uuid",
              "validationStatus": "valid"
            },
            "No Buttons": {
              "asset": "cuff_buttons_none.glb",
              "assetId": "uuid",
              "validationStatus": "valid"
            }
          }
        }
      }
    },
    "Button Count": {
      "2": { "asset": null },
      "4": { "asset": null },
      "6": { "asset": null }
    }
  },
  "rules": [
    {
      "id": "uuid",
      "name": "6 Buttons Requires Long Sleeves",
      "priority": 1,
      "conditions": [
        { "choice": "Button Count", "option": "6" }
      ],
      "actions": [
        { "action": "setOption", "choice": "Sleeve Type", "option": "Long Sleeve" }
      ]
    }
  ],
  "materialTargets": ["body", "collar", "sleeves", "cuff_buttons"],
  "finishes": {
    "Fabric": {
      "Cotton": {
        "scope": "global",
        "textures": { "baseColor": "...", "normal": "..." }
      }
    }
  },
  "uvRequirements": {
    "tileable": true,
    "consistentDensity": true
  },
  "transformRules": {
    "origin": [0, 0, 0],
    "yUp": true,
    "perfectAlignment": true
  },
  "validationSummary": {
    "status": "complete",
    "totalAssets": 6,
    "validAssets": 6,
    "invalidAssets": 0,
    "errors": []
  }
}
```

**Validation Summary Status:**
- `complete` — all critical assets present and valid
- `partial` — some optional assets missing (GLBs loaded, but some finishes missing)
- `error` — critical asset missing (root GLB, required anchor, etc.)


### 6. GLB Validation Pipeline

#### 6.1 Validation Steps (in order)

1. **Parse GLB** — Use `@gltf-transform/core`:
   - Decode glTF/GLB structure
   - Extract scene hierarchy

2. **Validate Root Node** — Check:
   - Root node exists and is named `product_root` (or configured root from model_schema)

3. **Validate Anchors** — Check:
   - All required anchors from `model_schema.anchors` exist in GLB nodes
   - Example: `sleeves_anchor`, `cuff_buttons_anchor`

4. **Validate Mesh Names** — Check:
   - All mesh names match schema (`staticMeshes`, `replaceableParts`)
   - No unexpected meshes present (e.g., `body_duplicate` is rejected)

5. **Validate Hierarchy** — Check:
   - Child GLB does NOT include parent geometry (e.g., `sleeves_long.glb` must NOT include `body`)
   - Use gltf-transform to detect unused nodes

6. **Validate Transform** — Check:
   - Root node translation = (0, 0, 0) ✅
   - Root node rotation = identity (0, 0, 0, 1) ✅ (GAP 5 fix)
   - Root node scale = (1, 1, 1) ✅ (GAP 5 fix)
   - Y-up convention ✅

7. **Validate UV Coordinates** — Check: (GAP 4 fix)
   - All meshes have UVs in [0, 1] range (tileable)
   - Density is consistent across meshes

#### 6.2 Error Structure (3-State Contract)

**Response Schema:**
```json
{
  "status": "valid|error|partial",
  "errors": [
    {
      "field": "root_node",
      "message": "Invalid root name: expected 'product_root', got 'Armature'"
    },
    {
      "field": "anchors",
      "message": "Missing required anchor: 'cuff_buttons_anchor'"
    }
  ],
  "metadata": {
    "nodeCount": 42,
    "meshCount": 5,
    "animationCount": 0
  }
}
```

#### 6.3 Optimization Pipeline (After Validation)

If validation passes, optimize before storing to Shopify CDN:

1. **Prune** — Remove unused nodes
2. **Dedup** — Merge identical meshes
3. **Draco Compression** — Compress geometry (default: lossy)
4. **Texture Compression** — Convert textures to basis/KTX2
5. **Update Metadata** — Record original size, optimized size, version

**Result:** Store optimized GLB with versioned URL to Shopify CDN.


### 7. Viewer Runtime Logic

#### 7.1 Input: ConfiguratorState

```typescript
interface ConfiguratorState {
  [choiceSlug: string]: optionSlug | null
}
```

**Example:**
```json
{
  "sleeve_type": "long_sleeve",
  "cuff_buttons": "2_buttons",
  "button_count": "6",
  "fabric": "cotton"
}
```

#### 7.2 Resolution Flow (Deterministic)

**Step 1: Apply Hierarchy**
- If parent option not selected, unset child choices
- Example: if `sleeve_type != "long_sleeve"`, remove `cuff_buttons` from state

**Step 2: Evaluate Rules**
- Load all rules for product
- For each rule (in priority order):
  - Check conditions against current state
  - If match, apply actions (setOption, disableOption, hideOption, restrictCombination)
  - Example: if `button_count == 6`, apply `setOption(sleeve_type, long_sleeve)`

**Step 3: Resolve Assets**
- Map each choice+option → GLB URL from DB
- Example: `(sleeve_type, long_sleeve)` → `https://cdn.shopify.com/.../sleeves_long.glb`

**Step 4: Load + Attach GLBs**
- Load base model (product_root)
- For each active option with GLB:
  - Load GLB (lazy, cached)
  - Find parent anchor node
  - Attach GLB to anchor
  - Example: attach `sleeves_long` to `sleeves_anchor`

**Step 5: Apply Materials**
- Load finish option textures
- For each material target mesh:
  - Create material from texture set
  - Apply to mesh
  - Example: create material from `cotton.baseColor` + `cotton.normal`, apply to `body`, `collar`, `sleeves`, `cuff_buttons`

#### 7.3 Pseudocode

```typescript
function resolve(state: ConfiguratorState): THREE.Scene {
  // Step 1: Hierarchy
  state = applyHierarchy(state);
  
  // Step 2: Rules
  state = evaluateRules(state);
  
  // Step 3 + 4: Load & Attach
  const scene = await loadBaseModel();
  const assets = resolveAssets(state);
  for (const asset of assets) {
    const glb = await assetLoader.load(asset.url);
    hierarchyManager.attach(glb, asset.anchorName);
  }
  
  // Step 5: Materials
  applyMaterial(scene, state.fabric);
  
  return scene;
}
```


### 8. Material System

#### 8.1 Material Storage

**Textures stored in `finish_options.textures` JSONB:**
```json
{
  "baseColor": "https://cdn.shopify.com/.../cotton_base.ktx2",
  "normal": "https://cdn.shopify.com/.../cotton_normal.ktx2",
  "roughness": "https://cdn.shopify.com/.../cotton_rough.ktx2",
  "metallic": "https://cdn.shopify.com/.../cotton_metal.ktx2"
}
```

#### 8.2 Material Rules

- **No material in GLB files** — all materials applied dynamically at runtime
- **Reusable across meshes** — single texture set applied to multiple material targets
- **Applied per material target** — independent of hierarchy

#### 8.3 Application

```typescript
function applyMaterial(scene: THREE.Scene, textureSet: TextureSet) {
  const materialTargets = schema.materialTargets;
  for (const targetName of materialTargets) {
    const mesh = scene.getObjectByName(targetName);
    if (mesh) {
      const material = createMaterial(textureSet);
      mesh.material = material;
    }
  }
}
```


### 9. API Design

#### Admin APIs (CRUD)

| Method | Path | Purpose |
|--------|------|---------|
| `POST` | `/products` | Create product |
| `GET` | `/products` | List products |
| `GET` | `/products/:id` | Get product |
| `PUT` | `/products/:id` | Update product |
| `POST` | `/products/:id/choices` | Create choice |
| `GET` | `/products/:id/choices` | List choices |
| `POST` | `/choices/:id/options` | Create option |
| `POST` | `/products/:id/finishes` | Create finish choice |
| `POST` | `/finishes/:id/options` | Create finish option |
| `POST` | `/products/:id/rules` | Create rule |
| `GET` | `/products/:id/rules` | List rules |
| `POST` | `/assets/upload` | Upload GLB/texture (validation + optimization) |
| `GET` | `/assets/:id` | Get asset metadata |

#### Viewer APIs (Read-only)

| Method | Path | Purpose |
|--------|------|---------|
| `GET` | `/products/:id/config` | Fetch full config (for viewer) |
| `POST` | `/resolve` | Evaluate rules against state |

#### Response Schema Example: `GET /products/:id/config`

```json
{
  "id": "uuid",
  "name": "T-Shirt",
  "modelSchema": { "root": "...", "anchors": [...] },
  "choices": [
    {
      "id": "uuid",
      "name": "Sleeve Type",
      "options": [
        { "id": "uuid", "name": "Short Sleeve", "glbUrl": "...", "children": [] },
        { 
          "id": "uuid", 
          "name": "Long Sleeve", 
          "glbUrl": "...", 
          "children": [
            {
              "id": "uuid",
              "name": "Cuff Buttons",
              "options": [...]
            }
          ]
        }
      ]
    }
  ],
  "finishes": [
    {
      "id": "uuid",
      "name": "Fabric",
      "options": [
        { "id": "uuid", "name": "Cotton", "textures": {...} },
        { "id": "uuid", "name": "Silk", "textures": {...} }
      ]
    }
  ],
  "rules": [...]
}
```


### 10. Performance & Scaling

#### 10.1 Database Optimization

- **Indexing:** Product lookups, rule priority ordering, finish scope GIN index
- **Query Caching:** CacheService (abstracted) wraps hot queries:
  - `getProductConfig(productId)` — cached 1 hour
  - `getRuleEvaluation(stateHash, productId)` — cached 30 minutes
  - `getAsset(assetId)` — cached forever (immutable)

**Phase 1:** In-memory Map with TTL

**Phase 2:** Redis adapter (< 1 day swap with abstracted interface)

#### 10.2 Asset Optimization

- **Draco Compression:** 60–80% geometry size reduction
- **Texture Compression:** KTX2/Basis → 4–8× smaller than PNG/JPG
- **Versioned URLs:** Immutable URLs enable aggressive browser caching

#### 10.3 Viewer Performance

- **Lazy Loading:** GLBs loaded on-demand (not prefetch all)
- **Texture Reuse:** Single TextureCache map, shared across material applications
- **GPU Instancing:** Reuse meshes for repeated geometry (future optimization)
- **Dispose Lifecycle:** Call `dispose()` on detached geometry to free GPU memory


### 11. Validation & Safety Rules

**Must Never Break:**
1. Naming mismatch — DB slug ≠ GLB node name → upload rejected
2. Missing anchors — GLB missing required anchor → upload rejected
3. Invalid hierarchy — Child GLB includes parent geometry → upload rejected
4. Missing critical GLBs — Root GLB not uploaded → product status = error
5. Transform violations — Root not at origin or scaled → upload rejected
6. UV out of bounds — Mesh UVs outside [0, 1] → upload rejected

**Enforcement:**
- Upload-time validation via GLB validator
- Runtime checks in viewer (defensive)
- Strict schema enforcement (no defaults)

---

## Part B — Admin Workflow (Design Doc Aligned)

### Step 1: Create Product

**Purpose:** Define product metadata

**Frontend:**
- Form: Product Name, Slug, Description
- Action: Create product record

**Backend:** `POST /products`

**Database:** Insert row in `products` table

**Output:** Product ID (used in all subsequent steps)

---

### Step 2: Define Hierarchical Choices

**Purpose:** Build the choice tree (primary choices + options) + finishes

#### Step 2.1–2.4: Hierarchy (Choices + Options)

**Workflow:**
1. Create Root Choice (e.g., "Sleeve Type")
   - Add Options: "Short Sleeve", "Long Sleeve"
2. Create Child Choice (under "Long Sleeve" option)
   - Name: "Cuff Buttons"
   - Parent: Long Sleeve option (via `primary_choices.parent_option_id`)
   - Add Options: "2 Buttons", "No Buttons"
3. Create Another Root Choice (e.g., "Button Count")
   - Add Options: "2", "4", "6"

**Frontend:**
- Tree UI (drag-drop hierarchy)
- Add Choice button → modal for name + slug
- Under each option, "Add Child Choice" button
- Option row: name, slug, delete

**Backend:** 
- `POST /choices` — create primary_choice (slug auto-generated from name or user-provided)
- `POST /choices/:id/options` — create primary_option (slug auto-generated from name)

**Database:**
- Insert into `primary_choices` (with `parent_option_id` if child)
- Insert into `primary_options` (with reference to choice)

**Validation:**
- Slug must be unique per product + choice
- Child choice parent_option_id must exist
- Level is auto-incremented based on hierarchy

---

#### Step 2.5: Define Finish Choices (Materials)

**Purpose:** Create material choices + options + scope rules

**Workflow:**
1. Create Finish Choice (e.g., "Fabric")
   - Add Options: "Cotton", "Silk"
   - For each option, specify scope: "global" (applies to all primary options) OR "include" (only certain primary options) OR "exclude"

**Frontend:**
- Finish List UI
- Add Finish Choice → modal (name + slug)
- Under each choice, list options with:
  - Name, Slug
  - Scope selector (global / include / exclude)
  - If "include"/"exclude": multi-select from primary options (checkboxes)
  - Texture upload fields (to be done in Step 4 after model schema + rules defined)

**Backend:**
- `POST /finishes/choices` — create finish_choice
- `POST /finishes/options` — create finish_option (scope NOT set yet; textures uploaded later)
- `POST /finish-scope` — link finish to primary options

**Database:**
- Insert into `finish_choices`
- Insert into `finish_options` (textures initially empty JSONB, updated in Step 4)
- Insert into `finish_scope` (scope_type + primary_option_ids)

---

### Step 3: Define Model Schema + Rules + Generate Report

**Purpose:** Specify product contract + cross-choice dependencies + generate initial artist report (before assets)

#### Step 3.1: Define Model Schema

**Frontend:**
- Form to enter:
  - Root node name (default: "product_root")
  - Static meshes (multi-select from known names or free-text entry)
  - Replaceable parts (multi-select or free-text)
  - Material targets (multi-select)
  - Anchors (list of anchor names expected in GLBs, will be validated during upload in Step 4)
  - UV requirements (checkboxes: tileable, consistent density)
  - Transform rules (checkboxes: origin at 0,0,0; Y-up; perfect alignment)

**Backend:** `POST /model-schema`
- Store complete schema in `model_schema` table (JSONB)

**Database:** Insert into `model_schema` with full schema object

#### Step 3.2: Define Rules (IF → THEN)

**Purpose:** Cross-choice dependencies using existing choices/options

**Rule Builder UI (frontend):**
- Name: (text input)
- Priority: (number input, lower = earlier)
- Conditions:
  - Multi-select conditions connected by AND logic
  - Each condition: Choice (dropdown) + Option (dropdown)
  - Example: "Sleeve Type = Long Sleeve AND Cuff Buttons = 2 Buttons"
- Actions:
  - Multi-select actions
  - Four action types:
    1. **Set Option:** "set Sleeve Type = Long Sleeve"
    2. **Disable Option:** "disable Cuff Buttons = No Buttons"
    3. **Hide Option:** "hide Button Count = 2"
    4. **Restrict Combination:** "restrict (Cuff Buttons, No Buttons)"
- Save rule button

**Backend:** `POST /rules`
- Validate that all choiceId/optionId references exist in DB
- Store conditions/actions as JSONB
- Insert rule into `rules` table

**Database:** Insert into `rules` with conditions/actions JSONB

**Rule Examples (from Final Design V10):**
1. IF Button Count = 6 → THEN Set Sleeve Type = Long Sleeve
2. IF Sleeve Type = Long Sleeve AND Cuff Buttons = 2 Buttons → THEN Set Button Count = 4
3. IF Button Count = 6 → THEN Set Cuff Buttons = No Buttons

#### Step 3.3: Generate Initial Artist Report

**Frontend:**
- "Generate Report" button
- Display report as JSON + option to download
- **Note:** At this stage, report will show ⚠️ Partial status because assets are not yet uploaded

**Backend:** `GET /products/:id/report`
- Query product data (choices, rules, finishes, model_schema)
- Build hierarchy tree (expected structure, not yet validated against GLBs)
- Assemble report JSON
- Return report with validation_status = "partial" (assets pending)

**Report Includes:**
- Structure (root, anchors, static meshes, replaceable parts)
- Expected hierarchical assets (tree of choices → options → **no GLB URLs yet**)
- Rules (all IF→THEN rules with impact)
- Material targets (list of mesh names)
- Finishes (all finish options + their scope)
- UV requirements
- Transform rules
- Validation summary (✅/⚠️ Partial/❌) — will be ⚠️ until assets uploaded in Step 4

---

### Step 4: Upload Assets + Link to Options + Upload Textures

**Purpose:** Upload GLBs/textures, validate against model_schema, link to choices/options, and regenerate final artist report

#### Step 4.1: Upload GLBs

**Frontend:**
- Asset Upload UI (drag-drop)
- GLB upload form
- Validation result display (3-state: ✅ valid, ⚠️ partial, ❌ error)
- List uploaded assets with metadata

**Backend:** `POST /assets/upload`
- Accept GLB file
- **Validate against model_schema** (6-step pipeline, using anchors/meshes from schema):
  1. Parse GLB
  2. Validate Root = product_root (or configured root)
  3. Validate required anchors exist (from model_schema)
  4. Validate mesh names match materialTargets + staticMeshes
  5. Validate hierarchy (child GLBs don't include parent geometry)
  6. Validate transform (origin, rotation, scale, Y-up)
- If valid:
  - Run optimizer (Draco, prune, etc.)
  - Upload to Shopify CDN
  - Store asset record + metadata
  - Return validation_status = "valid"
- If invalid: Return validation_status = "error" with error list

**Database:** Insert into `assets` with validation_status and validation_errors

#### Step 4.2: Link GLBs to Options

**Frontend:**
- For each primary_option, select uploaded GLB asset from dropdown
- Visual feedback: show which GLBs are linked vs unlinked

**Backend:** `PUT /options/:id`
- Update `primary_options.glb_asset_id`

**Database:** Update `primary_options` with glb_asset_id

#### Step 4.3: Upload Textures + Link to Finishes

**Frontend:**
- For each finish_option, upload texture files (baseColor, normal, roughness, etc.)
- Drag-drop texture upload

**Backend:** `POST /assets/upload` (type: "texture")
- Upload to Shopify CDN
- Store texture asset record with validation_status = "valid"

**Frontend (continued):**
- Map uploaded textures to finish_option fields
- Save texture URLs to `finish_options.textures` JSONB

**Backend:** `PUT /finishes/options/:id`
- Update `finish_options.textures` with texture URLs

**Database:** Update `finish_options.textures` JSONB with texture URLs

#### Step 4.4: Regenerate Final Artist Report

**Frontend:**
- "Regenerate Report" button (now that assets are uploaded)
- Display updated report as JSON + option to download

**Backend:** `GET /products/:id/report`
- Same as Step 3.3, but now with:
  - Valid GLB URLs (from linked assets)
  - Complete hierarchy (with asset attachments)
  - Final validation_status (✅ Complete if all critical assets present, or ⚠️ Partial if optional assets missing)

**Report Includes (Final):**
- Structure (root, anchors, static meshes, replaceable parts)
- Complete hierarchical assets (tree with GLB URLs + linked textures)
- Rules (all IF→THEN rules)
- Material targets + finishes
- UV requirements + transform rules
- Validation summary (✅ Complete / ⚠️ Partial / ❌ Error)

---

### Step 5: Preview & Validation

**Purpose:** Test the configurator before release

**Frontend:**
- Tab: "Preview"
- Left panel: Live controls (dropdowns for each choice, finish)
- Right panel: 3D viewer (embedded ConfiguratorRuntime)
- Real-time sync: change dropdown → viewer updates instantly

**Viewer Integration:**
- Import ConfiguratorRuntime from `packages/viewer`
- Pass `productId`, initial state, and container
- Call `viewer.updateState(newState)` on dropdown change

**Viewer Runtime:**
- Execute resolve flow (Section 7.2):
  1. Apply hierarchy
  2. Evaluate rules
  3. Resolve assets
  4. Load + attach GLBs
  5. Apply materials

**Validation Feedback:**
- Display validation status (✅ Complete / ⚠️ Partial / ❌ Error)
- Show errors if any

**Actions:**
- Finish: Product ready for deployment
- Back to Step 4: Go back to edit assets/rules

---

## Part B-Delta — Gap Reconciliation (Design Doc vs Implementation Plan)

**CRITICAL:** The following 5 gaps must be resolved BEFORE implementation starts.

### GAP 1: Product Status Lifecycle

**Design Doc Says:** Step 1 is "Create Product: Product: T-Shirt" — no mention of status field or lifecycle.

**Implementation Plan Says:** Products table has status (draft/ready/published) and Step 5 has "Publish" / "Save as Draft" actions.

**Issue:** Status workflow is not defined in the design doc's Admin Workflow section.

**Resolution:** 
- **Option A:** Remove status field and publish/draft logic from implementation plan (keep only basic CRUD).
- **Option B:** Add product lifecycle to design doc (Add draft/ready/published states to workflow).

**DECISION: Use Option A (simpler MVP)** — Products are always "active" once created. No draft/publish workflow in Phase 1.

**Updated:** `products` table in Section 3.1 now has NO status field:
```sql
CREATE TABLE products (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name TEXT NOT NULL,
  slug TEXT UNIQUE NOT NULL,
  description TEXT,
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW()
);
```

---

### GAP 2 & 3: Finish Choices / Options Missing Slug

**Design Doc Says (Section 3.4–3.5):** No slug columns for finish_choices or finish_options.

**Implementation Plan Says:** Both tables include slug TEXT NOT NULL.

**Issue:** Section 4.1 (Naming System) says all canonical names are snake_case and used in DB, GLB, runtime, rules. But the design doc only shows examples for primary_choices.slug and primary_options.slug — no mention of finish slugs. This breaks naming consistency.

**Design Doc Section 3.3 (Naming Registry) shows:**
```json
{
  "root": "product_root",
  "anchors": ["sleeves_anchor", "cuff_buttons_anchor"],
  "staticMeshes": ["body", "collar"],
  "replaceableParts": ["sleeves", "cuff_buttons"]
}
```

But doesn't list finish slugs. Yet Section 4.1 says "DB: slugs" for matching and logic.

**Resolution:**

**DECISION: Add slug to finish tables** — Finishes need canonical names for API consistency, rule engine (rules reference finish options by slug), and viewer (state uses finish slugs). The design doc's naming system requires this.

**Updated:** Both finish_choices and finish_options now include slug:
```sql
CREATE TABLE finish_choices (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  product_id UUID NOT NULL REFERENCES products(id) ON DELETE CASCADE,
  name TEXT NOT NULL,
  slug TEXT NOT NULL,
  created_at TIMESTAMP DEFAULT NOW()
);

CREATE TABLE finish_options (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  choice_id UUID NOT NULL REFERENCES finish_choices(id) ON DELETE CASCADE,
  name TEXT NOT NULL,
  slug TEXT NOT NULL,
  textures JSONB NOT NULL DEFAULT '{}',
  created_at TIMESTAMP DEFAULT NOW()
);
```

**Rationale:** Without slugs, the rule engine cannot reference finish options (e.g., rules can't say "if fabric = cotton"). Slugs are essential for the deterministic architecture.

---

### GAP 4: Admin Workflow Step Numbering

**Design Doc Says (Section 3 — Admin Workflow):**
- Step 1: Create Product
- Step 2: Define Hierarchical Choices (2.1–2.4)
  - Step 2.5: Define Finish Choices ← finishes are a sub-step of Step 2
- Step 3: Define Options + Rules + Generate Report
- Step 4: Upload Assets
- Step 5: Preview & Validation

**Implementation Plan Says:**
- Step 1: Create Product
- Step 2: Define Hierarchical Choices
- Step 3: Define Finishes (Materials) ← separate step
- Step 4: Upload Assets + Define Rules + Generate Report ← combined step
- Step 5: Preview & Live Configuration

**Issue:** Implementation plan restructures the workflow (finishes moved from Step 2.5 to Step 3, assets/rules/report combined). This is functionally equivalent but doesn't match the design doc's structure.

**Resolution:**

**DECISION: Match design doc exactly** — Restructure implementation plan to follow design doc's step numbering.

**Updated Admin Workflow (Part B):**

- **Step 1:** Create Product
- **Step 2:** Define Hierarchical Choices
  - 2.1: Create Root Choices
  - 2.2: Add Options
  - 2.3–2.4: Add Child Choices
  - **2.5: Define Finish Choices** ← Sub-step
- **Step 3:** Upload Assets + Link to Options
- **Step 4:** Define Model Schema + Rules + Generate Report
- **Step 5:** Preview & Validation

---

### GAP 5: Model Schema JSON Definition

**Design Doc Says (Section 3.8):**
```json
{
  "root": "product_root",
  "anchors": ["sleeves_anchor", "cuff_buttons_anchor"],
  "materialTargets": ["body", "collar", "sleeves", "cuff_buttons"]
}
```

**But Section 3.3 (Naming Registry) says:**
```json
{
  "root": "product_root",
  "anchors": ["sleeves_anchor", "cuff_buttons_anchor"],
  "staticMeshes": ["body", "collar"],
  "replaceableParts": ["sleeves", "cuff_buttons"]
}
```

**Also Section 5 (Artist Report) mentions:** UV Requirements, Transform Rules, Material Targets.

**Issue:** Section 3.8's schema definition is incomplete — it's missing fields that are referenced elsewhere in the design doc (staticMeshes, replaceableParts, UV requirements, transform rules).

**Implementation Plan:** Adds all of these to model_schema JSONB, which is correct and more complete.

**Resolution:**

**DECISION: Update design doc Section 3.8 to match implementation plan's comprehensive schema** — The fields are mentioned in other sections, so they belong in the schema definition.

**Updated model_schema JSON (complete):**
```json
{
  "root": "product_root",
  "anchors": ["sleeves_anchor", "cuff_buttons_anchor"],
  "staticMeshes": ["body", "collar"],
  "replaceableParts": ["sleeves", "cuff_buttons"],
  "materialTargets": ["body", "collar", "sleeves", "cuff_buttons"],
  "uvRequirements": {
    "tileable": true,
    "consistentDensity": true
  },
  "transformRules": {
    "origin": [0, 0, 0],
    "yUp": true,
    "perfectAlignment": true
  }
}
```

---

## Summary: Changes to Implementation Plan

| Gap | Fix | Impact |
|-----|-----|--------|
| 1 | Remove product status field + publish/draft workflow | Simpler Phase 1; no lifecycle states |
| 2–3 | Add slug to finish_choices and finish_options | Enables naming consistency, rule engine references |
| 4 | Restructure admin workflow to match design doc's steps + 2.5 | Matches design doc exactly |
| 5 | Include complete model_schema in DB definition | Schema is now internally consistent |

---

## Part C — Implementation Plan (Phases)

### Repository Structure

```
New Arch/
├── packages/
│   ├── shared/
│   │   ├── src/
│   │   │   ├── types.ts              # All shared types (enforces determinism)
│   │   │   ├── schemas.ts            # Zod schemas for validation
│   │   │   └── constants.ts          # Canonical names, URLs
│   │   ├── package.json
│   │   └── tsconfig.json
│   ├── backend/
│   │   ├── src/
│   │   │   ├── db/
│   │   │   │   ├── pool.ts           # pg Pool setup
│   │   │   │   ├── migrate.ts        # Migration runner
│   │   │   │   └── seed.ts           # Seed script
│   │   │   ├── routes/
│   │   │   │   ├── products.ts
│   │   │   │   ├── choices.ts
│   │   │   │   ├── options.ts
│   │   │   │   ├── finishes.ts
│   │   │   │   ├── rules.ts
│   │   │   │   ├── assets.ts
│   │   │   │   ├── modelSchema.ts
│   │   │   │   └── report.ts
│   │   │   ├── services/
│   │   │   │   ├── glbValidator.ts   # Validation pipeline (6 steps)
│   │   │   │   ├── glbOptimizer.ts   # Draco + texture compression (GAP 8 fix)
│   │   │   │   ├── reportGenerator.ts
│   │   │   │   ├── ruleEngine.ts     # Deterministic evaluator
│   │   │   │   └── cacheService.ts   # Abstracted (in-mem Phase 1, Redis Phase 2)
│   │   │   ├── adapters/
│   │   │   │   ├── storageAdapter.ts # Interface
│   │   │   │   ├── localStorage.ts   # Dev implementation
│   │   │   │   └── shopifyStorage.ts # Prod implementation
│   │   │   ├── middleware/
│   │   │   │   ├── errorHandler.ts
│   │   │   │   └── validate.ts
│   │   │   └── app.ts
│   │   ├── migrations/
│   │   │   └── 001_initial_schema.sql
│   │   ├── uploads/                  # Local storage (Phase 1 only)
│   │   ├── package.json
│   │   └── .env
│   ├── frontend/
│   │   ├── src/
│   │   │   ├── api/                  # Axios wrappers
│   │   │   ├── components/
│   │   │   │   ├── layout/           # Shell, sidebar, topbar
│   │   │   │   ├── products/         # CRUD components
│   │   │   │   ├── choices/          # Tree UI (hierarchy editor)
│   │   │   │   ├── options/          # Options editor + asset linking
│   │   │   │   ├── finishes/         # Finishes + scope UI
│   │   │   │   ├── rules/            # Rule builder (IF→THEN UI)
│   │   │   │   ├── assets/           # Upload + validation display
│   │   │   │   ├── report/           # Artist report viewer
│   │   │   │   ├── preview/          # Live configurator embed
│   │   │   │   └── shared/           # Buttons, modals, toasts
│   │   │   ├── pages/
│   │   │   │   ├── HomePage.tsx
│   │   │   │   ├── ProductsPage.tsx
│   │   │   │   ├── ProductDetailPage.tsx # Tabbed: Hierarchy | Finishes | Rules | Assets | Report | Preview
│   │   │   │   └── NotFoundPage.tsx
│   │   │   ├── hooks/                # useProducts, useChoices, useRules, etc.
│   │   │   ├── store/                # Context-based state
│   │   │   ├── styles/               # CSS modules
│   │   │   └── main.tsx
│   │   ├── index.html
│   │   ├── vite.config.ts
│   │   ├── package.json
│   │   └── tsconfig.json
│   └── viewer/
│       ├── src/
│       │   ├── core/
│       │   │   ├── Renderer.ts       # Three.js setup
│       │   │   ├── AssetLoader.ts    # Lazy load + cache (GAP 9 fix)
│       │   │   ├── HierarchyManager.ts # Attach/detach via anchors
│       │   │   ├── MaterialSystem.ts # Apply textures per target
│       │   │   ├── RuleEngine.ts     # Client-side rule evaluator
│       │   │   └── TextureCache.ts   # Texture reuse (GAP 9 fix)
│       │   ├── ConfiguratorRuntime.ts # Orchestrator
│       │   └── main.ts
│       ├── index.html
│       ├── vite.config.ts
│       ├── package.json
│       └── tsconfig.json
├── infra/
│   ├── docker-compose.yml            # Postgres + optional Redis
│   └── shopify/
│       └── setup.md                  # Shopify CDN token setup
├── docs/
│   ├── architecture.md
│   ├── artist_contract.md            # GLB delivery spec (includes UV, transform rules)
│   └── api.md
├── package.json                      # Root workspace
└── .gitignore
```


### Phase Breakdown (Critical Path)

#### Phase 1 (Days 1–2): DB + Backend Foundation

**Deliverables:**
- ✅ `database/migrations/001_initial_schema.sql` — complete schema (9 tables)
- ✅ `packages/backend` scaffold with:
  - DB pool + migration runner
  - Basic CRUD routes (products, choices, options)
  - Error handler middleware
  - Zod validation schemas

**Completion Check:**
- `docker-compose up -d` starts Postgres
- `npm run db:migrate` runs schema
- `POST /products` creates product
- `GET /products` lists products

**Effort:** 2 days

---

#### Phase 2 (Days 3–5): GLB Validator + Optimizer

**Deliverables:**
- ✅ GLB validator (6-step pipeline) using @gltf-transform/core
- ✅ GLB optimizer (Draco, prune, texture compression)
- ✅ StorageAdapter interface + LocalStorageAdapter + ShopifyStorageAdapter (GAP 2 fix)
- ✅ `POST /assets/upload` endpoint with validation + optimization
- ✅ 3-state validation response (✅/⚠️/❌) (GAP 3 fix)

**Completion Check:**
- Upload valid GLB → 200 OK, stored to Shopify CDN, validated_status = "valid"
- Upload GLB with missing anchor → 400 error, validation_errors returned
- Optimized GLB is smaller than original

**Effort:** 2–3 days

---

#### Phase 3 (Days 6–8): Finish + Rule Engine

**Deliverables:**
- ✅ Finish CRUD routes + finish_scope linking
- ✅ Model schema route (`POST /model-schema`)
- ✅ Rule CRUD routes with JSONB schema validation
- ✅ Deterministic rule evaluator (server-side)
- ✅ Four rule action types: setOption, disableOption, hideOption, restrictCombination (GAP 6 fix)
- ✅ CacheService (abstracted, in-memory impl) (GAP 1 fix)

**Completion Check:**
- Create finish choice + option + scope → all stored
- Create rule with conditions/actions → evaluates correctly
- `POST /resolve` evaluates rule and returns finalState
- Cache hit on second request

**Effort:** 2–3 days

---

#### Phase 4 (Days 9–10): Artist Report + Model Schema

**Deliverables:**
- ✅ Model schema table + validation
- ✅ Artist report generator service
- ✅ `GET /products/:id/report` endpoint
- ✅ Report includes: structure, hierarchical assets, rules, material targets, **UV requirements** (GAP 4), **transform rules** (GAP 5), validation summary

**Completion Check:**
- Report JSON matches spec (Section 5.2)
- Report includes UV + transform rules sections
- Report status is ✅/⚠️/❌

**Effort:** 1–2 days

---

#### Phase 5 (Days 11–14): Admin UI

**Deliverables:**
- ✅ React 18 + Vite + Router setup
- ✅ Products page (list, create)
- ✅ Product detail page with 6 tabs:
  1. **Hierarchy** — tree UI for primary choices + options (drag-drop)
  2. **Finishes** — finish choices + options + scope UI
  3. **Rules** — rule builder UI (IF→THEN with 4 actions)
  4. **Assets** — upload form + validation results display
  5. **Report** — artist report viewer + download
  6. **Preview** — embedded viewer with live controls

**Completion Check:**
- Create product → appears in list
- Add choice + option → hierarchy tree updates
- Add finish + upload texture → finish list updates
- Create rule → appears in rules list
- Upload GLB → validation result displayed
- Generate report → JSON displayed
- Preview tab shows 3D viewer with live controls

**Effort:** 3–4 days

---

#### Phase 6 (Days 15–17): Viewer Runtime

**Deliverables:**
- ✅ Three.js setup + scene
- ✅ AssetLoader with lazy loading + cache (GAP 9 fix)
- ✅ TextureCache for reuse (GAP 9 fix)
- ✅ HierarchyManager for attach/detach via anchors
- ✅ MaterialSystem for per-target material application
- ✅ Client-side rule evaluator (mirrors backend)
- ✅ Resolution flow: hierarchy → rules → assets → load → material
- ✅ ConfiguratorRuntime SDK: `createConfigurator(container, productId, initialState)`

**Completion Check:**
- Viewer loads product
- Dropdown change → state updates → GLBs swap → materials apply
- Lazy loading: only active GLBs loaded
- Textures reused across meshes
- Dispose called on detached geometry

**Effort:** 2–3 days

---

#### Phase 7 (Days 18–19): Packages/Shared

**Deliverables:**
- ✅ `packages/shared` with TypeScript types:
  - `ProductConfig`
  - `ConfiguratorState`
  - `RuleCondition` / `RuleAction`
  - `ArtistReport`
  - `GLBValidationResult`
  - `ModelSchema`
- ✅ Zod schemas for runtime validation
- ✅ Constants (canonical names, URLs)

**Completion Check:**
- All 3 packages (backend, frontend, viewer) import from `packages/shared`
- Types are consistent across packages
- No type drift

**Effort:** 1 day

---

#### Phase 8 (Days 20–21): Integration + Testing

**Deliverables:**
- ✅ End-to-end workflow test (create product → define choices → upload assets → create rules → generate report → preview)
- ✅ Unit tests for rule engine, GLB validator, report generator
- ✅ Integration tests for API endpoints
- ✅ GLB validation tests (valid + invalid cases)
- ✅ Docker Compose fully configured with Postgres

**Completion Check:**
- All phases integrate without errors
- Can create product end-to-end
- Can preview configurator live

**Effort:** 1–2 days

---

#### Phase 9 (Days 22–24): Shopify CDN Integration

**Deliverables:**
- ✅ ShopifyStorageAdapter implementation (uses Shopify admin token)
- ✅ Signed URLs for asset uploads
- ✅ CDN URL versioning strategy
- ✅ Setup docs for Shopify token + CDN config

**Completion Check:**
- Upload GLB → stored to Shopify CDN (not local disk)
- URL stored in DB is final CDN URL
- Viewer fetches from CDN

**Effort:** 1–2 days

---

#### Phase 10 (Days 25–26): Performance Tuning

**Deliverables:**
- ✅ DB query optimization + indexes
- ✅ CacheService with proper TTLs
- ✅ Lazy loading + dispose in viewer
- ✅ Texture reuse + memory management

**Effort:** 1–2 days

---

#### Phase 11+ (Future): Redis, Auth, Monitoring

- **Phase 11:** Redis caching (swap CacheService impl, < 1 day)
- **Phase 12:** Customer viewer (separate project, reuses `packages/viewer` + new auth layer)
- **Phase 13:** Monitoring, alerts, backups

---

### Total Estimate: 6–8 weeks (critical path)

---

## Part D — Gap Resolution Summary

| Gap # | Issue | Resolution | Addressed |
|-------|-------|-----------|-----------|
| 1 | Redis deferred indefinitely | Phase 1: in-memory CacheService; Phase 11: Redis adapter (< 1 day swap) | ✅ |
| 2 | CDN deferred, local disk used | StorageAdapter interface; Shopify CDN impl (Phase 9); URLs always final CDN | ✅ |
| 3 | Validation states undefined | 3-state contract (✅/⚠️/❌) in GLBValidationResult response schema | ✅ |
| 4 | UV requirements missing from report | Added `uvRequirements` section to artist report + UV validation in GLB validator | ✅ |
| 5 | Transform rules incomplete | Added scale + rotation checks to GLB validator + `transformRules` section to report | ✅ |
| 6 | Restrict Combination undefined | Defined JSONB schema, UI form, and runtime behavior for restrictCombination action | ✅ |
| 7 | No shared types package | Created `packages/shared` with all types; all packages import from it | ✅ |
| 8 | Asset optimizer missing | GLB optimizer with Draco + texture compression; integrated into upload flow | ✅ |
| 9 | Lazy loading details undefined | AssetLoader with URL-keyed cache, load-on-demand policy, texture reuse, dispose lifecycle | ✅ |

---

## Part E — Verification Plan

### Automated Smoke Tests (Day 1–21)

- **DB:** Migrations run cleanly, all tables exist with correct columns
- **Backend:** All endpoints respond with correct status codes
- **GLB Validator:** Valid GLB passes; invalid GLB rejected with specific errors
- **Rule Engine:** 3 example rules from spec evaluate correctly
- **API Contract:** Responses match OpenAPI spec

### End-to-End Workflow (Day 22)

1. Create product "T-Shirt"
2. Add Sleeve Type choice (Short, Long)
3. Under Long, add Cuff Buttons choice (2, None)
4. Add Button Count root choice (2, 4, 6)
5. Add Fabric finish (Cotton, Silk)
6. Upload 4 GLBs: sleeves_short, sleeves_long, cuff_buttons_2, cuff_buttons_none
7. Link GLBs to options
8. Create 3 rules (from spec)
9. Generate report → verify structure + rules + UV + transform
10. Preview → live configurator, change options, verify GLB swaps + materials apply

### Browser Testing (Day 23)

- Admin UI: full workflow works end-to-end
- Viewer: loads GLBs, applies materials, respects hierarchy
- Validation: errors displayed clearly, successful validations confirmed

---

## Final Checklist Before Implementation

- [ ] All 9 gaps addressed
- [ ] 100% aligned with Final Design V10 + Technical Architecture docs
- [ ] Step-based admin workflow clearly defined (5 steps + preview)
- [ ] Shopify CDN adapter pattern designed
- [ ] In-memory caching abstraction designed for Phase 1 → Redis Phase 2 swap
- [ ] Shared types package structure designed
- [ ] GLB validator 6-step pipeline fully specified
- [ ] Artist report includes UV + transform rules
- [ ] Rule system includes all 4 action types
- [ ] Lazy loading + dispose lifecycle defined
- [ ] Database schema complete (9 tables, indexes, JSONB)
- [ ] API design complete (all endpoints)
- [ ] Viewer runtime resolution flow defined
- [ ] Repository structure finalized
- [ ] Phase breakdown with effort estimates
- [ ] Verification plan complete

---

**Status: READY FOR IMPLEMENTATION** 🚀

Approved by: [User]  
Date: April 27, 2026  
Revision: 1.0 (Final)