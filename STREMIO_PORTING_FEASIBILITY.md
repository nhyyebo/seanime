# Feasibility Assessment: Porting Seanime to Support Stremio Addons

## Executive Summary

**Overall Feasibility: MODERATE to HIGH** 

Porting Seanime to support Stremio addons for metadata and streams is **technically feasible** but requires **significant architectural changes**. The existing extension system, metadata provider abstraction, and stream handling infrastructure provide a solid foundation, but the anime-centric design requires careful refactoring.

---

## Current Architecture Analysis

### Strengths (Existing Infrastructure)

1. **Extension System** (`internal/extension/`)
   - Already has a plugin/extension architecture
   - Supports JavaScript/TypeScript extensions via `goja`
   - Has extension types: `onlinestream-provider`, `manga-provider`, `custom-source`
   - Extension bank system for managing multiple providers

2. **Metadata Provider Abstraction** (`internal/api/metadata_provider/`)
   - Abstract `Provider` interface
   - Caching layer (`BoundedCache`)
   - Hook system for extensibility
   - Supports custom sources

3. **Stream Handling** (`internal/onlinestream/`)
   - `Repository` pattern for stream providers
   - Supports multiple video sources per episode
   - Subtitle handling
   - Video source types (MP4, M3U8)

4. **Modern UI** (`seanime-web/`)
   - Next.js/React/TypeScript stack
   - Well-structured component system
   - Already handles multiple media types (anime, manga)

### Challenges (Anime-Centric Design)

1. **Metadata System**
   - Currently uses AniList-specific types (`anilist.BaseAnime`)
   - Metadata provider (`ProviderImpl`) is anime-focused
   - Uses `animap` API for anime metadata
   - Episode structure assumes anime format (episode numbers, seasons)

2. **Database Models**
   - `OnlinestreamMapping` has `AnimeID` field
   - Many models reference `MediaID` which assumes AniList IDs
   - Custom source collections limited to "anime" or "manga"

3. **API Handlers**
   - Many handlers assume anime context
   - Stream fetching tied to anime episode numbers
   - Platform abstraction exists but defaults to AniList

4. **Extension Interface**
   - Current `hibike` extension format differs from Stremio's
   - Stremio uses manifest.json with catalog/stream resources
   - Current extensions use custom JavaScript interfaces

---

## Stremio Addon Architecture

### Stremio Addon Structure

Stremio addons provide:
- **Manifest**: Defines addon metadata, resources (catalog, stream, meta)
- **Catalog**: Browse/discover content (movies, series, TV, etc.)
- **Meta**: Detailed metadata for items
- **Stream**: Video sources for specific content

### Key Differences from Current System

| Aspect | Seanime (Current) | Stremio Addons |
|--------|------------------|----------------|
| **Metadata Source** | AniList + Animap | Addon-specific (TMDB, TVDB, etc.) |
| **Content Types** | Anime (primary) | Movies, Series, TV, Channels |
| **Stream Format** | Custom `VideoSource` | Stremio stream objects |
| **Extension Format** | Custom JavaScript | Manifest.json + resource endpoints |
| **ID System** | AniList IDs | IMDB, TMDB, TVDB IDs |

---

## Required Changes

### 1. Metadata System Refactoring ?? **HIGH EFFORT**

**Current State:**
- `metadata_provider.Provider` is anime-specific
- Uses `metadata.Platform` (AniList, Local)
- Metadata types assume anime structure

**Required Changes:**
```go
// Need to generalize:
type MediaType string
const (
    MediaTypeAnime  MediaType = "anime"
    MediaTypeMovie  MediaType = "movie"
    MediaTypeSeries MediaType = "series"
    MediaTypeTV     MediaType = "tv"
)

// Generalize metadata provider
type Provider interface {
    GetMetadata(mediaType MediaType, id string, source string) (*MediaMetadata, error)
    // ... existing methods
}
```

**Tasks:**
- [ ] Create generalized metadata types (not anime-specific)
- [ ] Abstract away AniList dependencies
- [ ] Create Stremio metadata adapter
- [ ] Update metadata cache to handle multiple media types
- [ ] Refactor `EpisodeMetadata` to generic `MediaItemMetadata`

**Estimated Effort:** 2-3 weeks

---

