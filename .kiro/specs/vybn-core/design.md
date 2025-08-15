# Design Document

## Overview

Vybn is architected as a modern Next.js 15 web application that leverages React 19, TypeScript, and Tailwind CSS to deliver an emotion-driven music discovery experience. The system uses a client-side-first approach with strategic server-side components for LLM processing and Apple Music integration, ensuring optimal performance while maintaining privacy through local data storage.

The architecture centers around five core systems: emotion capture, LLM-powered analysis, music discovery, dual queue management, and adaptive playback engines. All user data remains in the browser's localStorage, with server-side components handling only stateless API operations.

## Architecture

### High-Level System Architecture

```mermaid
graph TB
    subgraph "Client (Browser)"
        UI[React UI Components]
        State[React Context State]
        Storage[localStorage]
        MusicKit[MusicKit JS]
        AudioEngine[Preview Audio Engine]
    end
    
    subgraph "Next.js Server"
        API[API Routes]
        LLM[Claude LLM Service]
        Music[Apple Music API]
        Token[MusicKit Token Gen]
    end
    
    subgraph "External Services"
        Claude[Claude API]
        AppleMusic[Apple Music Catalog]
    end
    
    UI --> State
    State --> Storage
    UI --> API
    API --> LLM
    API --> Music
    LLM --> Claude
    Music --> AppleMusic
    Token --> AppleMusic
    UI --> MusicKit
    UI --> AudioEngine
```

### Technology Stack

- **Frontend Framework**: Next.js 15 with React 19 and TypeScript
- **Styling**: Tailwind CSS v4 with minimal utility classes
- **State Management**: React Context API with useReducer for complex state
- **Music Playback**: MusicKit JS v3 for authorized users, HTML5 Audio for previews
- **LLM Integration**: Claude API via Next.js API routes with edge runtime
- **Storage**: Browser localStorage for all user data
- **Deployment**: Vercel with edge functions for optimal performance

## Components and Interfaces

### Core React Components

#### 1. VybnApp (Root Component)
```typescript
interface VybnAppProps {}

interface VybnAppState {
  logs: MoodLog[];
  activeQueue: Track[];
  seedQueue: Track[];
  currentTrack: Track | null;
  playbackEngine: 'musickit' | 'preview';
  isPlaying: boolean;
  isAuthorized: boolean;
  storefront: string;
}
```

**Responsibilities:**
- Manages global application state via React Context
- Handles MusicKit initialization and authorization
- Coordinates between all child components
- Manages localStorage persistence

#### 2. VybnLogger Component
```typescript
interface VybnLoggerProps {
  onVybnSubmit: (vybn: MoodLog) => Promise<void>;
  isLoading: boolean;
}

interface VybnLoggerState {
  selectedEmoji: string;
  textInput: string;
  isSubmitting: boolean;
}
```

**Responsibilities:**
- Renders searchable emoji picker with 40+ curated emojis
- Manages text input with 80-character limit and counter
- Validates input and provides visual feedback
- Triggers vybn analysis on submission

#### 3. QueueManager Component
```typescript
interface QueueManagerProps {
  activeQueue: Track[];
  seedQueue: Track[];
  currentIndex: number;
  onQueueUpdate: (queue: Track[]) => void;
}
```

**Responsibilities:**
- Implements dual queue system (active + seed)
- Handles "one full song later" insertion logic
- Manages FIFO behavior for 60-track seed queue
- Coordinates queue updates with playback engines

#### 4. PlaybackController Component
```typescript
interface PlaybackControllerProps {
  currentTrack: Track | null;
  isPlaying: boolean;
  playbackEngine: 'musickit' | 'preview';
  onPlayPause: () => void;
  onSkip: () => void;
  onReplay: () => void;
}
```

**Responsibilities:**
- Provides unified interface for both playback engines
- Manages playback state synchronization
- Handles engine switching based on authorization
- Implements replay functionality with seed queue

