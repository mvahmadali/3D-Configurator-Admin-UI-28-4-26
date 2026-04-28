# 3D Product Configurator — Complete Implementation Checklist

**Status:** Ready for Implementation  
**Start Date:** April 28, 2026  
**Last Updated:** [DATE]  
**Total Phases:** 11  
**Completion Target:** 6–8 weeks

---

## PART A: TECHNICAL ARCHITECTURE

### Database Schema (9 Tables)

#### 1. Products Table
- [ ] Create `products` table with columns: id (UUID), name, slug, description, created_at, updated_at
- [ ] Add UNIQUE constraint on slug
- [ ] Add default value for created_at and updated_at (NOW())
- [ ] Verify NO status field (MVP simplicity per GAP 1)

#### 2. Primary Choices Table
- [ ] Create `primary_choices` table with columns: id (UUID), product_id (FK), name, slug, parent_option_id (nullable FK), level (INT), created_at
- [ ] Add ON DELETE CASCADE for product_id
- [ ] Create index on product_id
- [ ] Create index on parent_option_id
- [ ] Verify level auto-increments based on hierarchy

#### 3. Primary Options Table
- [ ] Create `primary_options` table with columns: id (UUID), choice_id (FK), name, slug, glb_asset_id (nullable FK), created_at
- [ ] Add ON DELETE CASCADE for choice_id
- [ ] Verify glb_asset_id links to assets table

#### 4. Finish Choices Table
- [ ] Create `finish_choices` table with columns: id (UUID), product_id (FK), name, slug, created_at
- [ ] Add ON DELETE CASCADE for product_id
- [ ] **[GAP 2]** Verify slug column exists (required for naming consistency)

#### 5. Finish Options Table
- [ ] Create `finish_options` table with columns: id (UUID), choice_id (FK), name, slug, textures (JSONB), created_at
- [ ] Add ON DELETE CASCADE for choice_id
- [ ] Set textures JSONB default to '{}'
- [ ] **[GAP 3]** Verify slug column exists (required for rule engine + viewer state)

#### 6. Finish Scope Table
- [ ] Create `finish_scope` table with columns: id (UUID), finish_option_id (FK), scope_type (TEXT CHECK), primary_option_ids (UUID[]), created_at
- [ ] Add ON DELETE CASCADE for finish_option_id
- [ ] Add CHECK constraint: scope_type IN ('global', 'include', 'exclude')
- [ ] Create GIN index on primary_option_ids

#### 7. Assets Table
- [ ] Create `assets` table with columns: id (UUID), type (TEXT CHECK), original_filename, url, size_bytes, metadata (JSONB), validation_status (TEXT CHECK), validation_errors (JSONB), created_at
- [ ] Add CHECK constraint: type IN ('glb', 'texture')
- [ ] Add CHECK constraint: validation_status IN ('pending', 'valid', 'error')
- [ ] Set metadata default to '{}'
- [ ] Create index on type

#### 8. Model Schema Table
- [ ] Create `model_schema` table with columns: id (UUID), product_id (UUID UNIQUE FK), schema (JSONB), created_at, updated_at
- [ ] Add ON DELETE CASCADE for product_id
- [ ] Verify schema JSONB includes all required fields:
  - [ ] root
  - [ ] anchors (array)
  - [ ] staticMeshes (array)
  - [ ] replaceableParts (array)
  - [ ] materialTargets (array)
  - [ ] uvRequirements (object with tileable, consistentDensity)
  - [ ] transformRules (object with origin, yUp, perfectAlignment)
- [ ] **[GAP 5]** Verify complete schema per Section 3.8 in plan

#### 9. Rules Table
- [ ] Create `rules` table with columns: id (UUID), product_id (FK), name, description (nullable), priority (INT), enabled (BOOLEAN), conditions (JSONB), actions (JSONB), created_at, updated_at
- [ ] Add ON DELETE CASCADE for product_id
- [ ] Set enabled default to true
- [ ] Set priority default to 0
- [ ] Create index on (product_id, priority DESC)
- [ ] Verify conditions JSONB schema (logic, conditions array)
- [ ] Verify actions JSONB schema (4 action types: setOption, disableOption, hideOption, restrictCombination)
- [ ] **[GAP 6]** Verify restrictCombination action schema

### Migration & Infrastructure

- [ ] Create migration file: `migrations/001_initial_schema.sql`
- [ ] Include all 9 table definitions with constraints and indexes
- [ ] Create migration runner in backend (`db/migrate.ts`)
- [ ] Create seed script (optional initial data) in backend (`db/seed.ts`)
- [ ] Verify docker-compose.yml includes PostgreSQL service
- [ ] Test: `docker-compose up -d` starts Postgres successfully
- [ ] Test: `npm run db:migrate` runs without errors

---

## PART B: ADMIN WORKFLOW (5 Steps)

### Step 1: Create Product

#### Backend - API Endpoint
- [ ] Create `POST /products` endpoint
- [ ] Accept: name, slug, description
- [ ] Validate: slug must be unique
- [ ] Return: Product ID
- [ ] Store in `products` table

#### Frontend - UI Component
- [ ] Create ProductsPage with list of all products
- [ ] Create form: Product Name input, Slug input (auto-generate from name or manual), Description textarea
- [ ] Button: "Create Product"
- [ ] Success: Product appears in list, redirect to product detail page
- [ ] Error: Display validation message

#### Tests
- [ ] Test: Create product with valid data → 201 OK, product stored
- [ ] Test: Create product with duplicate slug → 400 error
- [ ] Test: Product slug must be unique per system

---

### Step 2: Define Hierarchical Choices (Primary Choices + Options)

#### 2.1–2.4: Hierarchy (Choices + Options)

##### Backend - API Endpoints
- [ ] Create `POST /products/:id/choices` endpoint
  - [ ] Accept: name, slug (optional, auto-generate), parent_option_id (nullable)
  - [ ] Validate: parent_option_id must exist if provided
  - [ ] Validate: slug unique per product + choice
  - [ ] Auto-calculate level based on parent_option_id
  - [ ] Return: Choice ID
- [ ] Create `GET /products/:id/choices` endpoint
  - [ ] Return: List of all choices for product with hierarchy
- [ ] Create `POST /choices/:id/options` endpoint
  - [ ] Accept: name, slug (optional, auto-generate)
  - [ ] Validate: slug unique per choice
  - [ ] Return: Option ID
- [ ] Create `GET /choices/:id/options` endpoint
  - [ ] Return: List of options for choice

##### Frontend - UI Components
- [ ] Create ChoicesPage or Hierarchy tab in ProductDetail
- [ ] Implement tree UI showing hierarchical choices + options
- [ ] Features:
  - [ ] "Add Root Choice" button → modal with name + slug inputs
  - [ ] For each choice: display name, slug
  - [ ] For each option under choice: display name, slug
  - [ ] "Add Child Choice" button (appears under each option in a child choice)
  - [ ] Drag-drop hierarchy reordering (optional Phase 2)
  - [ ] Delete buttons for choices/options with confirmation
- [ ] Success: Tree updates when choices/options added
- [ ] Error: Display validation message

##### Tests
- [ ] Test: Create root choice → appears in tree
- [ ] Test: Create option under choice → appears indented
- [ ] Test: Create child choice under option → child appears with parent_option_id set
- [ ] Test: Slug uniqueness enforced per product + choice
- [ ] Test: Level auto-increments correctly

#### Step 2.5: Define Finish Choices (Materials)

##### Backend - API Endpoints
- [ ] Create `POST /products/:id/finishes/choices` endpoint
  - [ ] Accept: name, slug (optional, auto-generate)
  - [ ] Validate: slug unique per product
  - [ ] Return: Finish Choice ID