### 2. Stremio Addon Integration ?? **MODERATE-HIGH EFFORT**

**New Components Needed:**

```go
// internal/stremio/
//   - addon.go          // Stremio addon parser/loader
//   - manifest.go       // Manifest structure
//   - catalog.go        // Catalog resource handler
//   - meta.go           // Meta resource handler
//   - stream.go         // Stream resource handler
//   - client.go         // HTTP client for addon endpoints
```

**Implementation Steps:**
1. Parse Stremio manifest.json format
2. Implement catalog fetching (browse content)
3. Implement meta fetching (item details)
4. Implement stream fetching (video sources)
5. Map Stremio stream format to Seanime's `VideoSource`
6. Handle authentication if addon requires it

**Estimated Effort:** 2-3 weeks

---

### 3. Database Schema Updates ?? **MODERATE EFFORT**

**Current Issues:**
- `OnlinestreamMapping.AnimeID` is anime-specific
- Media IDs assume AniList format
- No support for IMDB/TMDB/TVDB IDs

**Required Changes:**
```go
// Update OnlinestreamMapping
type OnlinestreamMapping struct {
    BaseModel
    Provider      string    `gorm:"column:provider"`
    MediaType     string    `gorm:"column:media_type"`     // "anime", "movie", "series"
    MediaID       int       `gorm:"column:media_id"`        // AniList ID (for anime)
    ExternalID    string    `gorm:"column:external_id"`    // IMDB/TMDB/TVDB ID
    ProviderMediaID string  `gorm:"column:provider_media_id"` // Provider-specific ID
}

// New table for Stremio addons
type StremioAddon struct {
    BaseModel
    ManifestURL   string    `gorm:"column:manifest_url"`
    Name          string    `gorm:"column:name"`
    Version       string    `gorm:"column:version"`
    Resources     []byte    `gorm:"column:resources"` // JSON array
    Enabled       bool      `gorm:"column:enabled"`
}
```

**Estimated Effort:** 1 week

---

### 4. Extension System Unification ?? **MODERATE EFFORT**

**Challenge:** Merge Stremio addons with existing hibike extensions

**Approach:**
- Keep hibike extensions for anime-specific features
- Add Stremio addon type to extension system
- Create unified interface for both types

```go
type ExtensionType string
const (
    TypeStremioAddon Type = "stremio-addon"
    // ... existing types
)

// Adapter pattern
type StremioAddonAdapter struct {
    addon *StremioAddon
}

func (s *StremioAddonAdapter) GetCatalog(...) // Implements unified interface
func (s *StremioAddonAdapter) GetStreams(...) // Implements unified interface
```

**Estimated Effort:** 1-2 weeks

---

### 5. UI Updates ?? **MODERATE EFFORT**

**Required Changes:**
- [ ] Media type selector (Anime/Movies/TV/Series)
- [ ] General media browser (not just anime collection)
- [ ] Stremio addon management UI
- [ ] Update media detail pages to handle multiple types
- [ ] Update player to work with different metadata structures

**Current UI Strengths:**
- Already modular component system
- Supports multiple views
- Good player integration

**Estimated Effort:** 2-3 weeks

---

### 6. API Handler Updates ?? **MODERATE EFFORT**

**Files Requiring Updates:**
- `handlers/anime.go` ? Generalize to `handlers/media.go`
- `handlers/onlinestream.go` ? Support Stremio streams
- `handlers/extensions.go` ? Add Stremio addon management
- `handlers/metadata.go` ? Support multiple metadata sources

**Estimated Effort:** 1-2 weeks

---

## Technical Considerations

### Stremio Addon Format

```json
{
  "id": "com.stremio.example",
  "version": "1.0.0",
  "name": "Example Addon",
  "resources": ["catalog", "meta", "stream"],
  "types": ["movie", "series"],
  "catalogs": [
    {
      "type": "movie",
      "id": "top",
      "name": "Top Movies"
    }
  ],
  "idPrefixes": ["tt"]
}
```

**Resources:**
- `catalog`: Browse content (`/catalog/{type}/{id}.json`)
- `meta`: Item metadata (`/meta/{type}/{id}.json`)
- `stream`: Video sources (`/stream/{type}/{id}.json`)

### Stream Format Mapping