#### 5. MusicPlayer Component
```typescript
interface MusicPlayerProps {
  track: Track;
  isPlaying: boolean;
  progress: number;
  volume: number;
  onSeek: (position: number) => void;
  onVolumeChange: (volume: number) => void;
}
```

**Responsibilities:**
- Displays now playing information (art, title, artist)
- Shows playback progress and controls
- Handles user interactions (seek, volume)
- Displays Apple Music attribution when required

### Service Layer Architecture

#### 1. VybnAnalyzer Service
```typescript
interface VybnAnalyzer {
  analyzeVybn(
    emoji: string, 
    text: string, 
    context: MoodLog[], 
    timestamp: number
  ): Promise<AnalysisResult>;
}

interface AnalysisResult {
  keywords: string[];
  interpretation: string;
  energy: number;
  valence: number;
  genres: string[];
}
```

**Implementation:**
- Calls `/api/vybn/analyze` endpoint with current vybn and last 5 vybns
- Processes LLM response to extract structured keywords
- Handles API failures with fallback keyword generation
- Implements request caching for common emoji patterns

#### 2. MusicDiscovery Service
```typescript
interface MusicDiscovery {
  searchTracks(
    keywords: string[], 
    storefront: string, 
    count: number
  ): Promise<Track[]>;
  
  ensureDiversity(tracks: Track[]): Track[];
}
```

**Implementation:**
- Executes parallel searches using LLM-generated keywords
- Fetches exactly 30 tracks per vybn from Apple Music Catalog
- Enforces diversity rules (max 2 songs per artist)
- Extracts preview URLs and metadata
- Handles regional storefront differences

#### 3. StorageManager Service
```typescript
interface StorageManager {
  saveVybn(vybn: MoodLog): void;
  getVybns(): MoodLog[];
  saveQueue(type: 'active' | 'seed', queue: Track[]): void;
  getQueue(type: 'active' | 'seed'): Track[];
  savePlaybackState(state: PlaybackState): void;
  getPlaybackState(): PlaybackState | null;
}
```

**Implementation:**
- Manages localStorage operations with error handling
- Implements FIFO logic for 60-item limits
- Handles data serialization/deserialization
- Provides data migration for schema updates
- Implements storage quota management

#### 4. PlaybackEngine Service
```typescript
interface PlaybackEngine {
  initialize(): Promise<void>;
  play(track: Track): Promise<void>;
  pause(): void;
  skip(): void;
  setVolume(volume: number): void;
  getCurrentTime(): number;
  getDuration(): number;
}

class MusicKitEngine implements PlaybackEngine { /* ... */ }
class PreviewEngine implements PlaybackEngine { /* ... */ }
```

**Implementation:**
- Provides unified interface for both playback modes
- Handles MusicKit authorization and token management
- Manages HTML5 Audio for preview playback
- Implements queue synchronization between engines
- Handles playback events and state updates

## Data Models

### Core Data Structures

```typescript
interface MoodLog {
  id: string;                    // UUID for unique identification
  emoji: string;                 // Selected emoji character
  text?: string;                 // Optional user text (max 80 chars)
  timestamp: number;             // Unix timestamp
  keywords?: string[];           // LLM-generated keywords
  trackIds?: string[];           // Generated track IDs (30 per vybn)
  interpretation?: string;       // LLM interpretation of mood
}

interface Track {
  id: string;                    // Apple Music track ID
  title: string;                 // Song title
  artist: string;                // Primary artist name
  album: string;                 // Album name
  artworkUrl: string;            // Album artwork URL (high resolution)
  previewUrl?: string;           // 30-second preview URL
  duration: number;              // Track duration in seconds
  genres?: string[];             // Track genres
  releaseDate?: string;          // Release date
  isrc?: string;                 // International Standard Recording Code
}

interface PlaybackState {
  currentIndex: number;          // Current track index in active queue
  position: number;              // Playback position in seconds
  volume: number;                // Volume level (0-1)
  isPlaying: boolean;            // Current playback state
  engine: 'musickit' | 'preview'; // Active playback engine
  pendingTracks?: Track[];       // Tracks waiting for insertion
  applyAtIndex?: number;         // Index where pending tracks apply
}

interface AppState {
  logs: MoodLog[];               // Up to 60 vybns (FIFO)
  activeQueue: Track[];          // Current playback queue
  seedQueue: Track[];            // Up to 60 tracks for replay (FIFO)
  playbackState: PlaybackState;  // Current playback information
  isAuthorized: boolean;         // Apple Music authorization status
  storefront: string;            // Regional storefront (e.g., 'us')
  isInitialized: boolean;        // App initialization status
}
```