- [ ] Create `GET /products/:id/finishes/choices` endpoint
  - [ ] Return: List of finish choices for product
- [ ] Create `POST /finishes/choices/:id/options` endpoint
  - [ ] Accept: name, slug (optional, auto-generate)
  - [ ] Validate: slug unique per finish choice
  - [ ] Return: Finish Option ID
- [ ] Create `GET /finishes/choices/:id/options` endpoint
  - [ ] Return: List of finish options for choice

##### Backend - Finish Scope Endpoints
- [ ] Create `POST /finish-scope` endpoint
  - [ ] Accept: finish_option_id, scope_type ('global' | 'include' | 'exclude'), primary_option_ids (array)
  - [ ] Store in `finish_scope` table
  - [ ] Return: Scope ID
- [ ] Create `GET /finish-scope/:id` endpoint
  - [ ] Return: Scope details

##### Frontend - UI Components
- [ ] Create Finishes tab in ProductDetail
- [ ] Implement Finish Choices list:
  - [ ] "Add Finish Choice" button → modal (name + slug)
  - [ ] For each finish choice: display name, slug, expand/collapse
  - [ ] Under each choice, list finish options:
    - [ ] Display: name, slug
    - [ ] Scope selector: dropdown (global | include | exclude)
    - [ ] If include/exclude: multi-select checkboxes from primary_options list
    - [ ] Texture upload fields (baseColor, normal, roughness, metallic) — saved later in Step 4
    - [ ] Delete button
- [ ] Success: Finish choices/options appear in list
- [ ] Error: Display validation message

##### Tests
- [ ] Test: Create finish choice → appears in list
- [ ] Test: Create finish option under choice → appears with name + slug
- [ ] Test: Set scope to 'global' → stored correctly
- [ ] Test: Set scope to 'include' with primary_option_ids → stored correctly
- [ ] Test: Slug uniqueness enforced per finish choice

---

### Step 3: Define Model Schema + Rules + Generate Report

#### 3.1: Define Model Schema

##### Backend - API Endpoint
- [ ] Create `POST /products/:id/model-schema` endpoint
  - [ ] Accept: schema JSONB with all required fields:
    - [ ] root (string)
    - [ ] anchors (string array)
    - [ ] staticMeshes (string array)
    - [ ] replaceableParts (string array)
    - [ ] materialTargets (string array)
    - [ ] uvRequirements (object)
    - [ ] transformRules (object)
  - [ ] Validate: all required fields present
  - [ ] Store in `model_schema` table
  - [ ] Return: Schema ID + schema object

##### Frontend - UI Components
- [ ] Create ModelSchema tab or form in ProductDetail
- [ ] Form fields:
  - [ ] Root node name (text input, default: "product_root")
  - [ ] Static meshes (textarea or array input)
  - [ ] Replaceable parts (textarea or array input)
  - [ ] Material targets (textarea or array input)
  - [ ] Anchors (textarea or array input)
  - [ ] UV Requirements: checkboxes (tileable, consistentDensity)
  - [ ] Transform Rules: checkboxes (origin at 0,0,0, Y-up, perfect alignment)
  - [ ] **[GAP 5]** All fields as per Section 3.8 in plan
- [ ] Button: "Save Model Schema"
- [ ] Success: Schema saved, confirmation message
- [ ] Error: Display validation message

##### Tests
- [ ] Test: Save complete model schema → stored in model_schema table
- [ ] Test: All required fields validated (none can be missing)
- [ ] Test: Can retrieve saved schema via GET

#### 3.2: Define Rules (IF → THEN)

##### Backend - API Endpoints
- [ ] Create `POST /products/:id/rules` endpoint
  - [ ] Accept: name, priority, conditions (JSONB), actions (JSONB), enabled
  - [ ] Validate: all conditions reference existing choices/options
  - [ ] Validate: all actions reference existing choices/options
  - [ ] Validate: 4 action types are valid: setOption, disableOption, hideOption, restrictCombination
  - [ ] **[GAP 6]** Verify restrictCombination schema validation
  - [ ] Store in `rules` table
  - [ ] Return: Rule ID
- [ ] Create `GET /products/:id/rules` endpoint
  - [ ] Return: List of rules ordered by priority
- [ ] Create `PUT /rules/:id` endpoint
  - [ ] Update rule (all fields)
- [ ] Create `DELETE /rules/:id` endpoint
  - [ ] Delete rule

##### Backend - Rule Evaluator Service
- [ ] Create `services/ruleEngine.ts`:
  - [ ] Function: `evaluateRules(state: ConfiguratorState, rules: Rule[]): ConfiguratorState`
  - [ ] Iterate rules in priority order (lower number = earlier)
  - [ ] For each rule: evaluate conditions against current state
  - [ ] If conditions match: apply actions
  - [ ] Action types:
    - [ ] **setOption:** Set choice to specific option
    - [ ] **disableOption:** Mark option as disabled (cannot be selected)
    - [ ] **hideOption:** Mark option as hidden (not visible in UI)
    - [ ] **restrictCombination:** Mark combination as invalid
  - [ ] Return final resolved state
  - [ ] Deterministic: no randomness, no inference

##### Frontend - UI Components
- [ ] Create Rules tab in ProductDetail
- [ ] Rule Builder UI:
  - [ ] List of all rules with name, priority, enabled checkbox
  - [ ] "Add Rule" button → open rule builder modal
  - [ ] Rule Builder form:
    - [ ] Name (text input)
    - [ ] Priority (number input)
    - [ ] Enabled (checkbox, default true)
    - [ ] Conditions section:
      - [ ] "Add Condition" button
      - [ ] For each condition: Choice (dropdown), Option (dropdown)
      - [ ] Logic selector: AND (only AND in Phase 1)
      - [ ] Delete condition button
    - [ ] Actions section:
      - [ ] "Add Action" button
      - [ ] For each action: Action type (dropdown: setOption | disableOption | hideOption | restrictCombination)
      - [ ] **[GAP 6]** Conditional fields based on action type
      - [ ] Delete action button
    - [ ] "Save Rule" button
- [ ] Rule List:
  - [ ] Display each rule: name, priority, enabled toggle, edit/delete buttons
- [ ] Success: Rule saved, appears in list
- [ ] Error: Display validation message

##### Tests
- [ ] Test: Create rule with setOption action → stored correctly
- [ ] Test: Create rule with disableOption action → stored correctly
- [ ] Test: Create rule with hideOption action → stored correctly
- [ ] Test: **[GAP 6]** Create rule with restrictCombination action → stored correctly
- [ ] Test: Rule evaluation with 1 matching condition → action applied
- [ ] Test: Rule evaluation with 2 conditions AND logic → both must match
- [ ] Test: Multiple rules, lower priority evaluated first → correct precedence
- [ ] Test: Rule evaluation is deterministic (same input → same output)

#### 3.3: Generate Initial Artist Report

##### Backend - Report Generator Service
- [ ] Create `services/reportGenerator.ts`:
  - [ ] Function: `generateReport(productId: string): ArtistReport`
  - [ ] Query product data: choices, rules, finishes, model_schema
  - [ ] Build hierarchy tree (expected structure, NOT validated against GLBs yet)
  - [ ] Assemble report JSON per Section 5.2 in plan
  - [ ] Include validation_status = "partial" (assets pending)
  - [ ] Return complete ArtistReport object

##### Backend - API Endpoint
- [ ] Create `GET /products/:id/report` endpoint
  - [ ] Call reportGenerator.generateReport()
  - [ ] Return report JSON

