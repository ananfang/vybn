# **Vybn: Emotion-Driven Music Discovery App**
*Feel it. Play it.*

A web-based music recommendation system that transforms emotional moments into personalized soundscapes.

## **Executive Summary**

Vybn is a lightweight, privacy-focused web application that creates dynamic music queues based on users' emotional states captured through emoji and optional text inputs. The app uses intelligent mood analysis to generate personalized 30-song additions that evolve throughout the day, providing seamless music discovery without requiring user accounts or complex setup.

## **Core Value Proposition**

- **Zero-friction experience**: No account required for core functionality
- **Emotional intelligence**: Sophisticated mood-to-music mapping using LLM-powered analysis  
- **Privacy-first**: All data stored locally in the browser
- **Seamless playback**: Full tracks for Apple Music subscribers, 30-second previews for everyone else
- **Adaptive evolution**: Music queues intelligently adjust based on emotional journey
- **Continuous discovery**: Each mood adds 30 new songs to your listening experience
- **Instant gratification**: "Feel it. Play it." - from emotion to music in seconds

## **User Experience Flow**

### **Initial Landing**
1. **Welcome Gate**: Simple "Tap to Start Vybn" interface (satisfies browser autoplay policies)
2. **Mood Capture**: Clean interface featuring:
   - Searchable emoji picker with 40+ curated mood emojis
   - Optional text input (80 character limit) for context
   - "Log Vybn" button with visual feedback

### **Queue Generation**
3. **First Vybn**: 
   - Generates initial 30-song set based on mood analysis
   - Shows "Vybn Ready" notification with play button
   - Displays queue preview (first 10-20 tracks visible)

### **Playback Experience**
4. **Music Player**:
   - Now Playing: Album art, title, artist, progress bar
   - Standard controls: Play/pause, skip, volume
   - Replay button (activates seed queue when needed)
   - Queue visibility toggle
   - Apple Music attribution badge

### **Continuous Evolution**
5. **Subsequent Vybns**:
   - Each vybn adds 30 new songs
   - Active queue updates "one full song later" (applies at track N+2)
   - Visual indicator: "New vybn loading after next song..."
   - Smooth transitions without playback interruption

### **Optional Enhancement**
6. **Apple Music Sign-In**:
   - One-click authorization upgrade
   - Unlocks full-track playback (vs 30-second previews)
   - Maintains local-only personalization

## **Technical Architecture**

### **Brand Identity**
- **Name**: Vybn (pronounced "vibe-in")
- **Tagline**: "Feel it. Play it."
- **Core concept**: Instant transformation from feeling to music

### **Frontend Stack**
```
Framework:     Next.js 15+ with TypeScript
Styling:       Tailwind CSS (core utilities only)
State:         React hooks + Context API
Music:         MusicKit JS v3
Storage:       localStorage
Deployment:    Vercel for development and production
```

### **Core Components**

#### **1. VybnLogger Component**
- Emoji picker with search functionality
- Text input with character counter
- Timestamp recording
- Stores up to 60 vybns (FIFO)
- Input validation and rate limiting

#### **2. Dual Queue System**

##### **Active Playback Queue (MusicKit)**
- Manages current playing tracks
- Implements "one full song later" insertion logic
- Dynamically grows with each mood log
- Handles immediate playback needs

##### **Seed Queue (Internal)**
- Maintains up to 60 most recent tracks
- Used when replay is triggered on empty MusicKit queue
- Simple append-and-trim management
- Provides continuity between sessions

#### **3. VybnAnalyzer Service**
- Stores up to 60 vybns (FIFO when full)
- Analyzes last 5 vybns for context and patterns
- Processes emoji + text inputs via Claude API
- Generates contextual music search keywords
- Returns exactly 30 song recommendations per vybn

#### **4. MusicDiscovery Service**
- Interfaces with Apple Music Catalog API
- Fetches 30 tracks per mood analysis
- Handles regional storefront detection
- Manages preview URL extraction
- Implements artist diversity rules