### State Management Architecture

The application uses React Context with useReducer for predictable state management:

```typescript
type VybnAction = 
  | { type: 'ADD_VYBN'; payload: MoodLog }
  | { type: 'ADD_TRACKS'; payload: { tracks: Track[]; immediate: boolean } }
  | { type: 'UPDATE_PLAYBACK'; payload: Partial<PlaybackState> }
  | { type: 'SET_AUTHORIZATION'; payload: boolean }
  | { type: 'LOAD_PERSISTED_STATE'; payload: Partial<AppState> };

const vybnReducer = (state: AppState, action: VybnAction): AppState => {
  // Reducer implementation with immutable updates
};
```

## Error Handling

### Error Categories and Strategies

#### 1. LLM API Errors
- **Network failures**: Retry with exponential backoff (3 attempts)
- **Rate limiting**: Queue requests and implement user-level throttling
- **Invalid responses**: Use fallback keyword generation based on emoji mapping
- **Timeout errors**: Provide cached keywords for common emoji patterns

#### 2. Music API Errors
- **Authorization failures**: Gracefully degrade to preview mode
- **Track unavailability**: Skip unavailable tracks and fetch replacements
- **Regional restrictions**: Handle storefront-specific content availability
- **Rate limiting**: Implement request queuing with priority for current playback

#### 3. Playback Engine Errors
- **MusicKit failures**: Automatically switch to preview mode
- **Audio loading errors**: Skip to next track with user notification
- **Browser compatibility**: Detect capabilities and adjust functionality
- **Autoplay restrictions**: Require user gesture before playback

#### 4. Storage Errors
- **Quota exceeded**: Implement intelligent data cleanup (oldest first)
- **Corruption**: Validate data on load and reset if necessary
- **Browser restrictions**: Handle private/incognito mode limitations
- **Migration failures**: Provide safe fallbacks for schema changes

### Error Recovery Mechanisms

```typescript
interface ErrorHandler {
  handleLLMError(error: Error, context: VybnContext): Promise<string[]>;
  handleMusicError(error: Error, context: MusicContext): Promise<Track[]>;
  handlePlaybackError(error: Error, context: PlaybackContext): void;
  handleStorageError(error: Error, context: StorageContext): void;
}
```

## Testing Strategy

### Testing Pyramid Approach

#### 1. Unit Tests (70% coverage target)
- **Service layer**: VybnAnalyzer, MusicDiscovery, StorageManager
- **Utility functions**: Data validation, formatting, calculations
- **React hooks**: Custom hooks for state management and effects
- **Data models**: Serialization, validation, and transformation logic

#### 2. Integration Tests (20% coverage target)
- **API routes**: End-to-end testing of `/api/vybn/analyze` and `/api/music/search`
- **Component integration**: VybnLogger + VybnAnalyzer workflow
- **Storage integration**: localStorage operations with state management
- **Playback integration**: Queue management with playback engines

#### 3. End-to-End Tests (10% coverage target)
- **Core user flows**: Vybn submission → music generation → playback
- **Authorization flows**: Apple Music sign-in and mode switching
- **Error scenarios**: Network failures, API errors, storage issues
- **Cross-browser compatibility**: Chrome, Safari, Firefox, Edge

### Testing Tools and Framework

```typescript
// Jest + React Testing Library for unit/integration tests
describe('VybnAnalyzer', () => {
  it('should generate keywords from emoji and text', async () => {
    // Test implementation
  });
});

// Playwright for E2E tests
test('complete vybn flow', async ({ page }) => {
  // E2E test implementation
});

// MSW for API mocking
const handlers = [
  rest.post('/api/vybn/analyze', (req, res, ctx) => {
    // Mock LLM response
  }),
];
```