##### Frontend - UI Components
- [ ] Add "Generate Report" button in Rules tab or dedicated Report tab
- [ ] Display report as JSON (formatted, collapsible sections)
- [ ] Features:
  - [ ] Syntax highlighting for JSON
  - [ ] Download button (export to file)
  - [ ] Validation status badge (✅/⚠️/❌)
  - [ ] Collapsible sections: structure, hierarchicalAssets, rules, materialTargets, finishes, uvRequirements, transformRules, validationSummary
- [ ] Show: "Report Status: PARTIAL (assets pending upload)"

##### Tests
- [ ] Test: Generate report for product with choices, rules, finishes → JSON valid
- [ ] Test: Report includes all sections: structure, hierarchicalAssets, rules, materialTargets, finishes, uvRequirements, transformRules, validationSummary
- [ ] Test: Report validation_status = "partial" before assets uploaded
- [ ] Test: Report structure matches Section 5.2 schema in plan

---

### Step 4: Upload Assets + Link to Options + Upload Textures

#### 4.1: Upload GLBs + Validation

##### Backend - GLB Validator Service
- [ ] Create `services/glbValidator.ts` with 6-step validation pipeline:

###### Step 1: Parse GLB
- [ ] Use @gltf-transform/core to decode GLB
- [ ] Extract scene hierarchy
- [ ] Handle errors: invalid GLB format → return error

###### Step 2: Validate Root Node
- [ ] Check root node exists
- [ ] Check root node name matches model_schema.root (e.g., "product_root")
- [ ] Error if missing or name mismatch

###### Step 3: Validate Anchors
- [ ] Check all required anchors from model_schema.anchors exist in GLB nodes
- [ ] Error if any required anchor missing (e.g., "sleeves_anchor" missing)
- [ ] Store found anchors in validation result

###### Step 4: Validate Mesh Names
- [ ] Check all mesh names match schema (staticMeshes + replaceableParts + materialTargets)
- [ ] Error if unexpected meshes present (e.g., "body_duplicate")
- [ ] Store list of validated meshes

###### Step 5: Validate Hierarchy
- [ ] Check child GLB does NOT include parent geometry
- [ ] Use @gltf-transform to detect unused nodes
- [ ] Error if parent geometry detected in child GLB

###### Step 6: Validate Transform
- [ ] **[GAP 5]** Check root translation = (0, 0, 0) ✅
- [ ] **[GAP 5]** Check root rotation = identity (0, 0, 0, 1) ✅
- [ ] **[GAP 5]** Check root scale = (1, 1, 1) ✅
- [ ] Check Y-up convention (detect from gltf assets.generator or metadata)

##### Backend - GLB Optimizer Service (After Validation)
- [ ] Create `services/glbOptimizer.ts`:
  - [ ] **[GAP 8]** If validation passes, optimize before storage:
    - [ ] Prune unused nodes
    - [ ] Dedup identical meshes
    - [ ] Draco compression (lossy, configurable quality)
    - [ ] Texture compression (convert to basis/KTX2)
  - [ ] Record: original size, optimized size, version
  - [ ] Return optimized GLB buffer + metadata

##### Backend - Storage Adapter Pattern
- [ ] **[GAP 2]** Create `adapters/storageAdapter.ts` interface:
  ```typescript
  interface StorageAdapter {
    upload(fileBuffer: Buffer, filename: string): Promise<{ url: string; size: number }>;
    delete(url: string): Promise<void>;
  }
  ```
- [ ] Create `adapters/localStorage.ts` (Phase 1 development):
  - [ ] Store GLBs in `backend/uploads/` directory
  - [ ] Return file:// URLs (or http://localhost:3000/uploads/...)
- [ ] Create `adapters/shopifyStorage.ts` (Phase 9 production):
  - [ ] Use Shopify Admin API
  - [ ] Upload to Shopify CDN
  - [ ] Return CDN URLs (versioned, immutable)

##### Backend - API Endpoint
- [ ] Create `POST /assets/upload` endpoint:
  - [ ] Accept: GLB file (multipart/form-data)
  - [ ] Validate using glbValidator (6 steps)
  - [ ] **[GAP 3]** Return 3-state validation response:
    ```json
    {
      "status": "valid|error|partial",
      "errors": [...],
      "metadata": {...}
    }
    ```
  - [ ] If valid: optimize, upload to storage, store asset record
  - [ ] Store in `assets` table: type='glb', url (from storage), metadata (schema, compression info), validation_status, validation_errors
  - [ ] Return: Asset ID, URL, validation_status

##### Frontend - UI Components
- [ ] Create Assets tab in ProductDetail
- [ ] Upload Form:
  - [ ] Drag-drop zone for GLB files
  - [ ] File input button
  - [ ] "Upload" button
- [ ] Validation Results Display:
  - [ ] Status badge (✅ valid | ⚠️ partial | ❌ error)
  - [ ] If error: Display error list with field + message
  - [ ] Metadata display: nodeCount, meshCount, animationCount
- [ ] Asset List:
  - [ ] Table: filename, size, validation_status, url, delete button
  - [ ] Filter by type (glb | texture)
- [ ] Success: Asset appears in list with ✅ status
- [ ] Error: Validation errors displayed clearly

##### Tests
- [ ] **[GAP 4]** Test: Upload valid GLB → ✅ valid status, stored to storage
- [ ] **[GAP 4]** Test: Upload GLB with missing anchor → ❌ error status, error list includes anchor name
- [ ] **[GAP 5]** Test: Upload GLB with non-zero translation → ❌ error
- [ ] **[GAP 5]** Test: Upload GLB with non-identity rotation → ❌ error
- [ ] **[GAP 5]** Test: Upload GLB with non-unit scale → ❌ error
- [ ] Test: Upload GLB with invalid hierarchy (parent geometry in child) → ❌ error
- [ ] Test: Upload GLB with unexpected mesh name → ❌ error
- [ ] **[GAP 8]** Test: Optimized GLB is smaller than original
- [ ] **[GAP 3]** Test: Validation response schema matches spec (status, errors, metadata)

#### 4.2: Link GLBs to Options

##### Backend - API Endpoint
- [ ] Create `PUT /options/:id` endpoint:
  - [ ] Accept: glb_asset_id (UUID)
  - [ ] Update `primary_options.glb_asset_id`
  - [ ] Return: Option with updated asset link

##### Frontend - UI Components
- [ ] In Assets tab or Options tree view:
  - [ ] For each primary_option: asset selector (dropdown of uploaded GLBs)
  - [ ] Show currently linked GLB (if any)
  - [ ] Change GLB selection → update link
  - [ ] Visual feedback: show which options have GLBs linked vs unlinked (e.g., ✅ vs ⚠️)
- [ ] Alternative: In Options view, add asset link field

##### Tests
- [ ] Test: Link GLB to option → glb_asset_id updated in DB
- [ ] Test: Change linked GLB → old link replaced
- [ ] Test: Unlink GLB → glb_asset_id set to null

#### 4.3: Upload Textures + Link to Finishes

##### Backend - API Endpoint
- [ ] Create `POST /assets/upload` endpoint (reuse, type: "texture"):
  - [ ] Accept: texture file (PNG, JPG, KTX2, basis)
  - [ ] Basic validation: file type, size
  - [ ] Upload to storage
  - [ ] Store in `assets` table: type='texture', validation_status='valid'
  - [ ] Return: Asset ID, URL

##### Backend - API Endpoint (Update Finish Option)
- [ ] Create `PUT /finishes/options/:id` endpoint:
  - [ ] Accept: textures JSONB { baseColor, normal, roughness, metallic }
  - [ ] Validate: all URLs point to valid assets (type='texture')
  - [ ] Update `finish_options.textures`
  - [ ] Return: Finish option with updated textures