#### **5. PlaybackController Component**
- Dual-engine architecture (MusicKit/Preview)
- Seamless mode switching
- Replay handling with seed queue activation
- Playback state synchronization

### **Data Models**

```typescript
interface MoodLog {  // Represents a "vybn" in the system
  id: string;
  emoji: string;
  text?: string;
  timestamp: number;
  keywords?: string[];
  trackIds?: string[];  // The 30 tracks generated
}

interface Track {
  id: string;
  title: string;
  artist: string;
  album: string;
  artworkUrl: string;
  previewUrl?: string;
  duration: number;
}

interface AppState {
  logs: MoodLog[];              // Up to 60 vybns stored (last 5 used for analysis)
  activeQueue: Track[];         // Currently playing (MusicKit)
  seedQueue: Track[];           // Up to 60 tracks for replay
  pendingTracks?: Track[];      // 30 tracks waiting for insertion
  applyAtIndex?: number;        // When to apply pending
  playbackEngine: 'musickit' | 'preview';
  storefront: string;           // Regional store (e.g., 'us')
  isAuthorized: boolean;
}
```

## **Queue Management Logic**

### **Per Vybn Analysis**
Each vybn triggers the generation of exactly **30 songs** through:
1. LLM analysis of vybn using last 5 vybns for context (from pool of up to 60 stored vybns)
2. Fetching 30 tracks from Apple Music
3. Updating both active and seed queues

### **Dual Queue Updates**

**Active Queue (MusicKit)**: Inserts new tracks "one full song later" if playing, or immediately if stopped.

**Seed Queue**: Appends new tracks and maintains maximum 60 songs using FIFO (First In, First Out) approach.

### **Parallel Storage Structure**
- **Vybn History**: Store up to 60 vybns (analyze last 5)
- **Seed Queue**: Store up to 60 tracks (replay all)
- Both use FIFO when at capacity

### **Replay Behavior**

When replay is triggered:
- If active queue is empty → load seed queue (up to 60 tracks)
- If active queue has songs → restart from beginning

## **LLM-Powered Vybn Intelligence System**

### **Complete LLM Integration**
All vybn processing leverages Claude's advanced language model to ensure nuanced, context-aware music recommendations. Every emoji and text combination is dynamically interpreted by the LLM to generate sophisticated music discovery keywords.

### **Emoji Understanding via LLM**

The LLM interprets emojis with full contextual awareness, considering:
- Emotional valence and energy level
- Cultural and contextual meanings
- Combination with user's text
- Time of day and recent mood progression

### **Dynamic Vybn Interpretation Examples**

| User Input | LLM Analysis & Keywords |
|------------|------------------------|
| 😊 + "coffee time" | **LLM interprets**: Morning optimism with gentle energy<br>**Generates**: ["indie morning", "coffeehouse acoustic", "soft rock sunshine", "easy listening", "folk pop breakfast"] |
| 😊 + "party tonight" | **LLM interprets**: Anticipatory excitement, social energy<br>**Generates**: ["upbeat pop party", "dance floor anthems", "feel-good disco", "celebratory hits", "crowd pleasers"] |
| 🌙 (alone) | **LLM interprets**: Contemplative evening mood<br>**Generates**: ["nocturnal R&B", "late night jazz", "ambient moonlight", "dream pop", "quiet storm"] |
| 🌙 + "can't sleep" | **LLM interprets**: Restless insomnia, needs calming<br>**Generates**: ["sleep meditation", "ambient drone", "peaceful piano", "nature sounds", "binaural beats"] |
| 💪🔥 + "let's go!" | **LLM interprets**: Maximum motivation and intensity<br>**Generates**: ["workout bangers", "aggressive EDM", "pump up hip-hop", "high energy rock", "motivational anthems"] |

### **Contextual Intelligence Features**

