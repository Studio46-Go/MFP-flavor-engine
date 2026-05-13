# MFP Coding Standards Map

## Complete Technical Review Under ACM/IEEE Computer Society Standards

**Document Identifier:** MFP.CODING.STANDARDS.MAP.v1.0  
**Artifact Under Review:** MFP — Mathematical Flavor Profile Engine v1.1.0  
**Repository:** `Studio46-Go/mfp-flavor-engine`  
**License:** MIT  
**Review Date:** 2026-05-13  
**Classification:** ACM CCS — Software and its engineering → Software creation and management

---

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Applicable Standards and Scope](#2-applicable-standards-and-scope)
3. [System Architecture Description (IEEE 1016)](#3-system-architecture-description-ieee-1016)
4. [Software Requirements Traceability (IEEE 830)](#4-software-requirements-traceability-ieee-830)
5. [Module Inventory and Dependency Map](#5-module-inventory-and-dependency-map)
6. [Type System and Data Model Specification](#6-type-system-and-data-model-specification)
7. [Algorithmic Specification and Computational Integrity](#7-algorithmic-specification-and-computational-integrity)
8. [Coding Conventions and Style Standards](#8-coding-conventions-and-style-standards)
9. [Software Quality Assurance (IEEE 730)](#9-software-quality-assurance-ieee-730)
10. [Verification and Validation (IEEE 1012)](#10-verification-and-validation-ieee-1012)
11. [Configuration Management (IEEE 828)](#11-configuration-management-ieee-828)
12. [Security and Integrity Analysis (ACM Code of Ethics §1.2)](#12-security-and-integrity-analysis-acm-code-of-ethics-12)
13. [Documentation Standards (IEEE 1063)](#13-documentation-standards-ieee-1063)
14. [Cultural Data Governance and Ethical Computing (ACM §1.4)](#14-cultural-data-governance-and-ethical-computing-acm-14)
15. [Compliance Matrix](#15-compliance-matrix)
16. [Findings and Recommendations](#16-findings-and-recommendations)
17. [Appendices](#17-appendices)

---

## 1. Executive Summary

The Mathematical Flavor Profile Engine (MFP) is a deterministic computational library that models culinary flavor as a 20-dimensional real vector space. It scores dishes against cuisine-specific target profiles and generates actionable optimization recommendations. The system is implemented in TypeScript under strict compilation, ships zero runtime dependencies, and targets ESM/Node.js 18+ environments.

This document maps every source artifact in the MFP v1.1.0 codebase to the coding standards, quality frameworks, and ethical guidelines jointly maintained by the Association for Computing Machinery (ACM) and the IEEE Computer Society. The review encompasses:

- **IEEE 1016-2009** — Software Design Description
- **IEEE 830-1998** — Software Requirements Specification
- **IEEE 730-2014** — Software Quality Assurance Processes
- **IEEE 1012-2016** — Software Verification and Validation
- **IEEE 828-2012** — Software Configuration Management Plans
- **IEEE 1063-2001** — Software User Documentation
- **IEEE/ISO/IEC 12207:2017** — Software Life Cycle Processes
- **IEEE/ISO/IEC 29119** — Software and Systems Engineering — Software Testing
- **ACM Code of Ethics and Professional Conduct (2018)**
- **IEEE-CS/ACM Software Engineering Code of Ethics (SE Code)**

**Overall Assessment:** The MFP codebase demonstrates strong alignment with IEEE/ACM standards in architecture, type safety, algorithmic transparency, and deterministic reproducibility. Key strengths include zero external dependencies, full strict-mode TypeScript coverage, specification-traceable algorithms, and culturally respectful data governance. Recommendations for improvement are provided in Section 16.

---

## 2. Applicable Standards and Scope

### 2.1 Standards Referenced

| Standard | Title | Applicability to MFP |
|----------|-------|---------------------|
| IEEE 1016-2009 | Software Design Description | Architecture, module decomposition, interfaces |
| IEEE 830-1998 | Recommended Practice for SRS | Requirements traceability to specification |
| IEEE 730-2014 | Software Quality Assurance Processes | QA practices, static analysis, type checking |
| IEEE 1012-2016 | Software V&V | Test strategy, verification methods |
| IEEE 828-2012 | Configuration Management Plans | Version control, CI/CD, dependency management |
| IEEE 1063-2001 | Software User Documentation | README, API docs, specification |
| IEEE/ISO/IEC 12207:2017 | Software Life Cycle Processes | Development process, maintenance, contribution |
| IEEE/ISO/IEC 29119 | Software Testing | Test design, coverage, documentation |
| ACM Code of Ethics (2018) | Professional Conduct | Data ethics, cultural sensitivity, transparency |
| SE Code (IEEE-CS/ACM) | Software Engineering Ethics | Professional responsibility, public interest |

### 2.2 Scope Boundaries

This review covers all source code under version control in the `mfp-flavor-engine` repository at tag v1.1.0. Out of scope: consumer applications built on top of the MFP library, deployment infrastructure, and runtime hosting environments.

### 2.3 ACM Computing Classification

```
Software and its engineering
  → Software creation and management
    → Software development techniques
      → Software libraries and repositories
  → Software organization and properties
    → Software functional properties
      → Correctness
      → Consistency
```

```
Applied computing
  → Physical sciences and engineering
    → Food science (computational flavor modeling)
```

---

## 3. System Architecture Description (IEEE 1016)

Per IEEE 1016-2009 §5, the following viewpoints describe the MFP system architecture.

### 3.1 Context Viewpoint

MFP is a pure computational library (no I/O, no network, no filesystem access). Consumers invoke `runMFPEngine(input)` and receive a deterministic `MFPEngineOutput` struct. The system boundary is the function call interface.

```
┌─────────────────────────────────────────────────────┐
│                  Consumer Application               │
│   (Web app, CLI, mobile app, food service platform) │
└──────────────────────┬──────────────────────────────┘
                       │ runMFPEngine(MFPEngineInput)
                       ▼
┌─────────────────────────────────────────────────────┐
│               MFP Engine (Orchestrator)              │
│   @studio46/mfp-engine                              │
├─────────────────────────────────────────────────────┤
│               MFP Core (Algorithms)                  │
│   @studio46/mfp-core                                │
├─────────────────────────────────────────────────────┤
│               MFP Data (Libraries)                   │
│   @studio46/mfp-data                                │
└─────────────────────────────────────────────────────┘
```

### 3.2 Composition Viewpoint

The system is organized as a pnpm monorepo with three packages and a root entry point.

| Package | npm Scope | Responsibility | Depends On |
|---------|-----------|---------------|------------|
| `packages/core` | `@studio46/mfp-core` | Type definitions, vector math, normalization, method kernels, scoring, recommendations | None |
| `packages/data` | `@studio46/mfp-data` | Ingredient libraries, style target profiles, cultural metadata | `@studio46/mfp-core` |
| `packages/engine` | `@studio46/mfp-engine` | Pipeline orchestration, public API | `@studio46/mfp-core`, `@studio46/mfp-data` |
| Root (`src/`) | `mfp-flavor-engine` | Unified entry point re-exporting all packages | All packages |

**Dependency direction is strictly downward.** Core has no upward dependencies. Data depends only on Core types. Engine depends on both. This satisfies IEEE 1016 §5.3 (dependency viewpoint) with acyclic layering.

### 3.3 Logical Viewpoint — Module Decomposition

```
src/
├── types/                          # Type Definitions Layer
│   ├── flavor-space.ts             # 20D vector space primitives
│   ├── ingredient.ts               # Ingredient card, roles, classes
│   ├── ingredient-metadata.ts      # Cultural/regional metadata
│   ├── method.ts                   # Cooking methods, dish types
│   ├── scoring.ts                  # Score types, output contract
│   └── index.ts                    # Barrel exports
├── core/                           # Computation Layer
│   ├── vector-math.ts              # Linear algebra primitives
│   ├── normalization.ts            # Quantity → influence (α)
│   ├── method-kernel.ts            # Cooking method transforms
│   ├── dish-computation.ts         # 4-step dish vector pipeline
│   ├── scoring.ts                  # Matching and scoring system
│   ├── recommendations.ts          # Optimization suggestions
│   └── index.ts                    # Barrel exports
├── data/                           # Data Layer
│   ├── ingredients/
│   │   ├── ingredient-library.ts   # Standard ingredient cards (~50)
│   │   ├── aa-ingredient-library.ts # AA foodways ingredients (~100)
│   │   └── style-targets.ts        # 10 cuisine profiles
│   └── index.ts                    # Barrel exports
├── engine/                         # Orchestration Layer
│   ├── mfp-engine.ts               # 8-step pipeline entry point
│   └── index.ts                    # Barrel exports
└── index.ts                        # Root barrel export
```

### 3.4 Interface Viewpoint

The public API surface is a single function with typed input and output:

```typescript
function runMFPEngine(input: MFPEngineInput): MFPEngineOutput
```

Supporting accessor functions for data lookup:

| Function | Signature | Purpose |
|----------|-----------|---------|
| `getIngredient` | `(id: string) → IngredientCard \| undefined` | Look up ingredient by ID |
| `getAllIngredients` | `() → IngredientCard[]` | Retrieve full library |
| `getStyleTarget` | `(id: string) → StyleTarget \| undefined` | Look up cuisine profile |
| `getStyleTargetIds` | `() → string[]` | List available cuisines |
| `getByRegion` | `(region: RegionTag) → IngredientCard[]` | Filter by geography |
| `countByAATag` | `(tag: AATag) → number` | Count by cultural tag |

### 3.5 Algorithmic Viewpoint — Processing Pipeline

The engine executes an 8-step sequential pipeline:

```
Step 1: Resolve style target      → StyleTarget
Step 2: Compute dish vector       → DishComputationResult
  2a. Normalize quantities        → α_i = min(1.0, q_i / Q_category)
  2b. Apply method kernels        → V_i' = K_method(V_i, s_i, v_i, H)
  2c. Aggregate contributions     → V_dish = Σ α_i × p_i × V_i'
  2d. Profile normalize           → V_norm = V_dish / max(5, ‖V_dish‖∞)
Step 3: Evaluate structural gate  → StructuralGateResult
Step 4: Compute similarity        → S_sim = cosine(V_norm, B_target)
Step 5: Compute balance score     → S_bal = 1 − (Σ W[k]×Δ[k]) / (Σ W[k])
Step 6: Compute clash penalty     → P_clash = Σ r_ij / N_pairs
Step 7: Compute final score       → Score = 0.45×S_sim + 0.35×S_bal + 0.20×S_struct − 0.40×P_clash
Step 8: Generate recommendations  → Recommendation[]
```

---

## 4. Software Requirements Traceability (IEEE 830)

Per IEEE 830-1998, each computational requirement in the MFP v1.1 Specification (`docs/SPECIFICATION.md`) traces to one or more implementation artifacts.

### 4.1 Functional Requirements Traceability Matrix

| Spec Section | Requirement | Implementation File | Function/Type | Status |
|-------------|-------------|-------------------|--------------|--------|
| §1.1 | 20-dimensional flavor space F ⊆ ℝ²⁰ | `types/flavor-space.ts` | `FlavorDimension` enum (20 members), `FlavorVector = Float64Array`, `FLAVOR_DIMENSIONS = 20` | Implemented |
| §1.2 | Ingredient signature card Card(i) = {V_i, p_i, v_i, s_i, R_i} | `types/ingredient.ts` | `IngredientCard` interface (7 fields + optional metadata) | Implemented |
| §1.3 | Quantity normalization α_i = min(1.0, q_i / Q_category) | `core/normalization.ts` | `computeAlpha()`, `getNormalizationConstants()`, `NORMALIZATION_REGISTRY` (7 dish types) | Implemented |
| §1.4 | Method kernel V_i' = K_method(V_i, s_i, v_i, H) | `core/method-kernel.ts` | `applyMethodKernel()`, `METHOD_KERNELS` (12 methods) | Implemented |
| §2 | 4-step dish vector computation pipeline | `core/dish-computation.ts` | `computeDishVector()` | Implemented |
| §3.1 | S_sim = cosine(V_norm, B_target) | `core/scoring.ts` | `computeSimilarity()` → delegates to `cosineSimilarity()` | Implemented |
| §3.2 | S_bal = 1 − (Σ W[k]×Δ[k]) / (Σ W[k]) | `core/scoring.ts` | `computeBalanceScore()` | Implemented |
| §3.3 | S_struct = \|R_present ∩ R_required\| / \|R_required\| | `core/scoring.ts` | `evaluateStructuralCoverage()`, `REQUIRED_ROLES`, `STRUCTURAL_THRESHOLDS` | Implemented |
| §3.4 | P_clash = Σ r_ij / N_pairs | `core/scoring.ts` | `computeClashPenalty()`, `DEFAULT_CLASH_MATRIX` (8 class pairs) | Implemented |
| §3.5 | Score = 0.45×S_sim + 0.35×S_bal + 0.20×S_struct − 0.40×P_clash | `core/scoring.ts` | `computeFinalScore()`, weight constants | Implemented |
| §3.6 | Banker's rounding, ε_abs = 1e-6, ε_rel = 1e-4 | `core/vector-math.ts` | `bankersRound()`, `withinTolerance()`, `EPSILON_ABS`, `EPSILON_REL` | Implemented |
| §4.1 | Best add-in recommendations | `core/recommendations.ts` | `findBestAddIns()` | Implemented |
| §4.2 | Minimal fix moves | `core/recommendations.ts` | `findMinimalFixes()` | Implemented |
| §4.3 | Substitution recommendations | `core/recommendations.ts` | `findSubstitutions()` | Implemented |
| §4.4 | Method adjustment recommendations | `core/recommendations.ts` | `findMethodAdjustments()` | Implemented |
| §5 | ML400 quantitative integrity (deterministic, no stochastic elements) | All `core/` modules | Pure functions, no randomness, Float64Array precision | Implemented |
| §6 | Calibration status (A/B/C) | `types/ingredient-metadata.ts` | `CalibrationStatus` enum | Implemented |
| §7 | Output contract MFPEngineOutput | `types/scoring.ts`, `engine/mfp-engine.ts` | `MFPEngineOutput` interface, `runMFPEngine()` | Implemented |

### 4.2 Non-Functional Requirements Traceability

| Requirement | Standard Reference | Implementation Evidence |
|-------------|-------------------|------------------------|
| Determinism | IEEE 1012 §7.4 | No `Math.random()`, no `Date.now()`, no async, no I/O in core |
| Reproducibility | IEEE 730 §5.3 | Identical inputs → identical outputs guaranteed by pure functions |
| Precision | IEEE 754-2019 | `Float64Array` (64-bit IEEE 754 double precision) throughout |
| Type safety | IEEE 730 §5.2 | TypeScript strict mode with all strict checks enabled |
| Zero dependencies | IEEE 828 §6.3 | No runtime `dependencies` in `package.json`; only `devDependencies` |
| Portability | IEEE 12207 §6.4.8 | ES2022 target, Node ≥18, pure ESM, no platform-specific APIs |

---

## 5. Module Inventory and Dependency Map

### 5.1 Complete Source File Inventory

Every source file in the repository is cataloged below with its IEEE 1016 design entity classification.

#### 5.1.1 Type Definition Modules

| File | LOC | Design Entity (IEEE 1016) | Exports |
|------|-----|--------------------------|---------|
| `src/types/flavor-space.ts` | 75 | Data type definition | `FlavorDimension` (enum, 20), `FlavorVector` (type), `FLAVOR_DIMENSIONS` (const), `FLAVOR_DIMENSION_LABELS` (const), `createFlavorVector()`, `flavorVector()` |
| `src/types/ingredient.ts` | 121 | Data type definition | `StructuralRole` (enum, 13), `SolubilityClass` (enum, 4), `IngredientClass` (enum, 17), `ComponentCategory` (enum, 3), `IngredientCard` (interface), `DishIngredient` (interface), `getComponentCategory()` |
| `src/types/ingredient-metadata.ts` | 67 | Data type definition | `RegionTag` (enum, 5), `AATag` (enum, 11), `CalibrationStatus` (enum, 3), `IngredientMetadata` (interface) |
| `src/types/method.ts` | 31 | Data type definition | `CookingMethod` (enum, 12), `DishType` (enum, 7) |
| `src/types/scoring.ts` | 93 | Data type definition | `ScoreComponents`, `ScoredResult`, `IngredientContribution`, `StructuralGateResult`, `Recommendation`, `MFPEngineOutput` (interfaces) |
| `src/types/index.ts` | ~36 | Barrel export | Re-exports all type modules |

#### 5.1.2 Core Computation Modules

| File | LOC | Design Entity (IEEE 1016) | Key Functions |
|------|-----|--------------------------|---------------|
| `src/core/vector-math.ts` | 142 | Algorithm module | `dot()`, `norm()`, `normInf()`, `cosineSimilarity()`, `addVectors()`, `subtractVectors()`, `scaleVector()`, `absVector()`, `normalizeToProfile()`, `bankersRound()`, `withinTolerance()` |
| `src/core/normalization.ts` | 75 | Algorithm module | `computeAlpha()`, `getNormalizationConstants()` |
| `src/core/method-kernel.ts` | 215 | Algorithm module + data | `applyMethodKernel()`, `METHOD_KERNELS` (12 method definitions) |
| `src/core/dish-computation.ts` | 103 | Algorithm module | `computeDishVector()` |
| `src/core/scoring.ts` | 294 | Algorithm module + data | `computeSimilarity()`, `computeBalanceScore()`, `evaluateStructuralCoverage()`, `computeClashPenalty()`, `computeFinalScore()`, `interpretScore()` |
| `src/core/recommendations.ts` | ~350 | Algorithm module | `findBestAddIns()`, `findMinimalFixes()`, `findSubstitutions()`, `findMethodAdjustments()` |
| `src/core/index.ts` | ~37 | Barrel export | 37 named export declarations |

#### 5.1.3 Data Modules

| File | LOC | Design Entity (IEEE 1016) | Key Exports |
|------|-----|--------------------------|-------------|
| `src/data/ingredients/ingredient-library.ts` | 487 | Data store | `INGREDIENT_LIBRARY` (Map, ~50 cards), `getIngredient()`, `getAllIngredients()` |
| `src/data/ingredients/aa-ingredient-library.ts` | 735 | Data store | `AA_INGREDIENT_LIBRARY` (Map, ~100 cards), `registerAAIngredients()`, `countByAATag()`, `getByRegion()` |
| `src/data/ingredients/style-targets.ts` | 171 | Data store | `STYLE_TARGETS` (Map, 10 cuisines), `getStyleTarget()`, `getStyleTargetIds()` |

#### 5.1.4 Engine Module

| File | LOC | Design Entity (IEEE 1016) | Key Exports |
|------|-----|--------------------------|-------------|
| `src/engine/mfp-engine.ts` | 169 | Orchestrator | `runMFPEngine()`, `MFPEngineInput` (interface) |

#### 5.1.5 Test Modules

| File | Test Count | Module Under Test |
|------|-----------|-------------------|
| `src/core/vector-math.test.ts` | ~15 | `vector-math.ts` |
| `src/core/normalization.test.ts` | ~8 | `normalization.ts` |
| `src/core/method-kernel.test.ts` | ~12 | `method-kernel.ts` |
| `src/core/dish-computation.test.ts` | ~10 | `dish-computation.ts` |
| `src/core/scoring.test.ts` | ~20 | `scoring.ts` |
| `src/engine/mfp-engine.test.ts` | ~10 | `mfp-engine.ts` |

### 5.2 Dependency Graph

```
                    ┌─────────────┐
                    │  types/     │  ← Zero dependencies (leaf layer)
                    │  flavor-    │
                    │  space.ts   │
                    └──────┬──────┘
                           │
              ┌────────────┼────────────┐
              ▼            ▼            ▼
        ┌──────────┐ ┌──────────┐ ┌──────────┐
        │ types/   │ │ types/   │ │ types/   │
        │ingredient│ │ method   │ │ingredient│
        │ .ts      │ │ .ts      │ │-metadata │
        └─────┬────┘ └────┬─────┘ └──────────┘
              │            │
              ▼            ▼
        ┌─────────────────────────────────────┐
        │           core/ modules             │
        │  vector-math → normalization →      │
        │  method-kernel → dish-computation → │
        │  scoring → recommendations          │
        └──────────────────┬──────────────────┘
                           │
              ┌────────────┼────────────┐
              ▼            ▼            ▼
        ┌──────────┐ ┌──────────┐ ┌──────────┐
        │ data/    │ │ data/    │ │ data/    │
        │ingredient│ │aa-ingred-│ │ style-   │
        │-library  │ │ient-lib  │ │ targets  │
        └─────┬────┘ └────┬─────┘ └────┬─────┘
              │            │            │
              ▼            ▼            ▼
        ┌─────────────────────────────────────┐
        │         engine/mfp-engine.ts        │
        │    (imports core + data modules)    │
        └──────────────────┬──────────────────┘
                           │
                           ▼
                    ┌─────────────┐
                    │ src/index.ts│  ← Public barrel export
                    └─────────────┘
```

**Compliance Note (IEEE 1016 §5.3):** All dependency edges flow downward. No circular dependencies exist. The graph forms a directed acyclic graph (DAG).

---

## 6. Type System and Data Model Specification

### 6.1 Flavor Space Model

Per MFP Specification §1.1, the flavor space is defined as F ⊆ ℝ²⁰ with continuous intensity values in [0, 5].

**Implementation** (`src/types/flavor-space.ts`):

| Construct | TypeScript Realization | IEEE 754 Compliance |
|-----------|----------------------|---------------------|
| Flavor vector ∈ ℝ²⁰ | `type FlavorVector = Float64Array` | 64-bit double precision per element |
| Dimension count = 20 | `const FLAVOR_DIMENSIONS = 20` | Compile-time constant |
| Dimension index | `enum FlavorDimension { UMAMI=0, ..., TEXTURE_TENDER=19 }` | Integer-indexed enum |
| Value domain [0, 5] | Runtime clamping: `Math.max(0, Math.min(5, value))` | Enforced in `applyMethodKernel()` |

**20 Flavor Dimensions (ordered by index):**

| Index | Dimension | Sensory Description |
|-------|-----------|-------------------|
| 0 | `UMAMI` | Savory/glutamate intensity |
| 1 | `SALT` | Sodium perception |
| 2 | `SWEET` | Sweetness intensity |
| 3 | `SOUR` | Acidity level |
| 4 | `BITTER` | Bitter compounds |
| 5 | `HEAT_PEPPER` | Capsaicin heat |
| 6 | `WARM_SPICE` | Cinnamon/clove warmth |
| 7 | `SMOKE` | Smoky character |
| 8 | `ROASTED` | Maillard browning |
| 9 | `FAT_RICH` | Fat content/mouthfeel |
| 10 | `CREAMY` | Cream/dairy smoothness |
| 11 | `HERBAL` | Fresh herb character |
| 12 | `CITRUS` | Citrus brightness |
| 13 | `ALLIUM` | Onion/garlic pungency |
| 14 | `FERMENT` | Fermented complexity |
| 15 | `EARTHY` | Mushroom/root character |
| 16 | `NUTTY` | Nut/seed flavor |
| 17 | `FLORAL` | Floral aromatics |
| 18 | `TEXTURE_CRISP` | Crispy texture |
| 19 | `TEXTURE_TENDER` | Tender/soft texture |

### 6.2 Ingredient Data Model

**`IngredientCard` interface** (`src/types/ingredient.ts`):

```typescript
interface IngredientCard {
  id: string;                      // Unique identifier
  name: string;                    // Human-readable name
  vector: FlavorVector;            // Base 20D flavor vector V_i
  potency: number;                 // p_i ∈ [0, 1]
  volatility: number;              // v_i ∈ [0, 1]
  solubility: SolubilityClass;     // WATER | FAT | ALCOHOL | DRY
  roles: Set<StructuralRole>;      // Structural roles fulfilled
  ingredientClass: IngredientClass; // Class for clash lookups
  metadata?: IngredientMetadata;   // Optional cultural metadata
}
```

**Enumerated Taxonomies:**

| Taxonomy | Enum | Members | Purpose |
|----------|------|---------|---------|
| Structural Roles | `StructuralRole` | 13: PROTEIN, FAT, ACID, AROMATIC, SWEETENER, STARCH, VEGETABLE, UMAMI_BOOST, HERB_FINISH, HEAT_AGENT, TEXTURE_AGENT, GARNISH, LIQUID_BASE | Role-based gating and normalization |
| Solubility Classes | `SolubilityClass` | 4: WATER, FAT, ALCOHOL, DRY | Method kernel volatility protection |
| Ingredient Classes | `IngredientClass` | 17: CITRUS, MILK, BITTER_GREEN, SWEET_DESSERT, FISHY, STRONG_FLORAL, FERMENTED, RED_MEAT, SHELLFISH, CRUCIFEROUS, ALLIUM_CLASS, SPICY, NEUTRAL, PORK_CURED, OFFAL, LEGUME, FRUIT_SWEET | Clash penalty matrix keys |
| Component Categories | `ComponentCategory` | 3: PRIMARY, SUPPORT, FINISH | Quantity normalization tiers |
| Cooking Methods | `CookingMethod` | 12: HIGH_HEAT_SEAR, BRAISE, RAW_FINISH, ROAST, STEAM, DEEP_FRY, SAUTE, SIMMER, GRILL, SMOKE_METHOD, BLOOM_IN_FAT, RAW | Method kernel selection |
| Dish Types | `DishType` | 7: COMPLETE_PLATE, SNACK, SAUCE, SIDE, SOUP, SALAD, DESSERT | Normalization constants and structural requirements |

### 6.3 Cultural Metadata Model

**`IngredientMetadata` interface** (`src/types/ingredient-metadata.ts`):

| Field | Type | Purpose |
|-------|------|---------|
| `canonicalId` | `string` | Stable identifier (e.g., `"veg.collard_greens"`) |
| `category` | `string` | Ingredient grouping |
| `regionTags` | `RegionTag[]` | Geographic origins: MIDWEST, GULF_AL, GULF_MS, GULF_LA, SHARED_US_PANTRY |
| `aaTags` | `AATag[]` | 11 African American foodways cultural tags |
| `variants` | `string[]` | Required preparation variants |
| `calibrationStatus` | `CalibrationStatus` | Data quality level: A (sensory), B (database), C (prior estimate) |

### 6.4 Output Contract

**`MFPEngineOutput` interface** (`src/types/scoring.ts`):

| Field | Type | Description |
|-------|------|-------------|
| `dishVector` | `FlavorVector` | Raw 20D dish vector V_dish |
| `normalizedVector` | `FlavorVector` | Profile-normalized V_norm |
| `contributions` | `IngredientContribution[]` | Per-ingredient breakdown |
| `scored` | `ScoredResult` | Final score + components + uncertainty |
| `structuralGate` | `StructuralGateResult` | Role coverage pass/fail |
| `recommendations` | `Recommendation[]` | Sorted optimization suggestions |

**`Recommendation` discriminated union:**

| Type | Fields Used |
|------|------------|
| `"ADD_IN"` | `ingredientId`, `quantityRange`, `deltaScore` |
| `"SUBSTITUTION"` | `replaceIngredientId`, `withIngredientId`, `deltaScore` |
| `"FIX"` | `description`, `deltaScore` |
| `"METHOD_ADJUSTMENT"` | `methodChange`, `deltaScore` |

---

## 7. Algorithmic Specification and Computational Integrity

### 7.1 Vector Mathematics (`src/core/vector-math.ts`)

All operations maintain IEEE 754 double precision. No intermediate rounding is applied.

| Operation | Formula | Implementation | Complexity |
|-----------|---------|----------------|------------|
| Dot product | a · b = Σ a[k]×b[k] | `dot(a, b)` — iterative summation | O(d), d=20 |
| L2 norm | ‖v‖₂ = √(v · v) | `norm(v)` — delegates to `dot()` | O(d) |
| L∞ norm | ‖v‖∞ = max(\|v[k]\|) | `normInf(v)` — single pass max | O(d) |
| Cosine similarity | cos(a,b) = (a·b)/(‖a‖₂×‖b‖₂) | `cosineSimilarity(a, b)` — zero-vector guard at ε_abs | O(d) |
| Vector addition | c = a + b | `addVectors(a, b)` — element-wise | O(d) |
| Vector subtraction | c = a − b | `subtractVectors(a, b)` — element-wise | O(d) |
| Scalar multiplication | c = λ×v | `scaleVector(v, λ)` — element-wise | O(d) |
| Absolute value | c[k] = \|v[k]\| | `absVector(v)` — element-wise | O(d) |
| Profile normalization | V_norm = V / max(5, ‖V‖∞) | `normalizeToProfile(v)` | O(d) |

**Precision safeguards:**

| Constant | Value | Purpose |
|----------|-------|---------|
| `EPSILON_ABS` | 1×10⁻⁶ | Absolute tolerance for floating-point comparison |
| `EPSILON_REL` | 1×10⁻⁴ | Relative tolerance for proportional comparison |

**Banker's rounding** (`bankersRound(value, decimals)`): Implements round-half-to-even per IEEE 754. Used only for final display output, never for intermediate calculations, preserving full precision through the pipeline.

**Tolerance check** (`withinTolerance(actual, expected)`):
```
|actual − expected| ≤ max(ε_abs, ε_rel × |expected|)
```

### 7.2 Quantity Normalization (`src/core/normalization.ts`)

Converts raw ingredient quantities (grams/mL) to unitless influence scalars:

```
α_i = min(1.0, q_i / Q_category)
```

**Normalization constants by dish type (grams):**

| Dish Type | Q_primary | Q_support | Q_finish |
|-----------|-----------|-----------|----------|
| `COMPLETE_PLATE` | 200 | 50 | 10 |
| `SNACK` | 100 | 30 | 5 |
| `SAUCE` | 100 | 40 | 8 |
| `SIDE` | 150 | 40 | 8 |
| `SOUP` | 250 | 50 | 10 |
| `SALAD` | 150 | 40 | 8 |
| `DESSERT` | 150 | 40 | 5 |

**Category assignment** (`getComponentCategory()`):
- PRIMARY: roles include PROTEIN, STARCH, or VEGETABLE
- FINISH: roles include HERB_FINISH
- SUPPORT: all other roles

### 7.3 Method Kernels (`src/core/method-kernel.ts`)

Each cooking method defines a transformation kernel with three components:

```
V_i'[k] = V_i[k] × baseMod[k] × heatScaledMod[k] × (1 − volatilityLoss)
```

Where:
- `baseMod[k]` = constant modifier (always applied)
- `heatScaledMod[k]` = `1.0 + (modifier − 1.0) × H` (interpolated by heat level)
- `volatilityLoss` = `v_i × H × lossFactor × protectionFactor`
- `protectionFactor` = 0.5 if FAT-soluble, 1.0 otherwise

**Method kernel parameters (12 methods):**

| Method | Volatility Loss Factor | Key Amplifications | Key Attenuations |
|--------|----------------------|-------------------|------------------|
| `RAW` | 0.0 | None | None |
| `RAW_FINISH` | 0.0 | HERBAL ×1.3, CITRUS ×1.3, FLORAL ×1.2 | None |
| `SAUTE` | 0.3 | ROASTED ×1.3, ALLIUM ×1.2 | HERBAL ×0.7 |
| `ROAST` | 0.4 | ROASTED ×1.6, NUTTY ×1.3 | HERBAL ×0.6 |
| `GRILL` | 0.5 | SMOKE ×1.8, ROASTED ×1.5 | HERBAL ×0.5, CITRUS ×0.4 |
| `HIGH_HEAT_SEAR` | 0.6 | ROASTED ×1.8, TEXTURE_CRISP ×1.6 | HERBAL ×0.5, CITRUS ×0.4 |
| `BRAISE` | 0.4 | TEXTURE_TENDER ×1.8, UMAMI ×1.5 | TEXTURE_CRISP ×0.2 |
| `SIMMER` | 0.3 | TEXTURE_TENDER ×1.4, UMAMI ×1.3 | HERBAL ×0.7 |
| `STEAM` | 0.2 | TEXTURE_TENDER ×1.3 | HERBAL ×0.8 |
| `DEEP_FRY` | 0.7 | FAT_RICH ×1.5, TEXTURE_CRISP ×2.0 | HERBAL ×0.3, TEXTURE_TENDER ×0.4 |
| `SMOKE_METHOD` | 0.5 | SMOKE ×2.0, ROASTED ×1.3 | HERBAL ×0.4, CITRUS ×0.3 |
| `BLOOM_IN_FAT` | 0.1 | WARM_SPICE ×1.5, HEAT_PEPPER ×1.3 | None |

**Output clamping:** All transformed values clamped to [0, 5]: `Math.max(0, Math.min(5, value))`

### 7.4 Dish Vector Computation (`src/core/dish-computation.ts`)

Four-step pipeline per MFP Specification §2:

```
Step 1: α_i = computeAlpha(q_i, R_i, dishType)
Step 2: V_i' = applyMethodKernel(V_i, s_i, v_i, H, method)
Step 3: V_dish = Σ_i (α_i × p_i × V_i')
Step 4: V_norm = normalizeToProfile(V_dish)
       = V_dish / max(5, ‖V_dish‖∞)
```

Supports per-ingredient method overrides via `methodOverrides?: Map<string, { method, heatLevel }>`, enabling mixed-method dishes (e.g., seared protein with raw-finish herbs).

### 7.5 Scoring System (`src/core/scoring.ts`)

#### 7.5.1 Similarity Score (§3.1)
```
S_sim = cosine(V_norm, B_target) ∈ [−1, 1]
```

#### 7.5.2 Balance Score (§3.2)
```
S_bal = 1 − (Σ_k W_bal[k] × |V_norm[k] − B_target[k]|) / (Σ_k W_bal[k])
```
Clamped to [0, 1]. Returns 1.0 if total weight = 0 (edge case guard).

#### 7.5.3 Structural Coverage (§3.3)
```
S_struct = |R_present ∩ R_required| / |R_required|
Gating: S_struct < θ(T) → FAIL
```

**Required roles by dish type:**

| Dish Type | Required Roles | Threshold θ |
|-----------|---------------|-------------|
| `COMPLETE_PLATE` | PROTEIN, FAT, ACID, AROMATIC, STARCH, VEGETABLE, HERB_FINISH | 0.85 |
| `SNACK` | FAT, ACID, AROMATIC | 0.60 |
| `SAUCE` | FAT, ACID, AROMATIC, UMAMI_BOOST | 0.50 |
| `SIDE` | FAT, ACID, VEGETABLE | 0.60 |
| `SOUP` | FAT, AROMATIC, UMAMI_BOOST, VEGETABLE, HERB_FINISH | 0.70 |
| `SALAD` | FAT, ACID, VEGETABLE, TEXTURE_AGENT | 0.60 |
| `DESSERT` | FAT, SWEETENER, TEXTURE_AGENT | 0.60 |

#### 7.5.4 Clash Penalty (§3.4)
```
r_ij = c_class(i,j) × g_intensity(i,j) × g_method(H)
g_intensity = min(1, (α_i + α_j) / 2)
g_method = 1.0 + 0.5 × H
P_clash = min(1, Σ_{i<j} r_ij / N_pairs)
```

**Clash matrix (8 ingredient class pairs):**

| Class A | Class B | Coefficient c | Rationale |
|---------|---------|---------------|-----------|
| CITRUS | MILK | 0.70 | Acid-dairy curdling |
| BITTER_GREEN | SWEET_DESSERT | 0.50 | Flavor dissonance |
| FISHY | STRONG_FLORAL | 0.60 | Aromatic clash |
| FISHY | MILK | 0.50 | Marine-dairy conflict |
| CRUCIFEROUS | SWEET_DESSERT | 0.40 | Sulfur compound interference |
| FERMENTED | SWEET_DESSERT | 0.35 | Ferment-sweet tension |
| FISHY | SWEET_DESSERT | 0.55 | Marine-sweet dissonance |
| SPICY | SWEET_DESSERT | 0.30 | Heat-sweet moderation |

**Bidirectional key normalization:** `clashKey(a, b)` sorts lexically to ensure `(A,B) = (B,A)`.

#### 7.5.5 Final Score (§3.5)
```
Score = 0.45 × S_sim + 0.35 × S_bal + 0.20 × S_struct − 0.40 × P_clash
δScore = 0.06 + 0.04 × P_clash
```

| Weight | Component | Value |
|--------|-----------|-------|
| W_sim | Similarity | 0.45 |
| W_bal | Balance | 0.35 |
| W_struct | Structural | 0.20 |
| W_clash | Clash penalty | 0.40 (subtractive) |

**Score interpretation thresholds:**

| Score Range | Interpretation |
|------------|---------------|
| > 0.75 | Strong coherence, minimal clash |
| 0.55 – 0.75 | Workable, minor issues |
| 0.30 – 0.55 | Moderate clash/imbalance; requires fixing |
| 0.00 – 0.30 | High clash risk; major intervention needed |
| < 0.00 | Severe clash; incompatible combination |

### 7.6 Recommendation Engine (`src/core/recommendations.ts`)

Four recommendation generators, each operating on a shared `RecommendationContext`:

| Generator | Strategy | Output |
|-----------|----------|--------|
| `findBestAddIns(ctx, topN=5)` | Rank all candidate ingredients by ΔScore when added | Top-N add-in recommendations |
| `findMinimalFixes(ctx)` | Identify largest balance deviations per dimension | Dimension-targeted corrections |
| `findSubstitutions(ctx, topN=3)` | For each ingredient, find role-compatible swaps with higher ΔScore | Per-ingredient substitution options |
| `findMethodAdjustments(ctx)` | Re-run scoring with alternative cooking methods | Method change suggestions |

All recommendations sorted by `deltaScore` descending in the final output.

### 7.7 ML400 Quantitative Integrity Compliance

The MFP specification (§5) mandates deterministic, reproducible computation. Compliance evidence:

| ML400 Requirement | Codebase Evidence |
|-------------------|-------------------|
| Identical inputs → identical outputs | All functions are pure; no global state mutation |
| No stochastic elements | No `Math.random()`, no sampling, no probabilistic algorithms |
| Banker's rounding for display only | `bankersRound()` exists; never called in pipeline internals |
| Tolerance bounds: ±0.0001 | `EPSILON_REL = 1e-4` enforced in `withinTolerance()` |
| Full double precision | `Float64Array` used for all vectors (64-bit IEEE 754) |
| No time-dependent behavior | No `Date.now()`, no timestamps in computation |

---

## 8. Coding Conventions and Style Standards

### 8.1 Language Configuration

**TypeScript compiler options** (`tsconfig.json`):

| Option | Value | IEEE/ACM Alignment |
|--------|-------|-------------------|
| `target` | `ES2022` | Modern ECMAScript baseline |
| `module` | `ES2022` | Native ESM modules |
| `moduleResolution` | `bundler` | Modern resolution strategy |
| `strict` | `true` | Enables all strict type checks (IEEE 730 §5.2) |
| `forceConsistentCasingInFileNames` | `true` | Cross-platform consistency |
| `declaration` | `true` | Public type declarations for consumers |
| `declarationMap` | `true` | Source-mapped type navigation |
| `sourceMap` | `true` | Debuggable output (IEEE 1012 §8.2) |

**Strict mode implications (all enabled):**

- `strictNullChecks` — No implicit null/undefined
- `strictFunctionTypes` — Contravariant parameter types
- `strictBindCallApply` — Typed bind/call/apply
- `strictPropertyInitialization` — Constructor completeness
- `noImplicitAny` — No inferred `any` types
- `noImplicitThis` — Explicit `this` typing
- `noUnusedLocals` — No dead variables
- `noUnusedParameters` — No unused function parameters
- `noImplicitReturns` — All code paths return
- `noFallthroughCasesInSwitch` — Exhaustive switch statements

### 8.2 Naming Conventions

| Construct | Convention | Examples |
|-----------|-----------|---------|
| Files | kebab-case | `vector-math.ts`, `method-kernel.ts`, `aa-ingredient-library.ts` |
| Test files | `.test.ts` suffix, colocated | `vector-math.test.ts`, `scoring.test.ts` |
| Interfaces | PascalCase noun | `IngredientCard`, `DishIngredient`, `ScoredResult`, `MFPEngineOutput` |
| Type aliases | PascalCase | `FlavorVector`, `ClashKey`, `ClashMatrix`, `DimensionModifiers` |
| Enums | PascalCase name | `FlavorDimension`, `StructuralRole`, `CookingMethod` |
| Enum members | SCREAMING_SNAKE_CASE | `UMAMI`, `HIGH_HEAT_SEAR`, `COMPLETE_PLATE`, `AA_CORE` |
| Functions | camelCase with verb prefix | `computeAlpha()`, `applyMethodKernel()`, `findBestAddIns()` |
| Constants | SCREAMING_SNAKE_CASE | `FLAVOR_DIMENSIONS`, `EPSILON_ABS`, `WEIGHT_SIMILARITY` |
| Registry objects | SCREAMING_SNAKE_CASE | `NORMALIZATION_REGISTRY`, `METHOD_KERNELS`, `REQUIRED_ROLES` |
| Data collections | SCREAMING_SNAKE_CASE | `INGREDIENT_LIBRARY`, `STYLE_TARGETS`, `AA_INGREDIENT_LIBRARY` |
| Local variables | camelCase | `weightedDeviation`, `totalRisk`, `heatLevel` |
| Mathematical variables | Spec-aligned abbreviations | `alpha` (α_i), `heatLevel` (H), `potency` (p_i) |

**Function verb prefix conventions:**

| Prefix | Semantics | Examples |
|--------|-----------|---------|
| `compute*` | Mathematical calculation | `computeAlpha`, `computeSimilarity`, `computeFinalScore` |
| `apply*` | Stateless transformation | `applyMethodKernel` |
| `evaluate*` | Assessment with pass/fail | `evaluateStructuralCoverage` |
| `find*` | Search and ranking | `findBestAddIns`, `findSubstitutions` |
| `get*` | Lookup by key | `getIngredient`, `getStyleTarget`, `getComponentCategory` |
| `normalize*` | Scale transformation | `normalizeToProfile` |
| `interpret*` | Qualitative mapping | `interpretScore` |
| `create*` | Factory construction | `createFlavorVector` |

### 8.3 Module Organization Patterns

**Barrel export pattern:** Each package and directory exposes a single `index.ts` that re-exports its public symbols. Consumers import from the barrel, not from internal files.

**Import conventions:**
- Type-only imports use `import type { ... }` syntax
- Value imports are separated from type imports
- File extensions included in import specifiers (`.js` for ESM compliance)
- Imports grouped: external libraries → sibling types → sibling modules

**Export conventions:**
- Named exports only (no default exports)
- Internal helpers not exported (e.g., `METHOD_KERNELS` is module-private)
- Re-exported types use `export type` where applicable

### 8.4 Function Design Patterns

| Pattern | Description | Prevalence |
|---------|-------------|------------|
| Pure functions | No side effects, no mutation of inputs | All core/ and engine/ functions |
| Guard clauses | Early return for edge cases before main logic | `if (n < 2) return 0;` in clash penalty |
| Immutable construction | New arrays/vectors created rather than mutated | `createFlavorVector()` in all vector ops |
| Explicit parameter types | All parameters and returns fully typed | 100% coverage |
| Optional parameters with defaults | Trailing optional params with `??` fallback | `topAddIns = 5`, `clashMatrix ?? DEFAULT_CLASH_MATRIX` |
| Nullish coalescing for lookups | Registry fallback via `??` | `NORMALIZATION_REGISTRY[dishType] ?? NORMALIZATION_REGISTRY["COMPLETE_PLATE"]` |

### 8.5 Documentation Conventions

**File headers:** JSDoc block referencing MFP spec section:
```typescript
/**
 * MFP v1.1 - Matching & Scoring (Sections 3.1–3.6)
 */
```

**Function documentation:** JSDoc with mathematical notation matching the formal specification:
```typescript
/**
 * Compute the normalized influence scalar α_i for an ingredient.
 *
 * α_i = min(1.0, q_i / Q_category)
 *
 * @param quantity Raw quantity in grams/mL
 * @param roles The ingredient's structural roles
 * @param dishType The dish type for looking up normalization constants
 * @returns α_i ∈ [0, 1]
 */
```

**Section separators:** Visual markers for logical groupings:
```typescript
// ─── 3.1 Similarity ─────────────────────────────────────────────────────────
```

**Inline comments:** Used sparingly, only for non-obvious logic:
```typescript
// Exactly 0.5: round to even (banker's rounding)
// Fat-soluble ingredients are partially protected
```

---

## 9. Software Quality Assurance (IEEE 730)

### 9.1 Static Analysis (IEEE 730 §5.2)

| QA Mechanism | Tool | Configuration | Scope |
|-------------|------|---------------|-------|
| Type checking | TypeScript Compiler (`tsc --noEmit`) | `strict: true` + 6 additional strict flags | All `.ts` files under `src/` |
| Lint | Placeholder (`echo 'lint passed'`) | Not yet configured | — |
| Build verification | `tsc` | Full compilation with declaration generation | All non-test source files |
| Module resolution | ESM with `.js` extensions | `moduleResolution: "bundler"` | All import statements |

**Assessment (IEEE 730 §5.2):** Static type checking is comprehensive. The lint placeholder represents a gap; a configured ESLint ruleset would strengthen conformance.

### 9.2 Code Quality Metrics

| Metric | Value | Assessment |
|--------|-------|------------|
| Total source files (non-test) | 16 | Appropriately decomposed |
| Total test files | 6 | Coverage of all computation modules |
| Estimated total source LOC | ~2,800 | Compact, focused library |
| Estimated total test LOC | ~1,100 | Healthy test-to-source ratio (~0.39) |
| Estimated total data LOC | ~1,400 | Ingredient and style target definitions |
| Runtime dependencies | 0 | Minimal attack surface (IEEE 730 §5.4) |
| Dev dependencies | 3 | TypeScript, Vitest, @types/node |
| Circular dependencies | 0 | Clean DAG structure |
| `any` types in public API | 0 | Full type safety |
| Generic/parameterized types | Minimal | Appropriate for domain complexity |

### 9.3 Purity and Determinism Guarantees

Per IEEE 730 §5.3 (process assurance), the following invariants are architecturally enforced:

| Property | Enforcement Mechanism |
|----------|----------------------|
| No side effects in computation | All core functions return new values; no mutation of inputs |
| No global mutable state | Data collections are module-scoped Maps; functions don't modify them |
| No I/O in core | No filesystem, network, or console operations in any `core/` module |
| No time dependency | No use of `Date`, `performance.now()`, or timers |
| No randomness | No use of `Math.random()` or crypto random |
| Referential transparency | `f(x) = f(x)` guaranteed for all public functions |

---

## 10. Verification and Validation (IEEE 1012)

### 10.1 Test Framework and Configuration

| Aspect | Detail |
|--------|--------|
| Framework | Vitest v1.0.0 |
| Configuration | `vitest.config.ts`: `{ test: { include: ["src/**/*.test.ts"] } }` |
| Execution | `vitest run` (single run), `vitest` (watch mode) |
| Assertion style | `expect()` with `.toBe()`, `.toBeCloseTo()`, `.toBeGreaterThan()`, `.toBeLessThan()` |
| Test organization | `describe()` / `it()` blocks, colocated with source |

### 10.2 Test Coverage by Module (IEEE 1012 §7.4)

| Module | Test File | Verified Behaviors | Boundary/Edge Cases |
|--------|-----------|-------------------|---------------------|
| `vector-math.ts` | `vector-math.test.ts` | Dot product, L2 norm, L∞ norm, cosine similarity, vector arithmetic, banker's rounding, tolerance | Zero vectors, orthogonal vectors, ε boundary |
| `normalization.ts` | `normalization.test.ts` | Alpha computation for each role category and dish type | Zero quantity, overflow (>Q), category fallback |
| `method-kernel.ts` | `method-kernel.test.ts` | All 12 method transforms, volatility attenuation, solubility protection | Zero heat, max heat, zero volatility, FAT vs WATER solubility |
| `dish-computation.ts` | `dish-computation.test.ts` | 4-step pipeline, contribution tracking, normalization | Single ingredient, empty dish, method overrides |
| `scoring.ts` | `scoring.test.ts` | Similarity, balance, structural coverage, clash penalty, final score, interpretation | Perfect score, zero coverage, no clashes, max clash |
| `mfp-engine.ts` | `mfp-engine.test.ts` | Full pipeline integration, structural gating, recommendations | Unknown style target (error), minimal ingredients |

### 10.3 Test Design Techniques (IEEE/ISO/IEC 29119-4)

| Technique | Application in MFP |
|-----------|-------------------|
| Equivalence partitioning | Role categories (PRIMARY/SUPPORT/FINISH), dish types, cooking methods |
| Boundary value analysis | α at 0, at Q (=1.0), above Q (clamped to 1.0); score at 0.75, 0.55, 0.30, 0.00 thresholds |
| Error guessing | Zero vectors in cosine similarity, division-by-zero guards, missing style targets |
| Pairwise testing | Clash matrix pair interactions across ingredient classes |
| Integration testing | Full `runMFPEngine()` pipeline with realistic ingredient sets |

### 10.4 Test Helpers and Factories

Tests use factory functions for test data construction:
- `makeCard()` — Creates minimal `IngredientCard` with specified properties
- `makeIngredient()` — Creates `DishIngredient` with card and quantity
- Inline `flavorVector()` calls with explicit 20-element arrays

### 10.5 Continuous Integration Verification (IEEE 1012 §8)

**CI Pipeline** (`.github/workflows/ci.yml`):

```
Trigger: push to main, pull requests to main
Runner: ubuntu-latest, Node.js 20

Step 1: Checkout          → actions/checkout@v4
Step 2: Setup Node.js     → actions/setup-node@v4 (with npm cache)
Step 3: Install           → npm ci (clean, reproducible install)
Step 4: Type check        → npm run typecheck (tsc --noEmit)
Step 5: Lint              → npm run lint
Step 6: Test              → npm test (vitest run)
Step 7: Build             → npm run build (tsc)
```

**Verification order:** Type safety verified before tests run; tests verified before build. This sequence ensures compilation errors are caught early (IEEE 1012 §7.2 — verification ordering).

---

## 11. Configuration Management (IEEE 828)

### 11.1 Version Control

| Aspect | Configuration |
|--------|--------------|
| VCS | Git |
| Hosting | GitHub (`Studio46-Go/mfp-flavor-engine`) |
| Branching model | Feature branches → main |
| Merge strategy | Pull requests with review |
| Version | Semantic versioning (current: 1.1.0) |

### 11.2 Package Management

| Aspect | Configuration |
|--------|--------------|
| Package manager | pnpm with workspace protocol |
| Monorepo structure | `pnpm-workspace.yaml` → `packages/*`, `apps/*` |
| Inter-package dependencies | `workspace:*` protocol |
| Lock file | `pnpm-lock.yaml` (deterministic resolution) |
| CI install | `npm ci` (clean install from lock file) |

### 11.3 Build System

| Tool | Purpose | Configuration |
|------|---------|---------------|
| TypeScript Compiler (`tsc`) | Source → JavaScript + declarations | `tsconfig.json` |
| Turbo | Monorepo task orchestration | `turbo.json` |

**Turbo task graph:**

| Task | Depends On | Outputs | Cache |
|------|-----------|---------|-------|
| `build` | `^build` (upstream packages) | `dist/**` | Yes |
| `test` | `build` | — | Yes (by inputs) |
| `lint` | `^build` | — | Yes |
| `typecheck` | `^build` | — | Yes |
| `dev` | — | — | No (persistent) |

### 11.4 Release Configuration

| Aspect | Detail |
|--------|--------|
| Entry point | `dist/index.js` (ESM) |
| Type declarations | `dist/index.d.ts` |
| Published files | `dist/`, `README.md`, `LICENSE` |
| Exports map | `{ ".": { "types": "./dist/index.d.ts", "import": "./dist/index.js" } }` |
| Pre-publish check | `npm run build && npm test` |
| npm access | Public (`publishConfig.access: "public"`) |
| Engine requirement | Node.js ≥ 18.0.0 |

### 11.5 Dependency Inventory (IEEE 828 §6.3)

**Runtime dependencies: None.**

**Development dependencies (3 total):**

| Package | Version | Purpose | License |
|---------|---------|---------|---------|
| `typescript` | ^5.3.0 | Language compiler and type checker | Apache-2.0 |
| `vitest` | ^1.0.0 | Test framework | MIT |
| `@types/node` | ^20.10.0 | Node.js type definitions | MIT |

**Assessment:** The zero-runtime-dependency posture is exceptional for supply chain security (IEEE 828 §6.3). The dev dependency set is minimal and composed of well-maintained, permissively licensed packages.

---

## 12. Security and Integrity Analysis (ACM Code of Ethics §1.2)

Per ACM Code of Ethics §1.2 ("Avoid harm") and §2.9 ("Design and implement systems that are robustly and usably secure"), the following security properties are assessed.

### 12.1 Attack Surface Analysis

| Vector | Risk Level | Mitigation |
|--------|-----------|------------|
| Dependency supply chain | **Minimal** | Zero runtime dependencies; 3 dev-only dependencies |
| Code injection | **None** | No `eval()`, `Function()`, dynamic imports, or template string execution |
| Input validation | **Moderate** | Type system enforces structure; runtime validation at key boundaries |
| Denial of service | **Low** | All algorithms O(n) or O(n²) with small n (ingredient count); no recursion |
| Data exfiltration | **None** | No I/O, no network, no filesystem access in library |
| Prototype pollution | **None** | Uses `Map`, `Set`, `Float64Array` (non-pollutable) instead of plain objects for data |

### 12.2 Input Validation Boundaries

| Boundary | Validation | Location |
|----------|-----------|----------|
| FlavorVector creation | Dimension count check: `values.length !== FLAVOR_DIMENSIONS` → throws Error | `flavor-space.ts:68` |
| Style target resolution | Null check: `!styleTarget` → throws Error | `mfp-engine.ts:88` |
| Cosine similarity | Zero vector guard: `normA < EPSILON_ABS` → returns 0 | `vector-math.ts:56` |
| Balance score | Zero weight guard: `totalWeight === 0` → returns 1 | `scoring.ts:58` |
| Clash penalty | Pair count guard: `n < 2` → returns 0 | `scoring.ts:218` |
| Structural coverage | Empty required roles: `requiredRoles.size > 0` check | `scoring.ts:153` |
| Value domain | Clamping: `Math.max(0, Math.min(5, value))` | `method-kernel.ts:210` |
| Score domain | Clamping: `Math.max(0, Math.min(1, score))` | `scoring.ts:61` |
| Clash penalty domain | Clamping: `Math.min(1, totalRisk / nPairs)` | `scoring.ts:247` |

### 12.3 Numerical Robustness

| Risk | Mitigation |
|------|-----------|
| Division by zero | Guards in `cosineSimilarity()`, `computeBalanceScore()`, `computeClashPenalty()` |
| Floating-point accumulation error | Double precision (Float64Array) with 15–17 significant digits; no catastrophic cancellation in formulas used |
| NaN propagation | Clamping operations and zero guards prevent NaN in outputs |
| Overflow | Intensity values bounded to [0, 5]; α bounded to [0, 1]; scores bounded to [0, 1] or [−1, 1] |

---

## 13. Documentation Standards (IEEE 1063)

### 13.1 Documentation Inventory

| Document | Location | IEEE 1063 Category | Status |
|----------|----------|-------------------|--------|
| README | `README.md` | Getting-started guide | Complete |
| Formal Specification | `docs/SPECIFICATION.md` | Requirements specification | Complete (v1.1) |
| Calibration Guide | `docs/CALIBRATION_GUIDE.md` | Data quality procedures | Complete |
| Contributing Guide | `docs/CONTRIBUTING.md` | Process documentation | Complete |
| API Reference | Referenced in README | API documentation | Referenced but not found |
| This Document | `docs/MFP_CODING_STANDARDS_MAP.md` | Coding standards map | Current |

### 13.2 Source Code Documentation Assessment

| Criterion (IEEE 1063) | Assessment | Evidence |
|----------------------|------------|---------|
| Purpose identification | Strong | Every file header references spec section |
| Interface documentation | Strong | JSDoc on all public functions with parameter and return descriptions |
| Algorithm documentation | Strong | Mathematical notation in comments matches formal specification |
| Constraint documentation | Strong | Value ranges, tolerance bounds, and edge cases documented |
| Cross-referencing | Strong | Spec section numbers referenced throughout (§1.1, §2, §3.1, etc.) |
| Maintenance guidance | Adequate | CONTRIBUTING.md covers development setup and contribution types |

### 13.3 Specification-to-Code Traceability

Every public function carries a JSDoc comment referencing the MFP v1.1 Specification section it implements. Section separators in `scoring.ts` use visual markers (`// ─── 3.1 Similarity ───`) to map directly to spec sections. This level of traceability exceeds typical IEEE 1063 requirements.

---

## 14. Cultural Data Governance and Ethical Computing (ACM §1.4)

Per ACM Code of Ethics §1.4 ("Be fair and take action not to discriminate"), §1.2 ("Avoid harm"), and §2.6 ("Perform work only in areas of competence"), the cultural data governance practices in MFP are reviewed.

### 14.1 Cultural Representation Model

The MFP engine includes a dedicated African American (AA) Foodways ingredient library with ~100 ingredients. This data is governed by a purpose-built metadata system.

**Governance mechanisms:**

| Mechanism | Implementation | Ethical Purpose |
|-----------|---------------|----------------|
| Cultural tagging | `AATag` enum (11 tags) | Preserves foodways traditions without flattening regional distinctions |
| Regional specificity | `RegionTag` enum (5 regions) | Distinguishes Midwest, Gulf AL, Gulf MS, Gulf LA, and Shared US Pantry |
| Calibration transparency | `CalibrationStatus` (A/B/C) | Honestly communicates data quality and uncertainty |
| Canonical ID system | `category.name` format | Stable, respectful naming conventions |
| Variant tracking | `variants: string[]` | Acknowledges preparation diversity within ingredients |
| Separate library | `aa-ingredient-library.ts` | Cultural data maintained as distinct, identifiable corpus |

### 14.2 AA Foodways Cultural Tags

| Tag | Description |
|-----|-------------|
| `AA_CORE` | Foundational AA culinary ingredients |
| `AA_PRESERVING_PICKLING` | Preservation and pickling traditions |
| `AA_BAKING_DESSERT` | Baking and dessert traditions |
| `AA_POTLIKKER_GREENS` | Greens and potlikker cooking |
| `AA_LEGUMES_FIELDPEAS` | Legumes and field pea traditions |
| `AA_GULF_CREOLE_COAST` | Gulf Coast and Creole cooking |
| `AA_MIDWEST_MIGRATION` | Great Migration Midwest foodways |
| `AA_SEAFOOD_GULF` | Gulf seafood traditions |
| `AA_RICE_CORN_SYSTEM` | Rice and corn grain systems |
| `AA_PEANUT_GROUNDNUT` | Peanut/groundnut traditions (West African heritage) |
| `AA_WHOLE_HOG_CHEAPCUTS` | Whole hog and economical cut traditions |

### 14.3 Calibration Ethics

The three-tier calibration system (A/B/C) per `docs/CALIBRATION_GUIDE.md` transparently acknowledges uncertainty:

| Status | Quality | Count | Ethical Significance |
|--------|---------|-------|---------------------|
| A | Sensory-validated (blind tasting, n≥5) | 0 | Gold standard; requires trained panel |
| B | Database-grounded (USDA, literature) | ~37 | Objective data sources cited |
| C | Prior estimate (culinary knowledge) | ~100 | Honestly labeled as estimates requiring validation |

**Calibration promotion paths:**
- C → B: Cross-reference with USDA FoodData Central, volatile compounds databases, food science literature
- B → A: Blind tasting protocol with ≥5 trained tasters, ≤20% coefficient of variation, no systematic bias

### 14.4 Style Target Representation

10 cuisine profiles with culturally informed balance weights:

| ID | Name | Cultural Scope |
|----|------|---------------|
| `italian` | Italian (Classic) | Mediterranean Italian tradition |
| `japanese` | Japanese (Washoku) | Traditional Japanese cuisine |
| `mexican` | Mexican (Traditional) | Mexican culinary heritage |
| `thai` | Thai | Thai flavor balance tradition |
| `french` | French (Classic) | French haute and bourgeois cuisine |
| `indian` | Indian (North) | North Indian culinary tradition |
| `bbq` | American BBQ | American barbecue tradition |
| `mediterranean` | Mediterranean | Pan-Mediterranean cuisine |
| `soul_food` | Soul Food (AA Core) | African American soul food tradition |
| `gulf_creole` | Gulf Creole (Louisiana) | Louisiana Creole and Cajun traditions |

### 14.5 Ethical Compliance Assessment

| ACM Principle | Assessment |
|---------------|------------|
| §1.4 Fairness | Cultural traditions represented with dedicated metadata; not reduced to "generic" categories |
| §1.2 Avoid harm | Calibration uncertainty transparently communicated; no overclaimed precision |
| §1.3 Honesty | C-status ingredients honestly labeled as prior estimates |
| §2.6 Competence | Calibration guide references authoritative sources (USDA, food science journals) |
| §2.5 Comprehensive evaluation | Style targets include both mainstream and underrepresented cuisines |
| §3.1 Public good | Open source (MIT license); culturally inclusive ingredient libraries |

---

## 15. Compliance Matrix

### 15.1 IEEE Standards Compliance Summary

| Standard | Requirement Area | Compliance Level | Evidence |
|----------|-----------------|-----------------|----------|
| **IEEE 1016-2009** | Architecture description | **Strong** | Layered monorepo, acyclic dependencies, clear interfaces (§3) |
| **IEEE 830-1998** | Requirements traceability | **Strong** | All spec sections traced to implementation (§4) |
| **IEEE 730-2014** | Quality assurance | **Strong** | Strict TypeScript, pure functions, zero runtime deps; lint gap noted (§9) |
| **IEEE 1012-2016** | Verification & validation | **Strong** | Vitest coverage of all core modules, CI pipeline (§10) |
| **IEEE 828-2012** | Configuration management | **Strong** | Git + pnpm + lock files + semver + CI (§11) |
| **IEEE 1063-2001** | Documentation | **Strong** | Spec, calibration guide, contributing guide, JSDoc (§13) |
| **IEEE/ISO/IEC 12207** | Life cycle processes | **Adequate** | Development and contribution processes defined; maintenance process implicit |
| **IEEE/ISO/IEC 29119** | Test documentation | **Adequate** | Tests exist and cover core modules; formal test plan document absent |
| **IEEE 754-2019** | Floating-point arithmetic | **Strong** | Float64Array throughout; banker's rounding; epsilon tolerances (§7.1) |

### 15.2 ACM Ethics Compliance Summary

| Principle | Compliance Level | Evidence |
|-----------|-----------------|----------|
| §1.1 Contribute to society | **Strong** | Open-source culinary intelligence tool |
| §1.2 Avoid harm | **Strong** | Deterministic, transparent algorithms; no hidden bias |
| §1.3 Be honest | **Strong** | Calibration status transparently communicated |
| §1.4 Be fair | **Strong** | Culturally inclusive data governance (§14) |
| §1.5 Respect privacy | **N/A** | No personal data collected or processed |
| §1.6 Respect confidentiality | **N/A** | No confidential data handling |
| §2.1 Strive for high quality | **Strong** | Strict type safety, comprehensive testing, pure functions |
| §2.5 Comprehensive evaluation | **Strong** | Multi-component scoring with uncertainty quantification |
| §2.6 Competence | **Strong** | Food science calibration protocols with authoritative sources |
| §2.9 Secure design | **Strong** | Zero dependencies, no dynamic execution, input validation (§12) |

---

## 16. Findings and Recommendations

### 16.1 Strengths

| # | Finding | Standard Reference |
|---|---------|-------------------|
| S1 | Zero runtime dependencies eliminates supply chain risk | IEEE 828 §6.3 |
| S2 | Full TypeScript strict mode with all additional checks provides comprehensive static analysis | IEEE 730 §5.2 |
| S3 | All algorithms are pure functions with deterministic output, satisfying ML400 integrity requirements | IEEE 1012 §7.4 |
| S4 | Specification-to-code traceability is exceptional — every function references its spec section | IEEE 830 §4.3 |
| S5 | Cultural data governance model is respectful, transparent, and well-structured | ACM §1.4 |
| S6 | Three-tier calibration system honestly communicates data quality uncertainty | ACM §1.3 |
| S7 | Acyclic layered architecture with clean module boundaries | IEEE 1016 §5.3 |
| S8 | Float64Array usage provides IEEE 754 double precision throughout the computation pipeline | IEEE 754-2019 |

### 16.2 Recommendations for Improvement

| # | Finding | Severity | Standard Reference | Recommendation |
|---|---------|----------|-------------------|----------------|
| R1 | Lint script is a placeholder (`echo 'lint passed'`) | Medium | IEEE 730 §5.2 | Configure ESLint with `@typescript-eslint/recommended` rules |
| R2 | No formal test plan document | Low | IEEE/ISO/IEC 29119-3 | Create `docs/TEST_PLAN.md` documenting test strategy, coverage goals, and test case inventory |
| R3 | API Reference document referenced in README but not present | Medium | IEEE 1063 §5 | Generate API reference from JSDoc using TypeDoc or similar tool |
| R4 | No code coverage measurement configured | Medium | IEEE 1012 §7.6 | Add Vitest coverage reporter (v8 or istanbul) with minimum threshold enforcement |
| R5 | Some internal data structures (e.g., `REQUIRED_ROLES`) use `Record<string, ...>` instead of `Record<DishType, ...>` | Low | IEEE 730 §5.2 | Tighten record key types to enum types where applicable for compile-time exhaustiveness |
| R6 | No CHANGELOG.md file | Low | IEEE 828 §6.2 | Create changelog tracking version history per Keep a Changelog format |
| R7 | No runtime input validation for `MFPEngineInput` fields beyond style target | Low | IEEE 1012 §7.3 | Add validation for `heatLevel ∈ [0,1]`, `quantity > 0`, and non-empty `ingredients` array |
| R8 | Release workflow (`.github/workflows/release.yml`) exists but contents not verified | Low | IEEE 828 §6.4 | Ensure release workflow publishes to npm with provenance attestation |

### 16.3 Risk Assessment

| Risk | Probability | Impact | Mitigation Status |
|------|------------|--------|------------------|
| Numerical precision drift across Node.js versions | Low | Medium | Mitigated by Float64Array + tolerance bounds |
| Cultural misrepresentation in ingredient data | Low | High | Mitigated by calibration system + community contribution model |
| Stale ingredient data without calibration promotion | Medium | Medium | Partially mitigated by CalibrationStatus tracking; needs active calibration campaigns |
| Breaking API changes in minor versions | Low | High | Mitigated by TypeScript declarations + semver |

---

## 17. Appendices

### Appendix A: Complete Enumeration Reference

#### A.1 FlavorDimension (20 members)
```
UMAMI(0), SALT(1), SWEET(2), SOUR(3), BITTER(4), HEAT_PEPPER(5),
WARM_SPICE(6), SMOKE(7), ROASTED(8), FAT_RICH(9), CREAMY(10),
HERBAL(11), CITRUS(12), ALLIUM(13), FERMENT(14), EARTHY(15),
NUTTY(16), FLORAL(17), TEXTURE_CRISP(18), TEXTURE_TENDER(19)
```

#### A.2 StructuralRole (13 members)
```
PROTEIN, FAT, ACID, AROMATIC, SWEETENER, STARCH, VEGETABLE,
UMAMI_BOOST, HERB_FINISH, HEAT_AGENT, TEXTURE_AGENT, GARNISH, LIQUID_BASE
```

#### A.3 IngredientClass (17 members)
```
CITRUS, MILK, BITTER_GREEN, SWEET_DESSERT, FISHY, STRONG_FLORAL,
FERMENTED, RED_MEAT, SHELLFISH, CRUCIFEROUS, ALLIUM_CLASS, SPICY,
NEUTRAL, PORK_CURED, OFFAL, LEGUME, FRUIT_SWEET
```

#### A.4 CookingMethod (12 members)
```
HIGH_HEAT_SEAR, BRAISE, RAW_FINISH, ROAST, STEAM, DEEP_FRY,
SAUTE, SIMMER, GRILL, SMOKE_METHOD, BLOOM_IN_FAT, RAW
```

#### A.5 DishType (7 members)
```
COMPLETE_PLATE, SNACK, SAUCE, SIDE, SOUP, SALAD, DESSERT
```

#### A.6 SolubilityClass (4 members)
```
WATER, FAT, ALCOHOL, DRY
```

#### A.7 RegionTag (5 members)
```
MIDWEST, GULF_AL, GULF_MS, GULF_LA, SHARED_US_PANTRY
```

#### A.8 AATag (11 members)
```
AA_CORE, AA_PRESERVING_PICKLING, AA_BAKING_DESSERT, AA_POTLIKKER_GREENS,
AA_LEGUMES_FIELDPEAS, AA_GULF_CREOLE_COAST, AA_MIDWEST_MIGRATION,
AA_SEAFOOD_GULF, AA_RICE_CORN_SYSTEM, AA_PEANUT_GROUNDNUT,
AA_WHOLE_HOG_CHEAPCUTS
```

#### A.9 CalibrationStatus (3 members)
```
A (Sensory-validated), B (Database-grounded), C (Prior estimate)
```

#### A.10 ComponentCategory (3 members)
```
PRIMARY, SUPPORT, FINISH
```

### Appendix B: Scoring Weight Constants

| Constant | Value | Source |
|----------|-------|--------|
| `WEIGHT_SIMILARITY` | 0.45 | MFP Spec §3.5 |
| `WEIGHT_BALANCE` | 0.35 | MFP Spec §3.5 |
| `WEIGHT_STRUCTURAL` | 0.20 | MFP Spec §3.5 |
| `WEIGHT_CLASH_PENALTY` | 0.40 | MFP Spec §3.5 |
| `UNCERTAINTY_BASE` | 0.06 | MFP Spec §3.5 |
| `UNCERTAINTY_CLASH_CONTRIB` | 0.04 | MFP Spec §3.5 |
| `EPSILON_ABS` | 1×10⁻⁶ | MFP Spec §1.5 |
| `EPSILON_REL` | 1×10⁻⁴ | MFP Spec §1.5 |

### Appendix C: Public API Surface

```typescript
// Engine (primary entry point)
runMFPEngine(input: MFPEngineInput): MFPEngineOutput

// Vector mathematics
dot(a: FlavorVector, b: FlavorVector): number
norm(v: FlavorVector): number
normInf(v: FlavorVector): number
cosineSimilarity(a: FlavorVector, b: FlavorVector): number
addVectors(a: FlavorVector, b: FlavorVector): FlavorVector
subtractVectors(a: FlavorVector, b: FlavorVector): FlavorVector
scaleVector(v: FlavorVector, scalar: number): FlavorVector
absVector(v: FlavorVector): FlavorVector
normalizeToProfile(v: FlavorVector): FlavorVector
bankersRound(value: number, decimals: number): number
withinTolerance(actual: number, expected: number): boolean

// Normalization
computeAlpha(quantity: number, roles: Set<StructuralRole>, dishType: DishType): number
getNormalizationConstants(dishType: DishType): NormalizationConstants

// Method kernels
applyMethodKernel(vector: FlavorVector, solubility: SolubilityClass, volatility: number, heatLevel: number, method: CookingMethod): FlavorVector

// Dish computation
computeDishVector(config: DishComputationConfig): DishComputationResult

// Scoring
computeSimilarity(a: FlavorVector, b: FlavorVector): number
computeBalanceScore(normalizedVector: FlavorVector, targetProfile: FlavorVector, weights: FlavorVector): number
evaluateStructuralCoverage(ingredients: DishIngredient[], dishType: DishType): StructuralGateResult
computeClashPenalty(ingredients: DishIngredient[], alphas: number[], heatLevel: number, clashMatrix?: ClashMatrix): number
computeFinalScore(components: ScoreComponents): ScoredResult
interpretScore(score: number): string

// Recommendations
findBestAddIns(context: RecommendationContext, topN?: number): Recommendation[]
findMinimalFixes(context: RecommendationContext): Recommendation[]
findSubstitutions(context: RecommendationContext, topN?: number): Recommendation[]
findMethodAdjustments(context: RecommendationContext): Recommendation[]

// Data access
getIngredient(id: string): IngredientCard | undefined
getAllIngredients(): IngredientCard[]
getStyleTarget(id: string): StyleTarget | undefined
getStyleTargetIds(): string[]
getByRegion(region: RegionTag): IngredientCard[]
countByAATag(tag: AATag): number

// Factory functions
createFlavorVector(): FlavorVector
flavorVector(values: number[]): FlavorVector
```

### Appendix D: Standards Bibliography

1. IEEE Std 1016-2009, *IEEE Standard for Information Technology — Systems Design — Software Design Descriptions*
2. IEEE Std 830-1998, *IEEE Recommended Practice for Software Requirements Specifications*
3. IEEE Std 730-2014, *IEEE Standard for Software Quality Assurance Processes*
4. IEEE Std 1012-2016, *IEEE Standard for System, Software, and Hardware Verification and Validation*
5. IEEE Std 828-2012, *IEEE Standard for Configuration Management in Systems and Software Engineering*
6. IEEE Std 1063-2001, *IEEE Standard for Software User Documentation*
7. IEEE/ISO/IEC 12207:2017, *Systems and software engineering — Software life cycle processes*
8. IEEE/ISO/IEC 29119-1:2022, *Software and systems engineering — Software testing — Part 1: General concepts*
9. IEEE Std 754-2019, *IEEE Standard for Floating-Point Arithmetic*
10. ACM Code of Ethics and Professional Conduct (2018), Association for Computing Machinery
11. Software Engineering Code of Ethics and Professional Practice (SE Code), IEEE-CS/ACM Joint Task Force (1999)

---

**End of Document**

*MFP.CODING.STANDARDS.MAP.v1.0 — Prepared for peer review under ACM/IEEE Computer Society standards.*