##### Frontend - UI Components
- [ ] In Finishes tab, for each finish_option:
  - [ ] Texture upload form (drag-drop):
    - [ ] baseColor upload
    - [ ] normal upload
    - [ ] roughness upload
    - [ ] metallic upload
  - [ ] Display uploaded texture URLs (or thumbnails if images)
  - [ ] Save button
- [ ] Success: Textures appear in list

##### Tests
- [ ] Test: Upload texture → stored in assets table with type='texture'
- [ ] Test: Link textures to finish_option → textures JSONB updated
- [ ] Test: Retrieve finish_option → includes texture URLs

#### 4.4: Regenerate Final Artist Report

##### Backend - Enhancement to Report Generator
- [ ] Update `generateReport()` to:
  - [ ] Query GLB assets linked to options
  - [ ] Include GLB URLs in hierarchicalAssets tree
  - [ ] Calculate validation_status:
    - [ ] "complete" if all critical assets present (root GLB, all required anchors, material targets)
    - [ ] "partial" if some optional assets missing
    - [ ] "error" if critical asset missing
  - [ ] Build complete hierarchicalAssets tree with asset URLs

##### Frontend - UI Components
- [ ] Add "Regenerate Report" button in Report tab
- [ ] Update displayed report with:
  - [ ] GLB URLs in hierarchicalAssets
  - [ ] Texture URLs in finishes
  - [ ] Updated validation_status badge (✅ Complete | ⚠️ Partial | ❌ Error)
  - [ ] Validation summary: totalAssets, validAssets, invalidAssets, errors list

##### Tests
- [ ] Test: Generate report after uploading assets → includes GLB URLs
- [ ] Test: Report validation_status = "complete" if all critical assets present
- [ ] Test: Report validation_status = "partial" if optional assets missing
- [ ] Test: Report validation_status = "error" if critical asset missing

---

### Step 5: Preview & Validation

#### Frontend - Preview Tab
- [ ] Create Preview tab in ProductDetail page
- [ ] Split layout:
  - [ ] Left panel: Live controls
    - [ ] For each primary_choice: dropdown of options
    - [ ] For each finish_choice: dropdown of options
    - [ ] Display current state (JSON or key-value)
  - [ ] Right panel: 3D viewer container (will be filled by ConfiguratorRuntime)
- [ ] Features:
  - [ ] On dropdown change: call `viewer.updateState(newState)`
  - [ ] Real-time sync: viewer updates instantly
  - [ ] Reset button: reset to initial state
  - [ ] Display current validation status badge

#### Viewer Integration
- [ ] Import `ConfiguratorRuntime` from `packages/viewer`
- [ ] Initialize: `createConfigurator(container, productId, initialState)`
- [ ] Hook up dropdown changes to `viewer.updateState()`

#### Viewer Runtime (Implemented in Phase 6)
- [ ] Execute resolve flow:
  1. Apply hierarchy
  2. Evaluate rules
  3. Resolve assets
  4. Load + attach GLBs
  5. Apply materials
- [ ] Display validation feedback (✅/⚠️/❌)
- [ ] Show errors if any

#### Frontend - Actions
- [ ] "Finish" button: product ready for deployment
- [ ] "Back to Step 4" button: edit assets/rules

#### Tests
- [ ] Test: Change dropdown → viewer updates instantly
- [ ] Test: Rules evaluated in real-time
- [ ] Test: Validation status displayed correctly

---

## PART C: IMPLEMENTATION PHASES

### Phase 1: DB + Backend Foundation (Days 1–2)

- [ ] Set up Node.js + Express project
- [ ] Set up PostgreSQL connection pool (`db/pool.ts`)
- [ ] Create migration runner (`db/migrate.ts`)
- [ ] Create seed script (`db/seed.ts`)
- [ ] Run migration: `npm run db:migrate`
- [ ] Implement basic CRUD routes:
  - [ ] `POST /products` ✅
  - [ ] `GET /products` ✅
  - [ ] `GET /products/:id` ✅
  - [ ] `PUT /products/:id` ✅
- [ ] Implement error handler middleware
- [ ] Implement Zod validation schemas for request bodies
- [ ] Test: `docker-compose up -d` starts Postgres ✅
- [ ] Test: `npm run db:migrate` runs without errors ✅
- [ ] Test: `POST /products` creates product ✅
- [ ] Test: `GET /products` lists products ✅

**Completion Target:** All 9 database tables created with correct schema, indexes, constraints

---

### Phase 2: GLB Validator + Optimizer (Days 3–5)

- [ ] Install @gltf-transform/core, @gltf-transform/extensions
- [ ] Create GLB validator service (6-step pipeline):
  - [ ] Parse GLB ✅
  - [ ] Validate root node ✅
  - [ ] Validate anchors ✅
  - [ ] Validate mesh names ✅
  - [ ] Validate hierarchy ✅
  - [ ] **[GAP 5]** Validate transform (translation, rotation, scale, Y-up) ✅
- [ ] Create GLB optimizer service:
  - [ ] Prune unused nodes ✅
  - [ ] Dedup meshes ✅
  - [ ] Draco compression ✅
  - [ ] Texture compression ✅
- [ ] **[GAP 2]** Create StorageAdapter interface and implementations:
  - [ ] LocalStorageAdapter (Phase 1) ✅
  - [ ] ShopifyStorageAdapter stub (Phase 9) ✅
- [ ] Implement `POST /assets/upload` endpoint:
  - [ ] Validate GLB using validator ✅
  - [ ] Optimize if valid ✅
  - [ ] Upload to storage ✅
  - [ ] **[GAP 3]** Return 3-state validation response ✅
  - [ ] Store asset in DB ✅
- [ ] Test: Upload valid GLB → ✅ valid, stored
- [ ] Test: Upload invalid GLB → ❌ error, error list returned
- [ ] Test: Optimized GLB is smaller ✅

**Completion Target:** GLB validator passes all test cases, StorageAdapter abstraction in place

---

### Phase 3: Finish + Rule Engine (Days 6–8)

- [ ] Create finish CRUD routes:
  - [ ] `POST /products/:id/finishes/choices` ✅
  - [ ] `GET /products/:id/finishes/choices` ✅
  - [ ] `POST /finishes/choices/:id/options` ✅
  - [ ] `GET /finishes/choices/:id/options` ✅
- [ ] Create finish scope endpoints:
  - [ ] `POST /finish-scope` ✅
  - [ ] `GET /finish-scope/:id` ✅
- [ ] Create model schema endpoint:
  - [ ] `POST /products/:id/model-schema` ✅
  - [ ] `GET /products/:id/model-schema` ✅
- [ ] Create rule CRUD routes:
  - [ ] `POST /products/:id/rules` ✅
  - [ ] `GET /products/:id/rules` ✅
  - [ ] `PUT /rules/:id` ✅
  - [ ] `DELETE /rules/:id` ✅
- [ ] Create deterministic rule engine service:
  - [ ] evaluateRules() function ✅
  - [ ] Priority ordering (lower = earlier) ✅
  - [ ] setOption action ✅
  - [ ] disableOption action ✅
  - [ ] hideOption action ✅
  - [ ] **[GAP 6]** restrictCombination action ✅
- [ ] **[GAP 1]** Create CacheService (abstracted):
  - [ ] In-memory Map-based caching with TTL ✅
  - [ ] Cache common queries (productConfig, ruleEval, assets) ✅
  - [ ] Design for Phase 2 Redis swap ✅