The LLM considers multiple contextual factors for every vybn:
- Current emoji and text
- Time of day and day of week
- Recent vybn history (last 5 vybns from stored 60)
- Emotional journey patterns
- Seasonal context (if available)

### **Adaptive Learning Through Context**

The LLM recognizes emotional patterns and adjusts recommendations accordingly. For example, if a user shows an emotional recovery pattern (sad → neutral → happy), the LLM recommends uplifting music that supports continued positive momentum without being overwhelming.

## **Next.js 15+ Implementation Details**

### **API Routes Structure**

**`/api/vybn/analyze`**: Processes vybn inputs through LLM, returns keywords and interpretation

**`/api/music/search`**: Fetches 30 tracks using LLM-generated keywords from Apple Music

**`/api/token`**: Generates MusicKit developer token for client authentication

**`/api/queue/optimize`**: Optional LLM-powered track reordering for better flow

### **Server Components**

Utilizes Next.js 15 server components for:
- Initial token generation
- Server-side mood analysis
- Optimized data fetching

### **Vercel Deployment Configuration**

- Edge functions for LLM calls (reduced latency)
- Environment variables for API keys
- Function timeout configurations
- Automatic scaling for traffic spikes
- Domain: vybn.app or similar

## **LLM-Powered Backend Endpoints**

### **Core Endpoints**

**`POST /api/vybn/analyze`**
- Input: emoji, text, context (last 5 from up to 60 stored vybns, time)
- Output: keyword sets (genres, moods, energy, styles) and interpretation

**`POST /api/music/search`**
- Input: keywords from LLM, target count (30), storefront
- Output: exactly 30 diverse tracks

**`POST /api/queue/optimize`**
- Input: track list, mood context
- Output: LLM-reordered tracks for optimal flow

## **Performance Optimizations with Next.js**

### **Edge Runtime for LLM Calls**
- Utilizes Vercel Edge Runtime for faster LLM responses
- Implements response streaming for perceived speed improvements
- Caches common mood patterns to reduce API calls

### **Static Generation**
- Pre-generates emoji picker data
- Statically renders UI components
- Optimizes asset delivery through Vercel CDN

## **Playback Engines**

### **MusicKit Mode (Authorized)**
- Configures MusicKit with developer token
- Manages queue through MusicKit APIs
- Implements "one full song later" insertion via event listeners
- Handles replay with seed queue when main queue empty

### **Preview Mode (Unauthorized)**
- Custom audio element management
- 30-second preview playback
- Manual queue tracking and advancement
- Same dual-queue logic as MusicKit mode

## **Key Features & Specifications**

### **Queue Management**
- **Per mood**: Exactly 30 new songs added
- **Seed queue size**: Maximum 60 tracks (FIFO)
- **Update timing**: Changes apply "one full song later" (index + 2)
- **Replay behavior**: Uses seed queue when MusicKit queue empty
- **Diversity rules**: No more than 2 songs per artist in each 30-song set

### **Vybn Processing**
- **Songs per vybn**: 30 tracks generated
- **Vybn storage**: Up to 60 vybns stored (FIFO, like seed queue)
- **Analysis window**: Last 5 vybns used for context and recommendations
- **Weighting**: Recent vybns have higher influence in analysis
- **Keyword generation**: 8-12 contextual search terms per vybn via LLM
- **Batch optimization**: Keywords designed to yield diverse 30-song sets

### **Performance Optimizations**
- **Batch fetching**: 30 songs retrieved in 3-5 parallel searches
- **Queue preloading**: Next track buffered during playback
- **Seed queue persistence**: Saved every 5 additions
- **Vybn history persistence**: Saved after each new vybn (up to 60)
- **Memory management**: Limit total cached tracks to 100

### **Storage Architecture**
localStorage structure maintains:
- Active queue (current playback)
- Seed queue (up to 60 tracks)
- Vybn history (up to 60 vybns, FIFO)
- Playback state (index, pending insertions)