**Stremio Stream:**
```json
{
  "streams": [
    {
      "title": "1080p",
      "url": "https://...",
      "behaviorHints": {...}
    }
  ]
}
```

**Seanime VideoSource:**
```go
type VideoSource struct {
    Server  string
    Headers map[string]string
    URL     string
    Quality string
}
```

**Mapping:** Straightforward conversion needed.

---

## Migration Strategy

### Phase 1: Foundation (Weeks 1-2)
1. Create Stremio addon parser/loader
2. Implement basic catalog/meta/stream fetching
3. Create database migrations
4. Add Stremio addon type to extension system

### Phase 2: Integration (Weeks 3-4)
1. Generalize metadata provider
2. Update stream repository to handle Stremio streams
3. Create media type abstraction
4. Update API handlers

### Phase 3: UI & Polish (Weeks 5-6)
1. Add media type selector
2. Update browse/discover pages
3. Add Stremio addon management UI
4. Update media detail pages
5. Testing and bug fixes

### Phase 4: Backward Compatibility (Week 7)
1. Ensure anime features still work
2. Migration guides
3. Documentation

---

## Risk Assessment

### High Risk Areas

1. **Breaking Changes**
   - Risk: Generalizing metadata may break existing anime features
   - Mitigation: Use adapter pattern, maintain backward compatibility

2. **Performance**
   - Risk: Multiple metadata sources may slow down queries
   - Mitigation: Aggressive caching, async loading

3. **UI Complexity**
   - Risk: UI becomes cluttered with multiple media types
   - Mitigation: Clear navigation, media type filters

### Medium Risk Areas

1. **Extension System Conflicts**
   - Risk: Stremio addons vs hibike extensions confusion
   - Mitigation: Clear separation, unified interface

2. **Database Migration**
   - Risk: Existing user data may be affected
   - Mitigation: Careful migration scripts, data preservation

---

## Feasibility Conclusion

### ? **FEASIBLE** - With Significant Effort

**Key Factors:**

1. **Existing Infrastructure** ?
   - Extension system can be extended
   - Metadata provider abstraction exists
   - Stream handling is already generic enough

2. **Architecture Compatibility** ?
   - Both use provider/adapter patterns
   - Both support multiple sources
   - UI can be adapted

3. **Complexity** ??
   - Requires refactoring core systems
   - Needs careful backward compatibility
   - UI updates needed

### Estimated Total Effort

**Minimum:** 6-8 weeks (single developer, full-time)
**Realistic:** 10-12 weeks (with testing, polish, docs)

### Recommendations

1. **Start Small:** Implement Stremio addon support alongside anime (not replace)
2. **Maintain Backward Compatibility:** Keep all anime features working
3. **Incremental Rollout:** Support movies first, then series/TV
4. **User Testing:** Get feedback early on UI changes
5. **Documentation:** Clear docs for addon developers

---

## Alternative Approaches

### Option 1: Side-by-Side Implementation ? **RECOMMENDED**
- Keep anime system as-is
- Add Stremio addon support separately
- Unified UI layer on top
- **Pros:** Lower risk, easier to maintain
- **Cons:** Some code duplication

### Option 2: Full Refactoring
- Completely generalize metadata system
- Replace anime-specific code
- **Pros:** Cleaner architecture long-term
- **Cons:** High risk, breaking changes

### Option 3: Stremio Addon Bridge
- Create bridge service that converts Stremio addons to hibike format
- Minimal changes to core
- **Pros:** Fastest to implement
- **Cons:** May not leverage Stremio features fully

---

## Next Steps

If proceeding with this port:

1. **Proof of Concept** (1 week)
   - Implement basic Stremio addon loader
   - Fetch catalog from one addon
   - Display in UI
   - Validate approach

2. **Architecture Review** (3 days)
   - Finalize design decisions
   - Plan database migrations
   - Design API changes

3. **Implementation** (as per phases above)

---

## References

- [Stremio Addon SDK](https://github.com/Stremio/stremio-addon-sdk)
- [Stremio Addon Protocol](https://github.com/Stremio/stremio-addon-sdk/blob/master/docs/addon-protocol.md)
- Current Seanime extension system: `internal/extension/`
- Current metadata provider: `internal/api/metadata_provider/`