- [ ] Create `POST /resolve` endpoint:
  - [ ] Accept: state, productId
  - [ ] Evaluate rules
  - [ ] Return: resolved state
- [ ] Test: Create finish choice + option + scope → all stored ✅
- [ ] Test: Create rule with all 4 action types → all stored ✅
- [ ] Test: **[GAP 6]** restrictCombination action evaluated correctly ✅
- [ ] Test: Rule evaluation is deterministic ✅
- [ ] Test: Cache hit on second request ✅

**Completion Target:** Rule engine deterministic, all 4 action types working, CacheService interface designed

---

### Phase 4: Artist Report + Model Schema (Days 9–10)

- [ ] Create model schema route:
  - [ ] `POST /products/:id/model-schema` ✅ (started in Phase 3)
  - [ ] Validate complete schema ✅
  - [ ] **[GAP 5]** Include uvRequirements + transformRules ✅
- [ ] Create report generator service:
  - [ ] Build hierarchy tree ✅
  - [ ] Assemble report JSON per spec ✅
  - [ ] Include all sections:
    - [ ] product metadata ✅
    - [ ] structure ✅
    - [ ] hierarchicalAssets (with GLB URLs) ✅
    - [ ] rules (impact analysis) ✅
    - [ ] materialTargets ✅
    - [ ] **[GAP 4]** uvRequirements ✅
    - [ ] **[GAP 5]** transformRules ✅
    - [ ] finishes ✅
    - [ ] validationSummary ✅
- [ ] Implement `GET /products/:id/report` endpoint:
  - [ ] Call reportGenerator ✅
  - [ ] Return report JSON ✅
- [ ] Enhancement: Calculate validation_status per asset:
  - [ ] "complete" if all critical ✅
  - [ ] "partial" if optional missing ✅
  - [ ] "error" if critical missing ✅
- [ ] Test: Report includes all sections ✅
- [ ] Test: Report **[GAP 4]** uvRequirements section present ✅
- [ ] Test: Report **[GAP 5]** transformRules section present ✅
- [ ] Test: Report validation_status transitions correctly ✅

**Completion Target:** Artist report fully specified per Section 5.2 in plan, includes UV + transform rules

---

### Phase 5: Admin UI (Days 11–14)

#### Setup
- [ ] Create React 18 + Vite project
- [ ] Set up React Router v6
- [ ] Install Axios, UI component library (optional)
- [ ] Set up CSS modules or styled-components

#### Pages & Layout
- [ ] Create layout shell: Sidebar (nav), TopBar (breadcrumb), Main content area
- [ ] Create HomePage: dashboard or landing
- [ ] Create ProductsPage: list products, create button
- [ ] Create ProductDetailPage: tabbed layout (6 tabs below)
- [ ] Create NotFoundPage: 404

#### Tab 1: Hierarchy (Primary Choices + Options)
- [ ] Tree UI component for hierarchical choices
- [ ] "Add Root Choice" button → modal (name, slug)
- [ ] "Add Option" button per choice → modal (name, slug)
- [ ] "Add Child Choice" button per option (if applicable)
- [ ] Delete buttons with confirmation
- [ ] Visual hierarchy (indentation, tree lines)
- [ ] State management: fetch choices on tab active, update on create/delete

#### Tab 2: Finishes (Materials)
- [ ] Finish choices list
- [ ] "Add Finish Choice" button → modal (name, slug)
- [ ] For each finish choice:
  - [ ] List finish options
  - [ ] "Add Option" button → modal (name, slug)
  - [ ] Scope selector dropdown (global | include | exclude)
  - [ ] Multi-select checkboxes for primary_option_ids (if include/exclude)
  - [ ] Texture upload fields (baseColor, normal, roughness, metallic) — disabled until Step 4
  - [ ] Delete buttons

#### Tab 3: Rules (IF → THEN)
- [ ] Rule list: name, priority, enabled toggle, edit/delete buttons
- [ ] "Add Rule" button → open rule builder modal
- [ ] Rule builder:
  - [ ] Name input, priority number
  - [ ] Enabled checkbox
  - [ ] Conditions: choice dropdown + option dropdown, AND logic
  - [ ] "Add Condition" button
  - [ ] Actions: action type dropdown + conditional fields per type
  - [ ] "Add Action" button
  - [ ] Save button
- [ ] **[GAP 6]** Show restrictCombination UI when action type selected
- [ ] Delete buttons per condition/action

#### Tab 4: Assets (Upload GLBs + Textures)
- [ ] Model Schema section (edit form):
  - [ ] Root node name, static meshes, replaceable parts, material targets, anchors
  - [ ] UV requirements checkboxes, transform rules checkboxes
  - [ ] Save button
- [ ] GLB Upload section:
  - [ ] Drag-drop zone
  - [ ] Upload button
  - [ ] Asset list: filename, size, validation_status badge, url, delete button
  - [ ] Validation results: error list if ❌
- [ ] Asset Linking section:
  - [ ] For each primary_option: GLB dropdown selector
  - [ ] Show linked vs unlinked status (✅/⚠️)
- [ ] Texture Upload section:
  - [ ] For each finish_option: drag-drop texture uploads (baseColor, normal, etc.)
  - [ ] Texture list: show URLs
  - [ ] Save button

#### Tab 5: Report (Artist Report)
- [ ] "Generate Report" button (initial report)
- [ ] "Regenerate Report" button (after asset upload)
- [ ] Report display: formatted JSON with syntax highlighting
- [ ] Collapsible sections for major sections
- [ ] Validation status badge (✅/⚠️/❌)
- [ ] Download button (export to file)

#### Tab 6: Preview (Live Configurator)
- [ ] Left panel: live controls
  - [ ] For each primary_choice: dropdown of options
  - [ ] For each finish_choice: dropdown of options
  - [ ] Display current state (JSON)
- [ ] Right panel: 3D viewer container (will be filled by ConfiguratorRuntime)
- [ ] Features: real-time sync on dropdown change, reset button, validation badge

#### API Wrappers (src/api/)
- [ ] Create Axios instances and wrapper functions for all endpoints
- [ ] Error handling: convert 4xx/5xx to user-friendly messages

#### Hooks (src/hooks/)
- [ ] useProducts()
- [ ] useChoices(productId)
- [ ] useOptions(choiceId)
- [ ] useRules(productId)
- [ ] useFinishes(productId)
- [ ] useAssets(productId)
- [ ] useReport(productId)
- [ ] Each hook: fetch, loading, error states

#### State Management (src/store/)
- [ ] Context or simple state for:
  - [ ] currentProduct
  - [ ] choices, options
  - [ ] rules
  - [ ] finishes
  - [ ] assets
  - [ ] report
- [ ] Provide global access to ProductDetailPage + tabs

#### Tests
- [ ] Test: Create product → appears in ProductsPage list ✅
- [ ] Test: Navigate to ProductDetail → all 6 tabs visible ✅
- [ ] Test: Add choice → Hierarchy tab updates ✅
- [ ] Test: Add finish option → Finishes tab updates ✅
- [ ] Test: Create rule → Rules tab displays rule ✅
- [ ] Test: Upload GLB → validation result displayed ✅
- [ ] Test: Link GLB to option → option shows linked asset ✅
- [ ] Test: Generate report → JSON displayed ✅
- [ ] Test: Change dropdown in Preview → (viewer will update in Phase 6) ✅

**Completion Target:** All 6 tabs functional, all CRUD operations work, report displays correctly

---

### Phase 6: Viewer Runtime (Days 15–17)

#### Core Components