### Performance Testing

- **Load testing**: Simulate multiple concurrent vybn submissions
- **Memory testing**: Monitor memory usage with large queues (60+ tracks)
- **Network testing**: Test behavior under various connection conditions
- **Storage testing**: Verify performance with maximum localStorage usage

## Security Considerations

### Data Privacy
- **Local-first architecture**: All user data stored in browser localStorage
- **No user accounts**: Zero personal information collected or transmitted
- **Minimal server state**: Server components are stateless and ephemeral
- **API key protection**: MusicKit tokens generated server-side with short expiration

### API Security
- **Rate limiting**: Implement per-IP and per-session limits for LLM calls
- **Input validation**: Sanitize all user inputs before processing
- **Token management**: Secure MusicKit developer token generation and rotation
- **CORS configuration**: Restrict API access to authorized domains

### Client Security
- **Content Security Policy**: Implement strict CSP headers
- **XSS prevention**: Sanitize all user-generated content display
- **Storage encryption**: Consider encrypting sensitive localStorage data
- **Secure communication**: Enforce HTTPS for all external API calls

## Performance Optimizations

### Client-Side Optimizations

#### 1. React Performance
- **Component memoization**: Use React.memo for expensive components
- **State optimization**: Minimize re-renders with selective context updates
- **Lazy loading**: Code-split components and load on demand
- **Virtual scrolling**: Implement for large queue displays

#### 2. Music Loading
- **Preloading**: Buffer next track during current playback
- **Parallel fetching**: Execute multiple Apple Music searches concurrently
- **Image optimization**: Use Next.js Image component for album artwork
- **Progressive enhancement**: Load core functionality first, enhance progressively

#### 3. Storage Optimization
- **Data compression**: Compress track metadata before localStorage
- **Selective persistence**: Only persist essential state changes
- **Cleanup strategies**: Remove unused data automatically
- **Batch operations**: Group localStorage writes to minimize I/O

### Server-Side Optimizations

#### 1. Edge Functions
- **Geographic distribution**: Deploy LLM processing to edge locations
- **Response streaming**: Stream LLM responses for perceived performance
- **Caching strategies**: Cache common emoji interpretations
- **Request deduplication**: Avoid duplicate LLM calls for identical inputs

#### 2. API Optimization
- **Connection pooling**: Reuse HTTP connections for external APIs
- **Request batching**: Combine multiple Apple Music searches when possible
- **Response compression**: Enable gzip/brotli for API responses
- **Timeout management**: Set appropriate timeouts for external services

## Deployment Architecture

### Vercel Configuration

```typescript
// vercel.json
{
  "functions": {
    "src/app/api/vybn/analyze/route.ts": {
      "runtime": "edge"
    },
    "src/app/api/music/search/route.ts": {
      "maxDuration": 10
    }
  },
  "env": {
    "CLAUDE_API_KEY": "@claude-api-key",
    "MUSICKIT_PRIVATE_KEY": "@musickit-private-key",
    "MUSICKIT_KEY_ID": "@musickit-key-id",
    "MUSICKIT_TEAM_ID": "@musickit-team-id"
  }
}
```

### Environment Configuration

- **Development**: Local Next.js server with hot reloading
- **Staging**: Vercel preview deployments for testing
- **Production**: Vercel production with custom domain (vybn.app)
- **Monitoring**: Vercel Analytics and Web Vitals tracking

### Scalability Considerations

- **Edge computing**: LLM processing distributed globally
- **CDN optimization**: Static assets served from global CDN
- **Function scaling**: Automatic scaling based on demand
- **Database-free**: No database scaling concerns due to local storage

This design provides a robust foundation for implementing the Vybn application with clear separation of concerns, comprehensive error handling, and optimal performance characteristics while maintaining the privacy-first, local storage approach outlined in the requirements.