## **User Stories & Scenarios**

1. **"Morning Routine"** 
   - User: Vybns ☕😊 + "ready for the day"
   - Result: 30 upbeat morning tracks added
   - Seed queue: Stores these as first 30 songs

2. **"Midday Switch"**
   - User: Vybns 📚🧘 + "focus mode"
   - Result: 30 concentration tracks queued
   - Active queue: Inserts after next song
   - Seed queue: Now has 60 songs total

3. **"Evening Party"**
   - User: Vybns 🎉🪩 + "friends over"
   - Result: 30 party tracks added
   - Active queue: Smoothly transitions to party vibe
   - Seed queue: Maintains newest 60 (drops oldest 30)

4. **"Late Night Replay"**
   - User: Queue ends, hits replay
   - Result: Seed queue (60 songs) becomes active queue
   - Experience: Curated mix of day's vybns

## **Future Enhancements**
- LLM-powered vybn progression insights
- Personalized LLM fine-tuning based on user vybn patterns
- AI-generated vybn summaries and playlists
- Voice vybn input with LLM transcription and analysis
- Multi-language support via LLM translation
- Seed queue customization (user can edit/reorder)
- "Best vybns of the day" playlist generation from seed queue
- Export vybn history to Apple Music playlist
- Social vybn sharing with friends

## **Success Metrics**

- **LLM Quality**: 90%+ user satisfaction with vybn interpretation
- **Engagement**: Average 4+ vybns per session
- **Discovery**: 80%+ of 30-song sets played >10 songs
- **Response Time**: <2s for LLM vybn analysis
- **Replay Usage**: 30% of sessions use replay feature
- **Retention**: 40% weekly active users

## **Risk Mitigation**

| Risk | Mitigation Strategy |
|------|-------------------|
| LLM API latency | Edge functions, response streaming, smart caching |
| LLM hallucination in music keywords | Keyword validation, fallback strategies |
| Claude API rate limits | Request queuing, user-level throttling |
| LLM cost management | Efficient prompts, response caching, usage monitoring |
| Large queue memory usage | Track data compression, lazy loading |
| 30-song generation latency | Parallel search queries, progressive loading |
| Vercel function timeouts | Optimize LLM prompts, implement request splitting |
| Invalid vybn input | Input validation, graceful error handling |

## **Compliance & Platform Requirements**

### **Browser Compatibility**
- Chrome 90+, Safari 14+, Firefox 88+, Edge 90+
- Requires user gesture for initial playback
- Handles autoplay policy restrictions

### **Apple Music Integration**
- MusicKit identifier and private key required
- Developer token generation (JWT with ES256)
- Regional storefront detection and switching
- Proper attribution and badge display

### **Error Handling**
- Graceful degradation to preview mode
- Network failure recovery
- Invalid vybn input validation
- Rate limit backoff strategies

## **Conclusion**

Vybn's complete LLM integration represents a paradigm shift in music recommendation systems. By leveraging Claude's advanced language understanding for ALL mood processing, the app delivers unprecedented emotional intelligence in music discovery. Every emoji, every text input, and every contextual signal is interpreted with nuanced understanding, ensuring that each 30-song addition perfectly captures the user's emotional state and journey.

The app's parallel 60-item storage architecture (60 mood logs, 60 seed tracks) provides rich historical context while maintaining efficient memory usage. By analyzing the last 5 moods from a pool of 60, the system balances contextual awareness with computational efficiency.

The Next.js 15 and Vercel stack provides the perfect foundation for this LLM-powered experience, offering edge computing capabilities that keep response times low while maintaining the sophisticated processing needed for truly intelligent mood analysis. With its dual-queue architecture and comprehensive AI integration, Vybn sets a new standard for emotion-driven music recommendation systems, transforming fleeting feelings into perfectly curated soundscapes.