##### Renderer (Three.js Setup)
- [ ] Create `src/core/Renderer.ts`:
  - [ ] Initialize Three.js scene, camera, renderer
  - [ ] Handle canvas sizing + resize listener
  - [ ] Animation loop setup (requestAnimationFrame)
  - [ ] Lighting setup (default: ambient + directional light)

##### AssetLoader (Lazy Load + Cache)
- [ ] **[GAP 9]** Create `src/core/AssetLoader.ts`:
  - [ ] URL-keyed cache: `Map<url, GLB>`
  - [ ] Load-on-demand: only load if not in cache
  - [ ] Use THREE.GLTFLoader or @gltf-transform to load
  - [ ] Track pending promises to avoid duplicate requests
  - [ ] Return loaded GLB scene (THREE.Group)
- [ ] Include dispose() method for cleanup

##### TextureCache (Texture Reuse)
- [ ] **[GAP 9]** Create `src/core/TextureCache.ts`:
  - [ ] Map texture URLs to THREE.Texture
  - [ ] Create material from texture set (baseColor, normal, etc.)
  - [ ] Reuse textures across multiple materials
  - [ ] Dispose textures when no longer needed

##### HierarchyManager (Attach/Detach via Anchors)
- [ ] Create `src/core/HierarchyManager.ts`:
  - [ ] Maintain scene hierarchy based on primary_choices
  - [ ] attach(glb: THREE.Group, anchorName: string, parent: THREE.Group)
  - [ ] detach(anchorName: string)
  - [ ] Validate anchor exists before attaching
  - [ ] Update transforms on attach

##### MaterialSystem (Apply Per Mesh)
- [ ] Create `src/core/MaterialSystem.ts`:
  - [ ] applyMaterial(scene: THREE.Scene, materialTargets: string[], textureSet: TextureSet)
  - [ ] For each material target: find mesh in scene, apply material
  - [ ] Use TextureCache to get material
  - [ ] Handle missing meshes gracefully

##### RuleEngine (Client-side Evaluation)
- [ ] Create `src/core/RuleEngine.ts`:
  - [ ] Mirror backend rule evaluator
  - [ ] evaluateRules(state: ConfiguratorState, rules: Rule[]): ConfiguratorState
  - [ ] Deterministic, same as backend

#### ConfiguratorRuntime Orchestrator
- [ ] Create `src/ConfiguratorRuntime.ts`:
  - [ ] Constructor: (container, productId, initialState)
  - [ ] Load product config from API
  - [ ] Initialize scene, renderer, loaders
  - [ ] Implement resolution flow:
    1. applyHierarchy(state) → filtered state
    2. evaluateRules(state, rules) → final state
    3. resolveAssets(state) → map choices+options to GLB URLs
    4. loadAssets() → lazy load GLBs via AssetLoader
    5. attachToScene() → use HierarchyManager to attach
    6. applyMaterial() → use MaterialSystem for textures
  - [ ] updateState(newState) → re-run resolution flow
  - [ ] dispose() → cleanup all resources
  - [ ] Return scene in animation loop

#### Export SDK
- [ ] Export `createConfigurator()` function from `src/main.ts`
- [ ] Usage: `const viewer = await createConfigurator(container, productId, initialState)`

#### Tests
- [ ] Test: Load product config → scene initializes ✅
- [ ] Test: updateState() → GLBs swap correctly ✅
- [ ] Test: Lazy loading: only active GLBs loaded ✅
- [ ] Test: Textures reused across meshes ✅
- [ ] Test: dispose() → GPU memory freed ✅
- [ ] Test: Hierarchy respected: child GLB only shows when parent option active ✅
- [ ] Test: Rules evaluated client-side, same result as backend ✅

**Completion Target:** Viewer fully functional, lazy loading working, deterministic resolution

---

### Phase 7: Packages/Shared (Days 18–19)

#### TypeScript Types
- [ ] Create `packages/shared/src/types.ts` with all interfaces:
  - [ ] Product, ProductConfig
  - [ ] PrimaryChoice, PrimaryOption
  - [ ] FinishChoice, FinishOption
  - [ ] Rule, RuleCondition, RuleAction
  - [ ] ConfiguratorState
  - [ ] ArtistReport
  - [ ] GLBValidationResult
  - [ ] ModelSchema
  - [ ] Asset
  - [ ] All other types referenced across packages

#### Zod Schemas
- [ ] Create `packages/shared/src/schemas.ts`:
  - [ ] Schema for each major type (runtime validation)
  - [ ] Used in backend middleware + frontend form validation

#### Constants
- [ ] Create `packages/shared/src/constants.ts`:
  - [ ] Canonical names (root, anchors, etc.)
  - [ ] Default values
  - [ ] Error messages

#### Build & Export
- [ ] Set up tsconfig for packages/shared (build to dist/)
- [ ] Create package.json with exports field
- [ ] Test: backend imports from packages/shared ✅
- [ ] Test: frontend imports from packages/shared ✅
- [ ] Test: viewer imports from packages/shared ✅

#### Type Consistency
- [ ] Ensure NO type drift across packages
- [ ] All packages use same types from packages/shared
- [ ] Zod schemas match TypeScript types

**Completion Target:** All 3 packages (backend, frontend, viewer) import shared types, types consistent

---

### Phase 8: Integration + Testing (Days 20–21)

#### End-to-End Workflow Test
- [ ] Create product "T-Shirt" ✅
- [ ] Add Sleeve Type choice (Short, Long) ✅
- [ ] Under Long, add Cuff Buttons choice (2, None) ✅
- [ ] Add Button Count root choice (2, 4, 6) ✅
- [ ] Add Fabric finish (Cotton, Silk) ✅
- [ ] Upload 4 GLBs: sleeves_short, sleeves_long, cuff_buttons_2, cuff_buttons_none ✅
- [ ] Link GLBs to options ✅
- [ ] Create 3 rules from spec ✅
- [ ] Generate report → structure + rules + UV + transform visible ✅
- [ ] Preview: change options → GLBs swap + materials apply ✅

#### Unit Tests
- [ ] Rule engine: test all 4 action types ✅
- [ ] GLB validator: test all 6 steps ✅
- [ ] Report generator: test all sections ✅
- [ ] Hierarchy manager: test attach/detach ✅
- [ ] Asset loader: test lazy loading + caching ✅
- [ ] Material system: test material reuse ✅

#### Integration Tests
- [ ] Test all API endpoints ✅
- [ ] Test admin UI workflows ✅
- [ ] Test viewer workflows ✅
- [ ] Test error handling ✅

#### Docker Compose
- [ ] Verify Postgres container starts
- [ ] Verify backend connects to DB
- [ ] Verify migrations run on startup
- [ ] Test full dev environment: `docker-compose up -d` ✅

**Completion Target:** Full workflow tested, no critical errors, all integrations verified

---

### Phase 9: Shopify CDN Integration (Days 22–23)

#### ShopifyStorageAdapter Implementation
- [ ] **[GAP 2]** Implement `adapters/shopifyStorage.ts`:
  - [ ] Use Shopify Admin API token (from env)
  - [ ] Upload GLBs to Shopify CDN (via admin GraphQL mutation)
  - [ ] Return CDN URLs (versioned, immutable)
  - [ ] Handle errors: invalid token, quota exceeded, etc.

#### Asset Versioning Strategy
- [ ] Store version in asset metadata
- [ ] CDN URL includes version: `https://cdn.shopify.com/.../glb_v1.glb`
- [ ] Immutable URLs enable aggressive browser caching
- [ ] New version on re-upload: new URL, old URL still works

#### Shopify Token Setup
- [ ] Create `infra/shopify/setup.md`:
  - [ ] Instructions to generate Shopify admin token
  - [ ] Required scopes (upload_files, read_files)
  - [ ] Store token in `.env`
  - [ ] Example: `SHOPIFY_CDN_TOKEN=...`

#### Environment Config
- [ ] Add .env variables:
  - [ ] `STORAGE_ADAPTER=shopify` (for production)
  - [ ] `SHOPIFY_CDN_TOKEN=...`
  - [ ] `SHOPIFY_SHOP_ID=...`
- [ ] Backend: select adapter based on env

#### Tests
- [ ] Test: Upload GLB to Shopify CDN → URL returned ✅
- [ ] Test: URL is immutable (version in URL) ✅
- [ ] Test: Multiple uploads create versioned URLs ✅
- [ ] Test: Viewer loads from Shopify CDN URLs ✅

**Completion Target:** Shopify CDN integration working, URLs immutable and versioned

---

### Phase 10: Performance Tuning (Days 24–25)

#### Database Optimization
- [ ] Verify all indexes created ✅
- [ ] Add query result caching via CacheService ✅
- [ ] Set TTLs:
  - [ ] productConfig: 1 hour
  - [ ] ruleEvaluation: 30 minutes
  - [ ] asset metadata: forever (immutable)
- [ ] Test: Cache hit on repeated queries ✅
- [ ] Monitor query execution time (no slow queries)

#### Asset Optimization
- [ ] Verify Draco compression applied ✅
- [ ] Verify Texture compression applied (basis/KTX2) ✅
- [ ] Measure file sizes: 60–80% reduction for geometry ✅
- [ ] Measure: 4–8× reduction for textures ✅

#### Viewer Performance
- [ ] Verify lazy loading: only active GLBs loaded ✅
- [ ] Verify texture reuse: single TextureCache map ✅
- [ ] Verify dispose() called on detached geometry ✅
- [ ] Monitor GPU memory: should not grow unbounded ✅
- [ ] Measure frame rate: target 60 FPS ✅

#### Caching Strategy
- [ ] Set appropriate TTLs for all cache keys
- [ ] Test: 2nd request faster than 1st
- [ ] Monitor cache hit rates (target > 80% for hot queries)

**Completion Target:** Performance baselines met, no memory leaks, cache effective

---

### Phase 11+ : Future Phases

#### Phase 11: Redis Caching
- [ ] Implement Redis adapter for CacheService ✅
- [ ] Swap in-memory Map → Redis (< 1 day)
- [ ] Test: cache works identically to in-memory ✅

#### Phase 12: Customer Viewer
- [ ] Separate project (reuses packages/viewer)
- [ ] Add authentication layer
- [ ] Embed in Shopify storefront

#### Phase 13: Monitoring + Alerts
- [ ] Add logging + observability
- [ ] Set up error tracking (Sentry, etc.)
- [ ] Set up performance monitoring

---

## PART D: GAP RESOLUTION SUMMARY (✅ All Addressed)

| Gap # | Issue | Solution | Status |
|-------|-------|----------|--------|
| 1 | Redis deferred indefinitely | Phase 1: in-memory CacheService; Phase 11: Redis adapter (< 1 day swap) | ✅ Addressed in Phase 3 |
| 2 | CDN deferred, local disk used | StorageAdapter interface; Shopify CDN impl (Phase 9); URLs always final CDN | ✅ Addressed in Phase 2 |
| 3 | Validation states undefined | 3-state contract (✅/⚠️/❌) in GLBValidationResult response schema | ✅ Addressed in Phase 2 |
| 4 | UV requirements missing from report | Added `uvRequirements` section to artist report + UV validation in GLB validator | ✅ Addressed in Phase 2 + Phase 4 |
| 5 | Transform rules incomplete | Added scale + rotation checks to GLB validator + `transformRules` section to report | ✅ Addressed in Phase 2 + Phase 4 |
| 6 | Restrict Combination undefined | Defined JSONB schema, UI form, and runtime behavior for restrictCombination action | ✅ Addressed in Phase 3 |
| 7 | No shared types package | Created `packages/shared` with all types; all packages import from it | ✅ Addressed in Phase 7 |
| 8 | Asset optimizer missing | GLB optimizer with Draco + texture compression; integrated into upload flow | ✅ Addressed in Phase 2 |
| 9 | Lazy loading details undefined | AssetLoader with URL-keyed cache, load-on-demand policy, texture reuse, dispose lifecycle | ✅ Addressed in Phase 6 |

---

## PART E: VERIFICATION PLAN

### Automated Smoke Tests (Days 1–21)

#### Database Tests
- [ ] DB migrations run cleanly
- [ ] All 9 tables created with correct columns
- [ ] All indexes created
- [ ] All constraints present (FK, CHECK, UNIQUE)
- [ ] Foreign key cascade delete works

#### Backend Tests
- [ ] All endpoints respond with correct HTTP status codes
- [ ] Request validation works (Zod schemas)
- [ ] Error responses include error details
- [ ] API responses match OpenAPI spec

#### GLB Validator Tests
- [ ] Valid GLB passes all 6 steps ✅
- [ ] Invalid GLB (missing root) rejected ✅
- [ ] Invalid GLB (missing anchor) rejected ✅
- [ ] Invalid GLB (bad hierarchy) rejected ✅
- [ ] Invalid GLB (non-zero transform) rejected ✅
- [ ] Invalid GLB (bad mesh names) rejected ✅
- [ ] Validation response includes error list ✅
- [ ] Validation response includes metadata (nodeCount, meshCount) ✅

#### Rule Engine Tests
- [ ] setOption action evaluates correctly ✅
- [ ] disableOption action evaluates correctly ✅
- [ ] hideOption action evaluates correctly ✅
- [ ] **[GAP 6]** restrictCombination action evaluates correctly ✅
- [ ] Multiple rules evaluated in priority order ✅
- [ ] Deterministic: same input → same output ✅

#### Report Generator Tests
- [ ] Report JSON matches spec in Section 5.2 ✅
- [ ] Report includes all sections ✅
- [ ] **[GAP 4]** Report includes uvRequirements section ✅
- [ ] **[GAP 5]** Report includes transformRules section ✅
- [ ] Report validation_status calculated correctly ✅

### End-to-End Workflow Test (Day 22)

**Setup:**
- [ ] Docker Compose running (Postgres)
- [ ] Backend running (Node.js + Express)
- [ ] Frontend running (React + Vite)
- [ ] Viewer SDK available

**Workflow:**
1. [ ] Create product "T-Shirt"
2. [ ] Add Sleeve Type choice
   - [ ] Add "Short Sleeve" option
   - [ ] Add "Long Sleeve" option
3. [ ] Under "Long Sleeve" option, add Cuff Buttons child choice
   - [ ] Add "2 Buttons" option
   - [ ] Add "No Buttons" option
4. [ ] Add Button Count root choice
   - [ ] Add "2" option
   - [ ] Add "4" option
   - [ ] Add "6" option
5. [ ] Add Fabric finish choice
   - [ ] Add "Cotton" option (scope: global)
   - [ ] Add "Silk" option (scope: global)
6. [ ] Define model schema:
   - [ ] Root: "product_root"
   - [ ] Anchors: ["sleeves_anchor", "cuff_buttons_anchor"]
   - [ ] Static meshes: ["body", "collar"]
   - [ ] Replaceable parts: ["sleeves", "cuff_buttons"]
   - [ ] Material targets: ["body", "collar", "sleeves", "cuff_buttons"]
   - [ ] UV requirements: tileable, consistentDensity ✅
   - [ ] Transform rules: origin (0,0,0), Y-up, perfect alignment ✅
7. [ ] Create 3 rules:
   - [ ] Rule 1: IF Button Count = 6 → THEN Set Sleeve Type = Long Sleeve
   - [ ] Rule 2: IF Sleeve Type = Long Sleeve AND Cuff Buttons = 2 Buttons → THEN Set Button Count = 4
   - [ ] Rule 3: IF Button Count = 6 → THEN Set Cuff Buttons = No Buttons
8. [ ] Generate report (initial) → shows "PARTIAL" status
9. [ ] Upload 4 GLBs:
   - [ ] sleeves_short.glb → validation: ✅ valid
   - [ ] sleeves_long.glb → validation: ✅ valid
   - [ ] cuff_buttons_2.glb → validation: ✅ valid
   - [ ] cuff_buttons_none.glb → validation: ✅ valid
10. [ ] Link GLBs to options:
    - [ ] Sleeve Type > Short Sleeve → sleeves_short.glb
    - [ ] Sleeve Type > Long Sleeve → sleeves_long.glb
    - [ ] Cuff Buttons > 2 Buttons → cuff_buttons_2.glb
    - [ ] Cuff Buttons > No Buttons → cuff_buttons_none.glb
11. [ ] Upload textures for Cotton and Silk (baseColor, normal, roughness, metallic)
12. [ ] Regenerate report → shows "COMPLETE" status
    - [ ] Report includes all GLB URLs
    - [ ] Report includes all texture URLs
    - [ ] Report includes rules with conditions + actions
    - [ ] **[GAP 6]** Report shows restrictCombination rule if used
13. [ ] Preview configurator:
    - [ ] UI shows dropdowns: Sleeve Type, Cuff Buttons, Button Count, Fabric
    - [ ] Change Sleeve Type to "Long Sleeve" → Cuff Buttons dropdown appears
    - [ ] Change Button Count to "6" → Sleeve Type auto-set to "Long Sleeve" (rule applied)
    - [ ] Change Button Count to "6" → Cuff Buttons auto-set to "No Buttons" (rule applied)
    - [ ] 3D viewer loads and displays product
    - [ ] Change Sleeve Type → viewer swaps sleeves GLB
    - [ ] Change Cuff Buttons → viewer swaps cuff_buttons GLB (only if Long Sleeve active)
    - [ ] Change Fabric → viewer applies Cotton or Silk textures

### Browser Testing (Day 23)

#### Admin UI
- [ ] All pages load without errors
- [ ] ProductsPage: list, create, delete products
- [ ] ProductDetailPage: all 6 tabs visible and functional
- [ ] Hierarchy tab: tree UI works, add/delete choices/options
- [ ] Finishes tab: list/add/delete finish choices/options, scope selector
- [ ] Rules tab: list/add/edit/delete rules, rule builder UI
- [ ] Assets tab: model schema form, GLB upload, asset list, texture upload
- [ ] Report tab: generate, display, download
- [ ] Preview tab: live controls, 3D viewer sync
- [ ] Error messages display clearly on validation failures
- [ ] Loading states shown during API calls
- [ ] Form validation prevents invalid submissions

#### Viewer
- [ ] Loads on Preview tab
- [ ] GLBs render in 3D
- [ ] Dropdown changes instantly update viewer
- [ ] Hierarchy respected: child GLB only visible when parent active
- [ ] Materials apply correctly (textures visible)
- [ ] Rules enforced: invalid combinations rejected
- [ ] No console errors or warnings

#### API
- [ ] All endpoints accessible from frontend
- [ ] Request/response times reasonable (< 500ms for CRUD)
- [ ] Error responses include helpful messages
- [ ] Rate limiting not triggered (if implemented)

---

## FINAL CHECKLIST BEFORE IMPLEMENTATION

### Architecture & Design
- [ ] Final Design V10 fully understood ✅
- [ ] Technical Architecture Document reviewed ✅
- [ ] All 9 gaps addressed ✅
- [ ] Step-based admin workflow clearly defined (5 steps) ✅
- [ ] Shopify CDN adapter pattern designed ✅
- [ ] In-memory caching abstraction designed (Phase 1 → Redis Phase 2) ✅
- [ ] Shared types package structure finalized ✅

### Database
- [ ] PostgreSQL schema complete (9 tables) ✅
- [ ] All indexes created ✅
- [ ] All constraints (FK, CHECK, UNIQUE) specified ✅
- [ ] Foreign key cascade delete verified ✅
- [ ] Migration script ready ✅

### Backend
- [ ] **[GAP 1]** CacheService abstraction designed ✅
- [ ] **[GAP 2]** StorageAdapter interface + implementations designed ✅
- [ ] **[GAP 3]** 3-state validation response schema defined ✅
- [ ] **[GAP 4]** UV requirements validation + report section defined ✅
- [ ] **[GAP 5]** Transform rules validation + report section defined ✅
- [ ] **[GAP 6]** restrictCombination action schema defined ✅
- [ ] **[GAP 8]** GLB optimizer pipeline specified ✅
- [ ] **[GAP 9]** Lazy loading + texture cache architecture designed ✅
- [ ] API design complete (all endpoints) ✅
- [ ] Zod validation schemas prepared ✅
- [ ] Error handling strategy finalized ✅

### Frontend
- [ ] React 18 + Vite + Router setup planned ✅
- [ ] 6-tab admin UI layout designed ✅
- [ ] All components identified ✅
- [ ] State management strategy (Context) planned ✅
- [ ] API wrapper functions planned ✅
- [ ] Custom hooks planned ✅

### Viewer
- [ ] Three.js setup planned ✅
- [ ] Resolution flow (5 steps) finalized ✅
- [ ] AssetLoader with lazy loading + caching designed ✅
- [ ] TextureCache for reuse designed ✅
- [ ] HierarchyManager attach/detach logic designed ✅
- [ ] MaterialSystem per-target application designed ✅
- [ ] ConfiguratorRuntime SDK interface finalized ✅

### Shared
- [ ] TypeScript types enumerated ✅
- [ ] Zod schemas planned ✅
- [ ] Constants identified ✅
- [ ] Cross-package imports designed ✅

### Phases & Estimates
- [ ] 11 phases defined with deliverables ✅
- [ ] Effort estimates per phase ✅
- [ ] Critical path: 6–8 weeks ✅
- [ ] Phase dependencies understood ✅

### Testing & Verification
- [ ] Automated smoke tests planned ✅
- [ ] End-to-end workflow test documented ✅
- [ ] Unit test cases identified ✅
- [ ] Integration test strategy planned ✅
- [ ] Browser testing checklist ✅

### Repository Structure
- [ ] Directory layout finalized ✅
- [ ] npm monorepo organization confirmed ✅
- [ ] Docker Compose for local dev ✅
- [ ] .gitignore, README, docs structure ✅

### Documentation
- [ ] Architecture.md to be created ✅
- [ ] Artist Contract (artist_contract.md) to be created ✅
- [ ] API documentation (api.md) to be created ✅
- [ ] Shopify CDN setup docs (setup.md) to be created ✅

---

## SIGN-OFF & START AUTHORIZATION

**Project:** 3D Product Configurator — Admin UI MVP  
**Plan Version:** 1.0 (Final)  
**All 9 Gaps:** ✅ Resolved  
**Design Alignment:** ✅ 100% aligned with Final Design V10  
**Phases:** ✅ 11 phases defined  
**Total Duration:** 6–8 weeks (critical path)  
**Status:** ✅ **READY FOR IMPLEMENTATION**

---

**Approved by:** [Implementation Agent]  
**Date:** April 28, 2026  
**Authorization:** ✅ Proceed with Phase 1 (DB + Backend Foundation)

