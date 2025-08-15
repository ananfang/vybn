# Requirements Document

## Introduction

Vybn is a web-based music recommendation system that transforms emotional moments into personalized soundscapes. The core system captures user emotions through emoji and text inputs, analyzes them using LLM-powered intelligence, and generates dynamic 30-song queues that evolve throughout the day. The app prioritizes privacy by storing all data locally and provides seamless music discovery without requiring user accounts.

## Requirements

### Requirement 1: Emotion Capture Interface

**User Story:** As a user, I want to quickly capture my current emotional state using emojis and optional text, so that I can get music recommendations that match my mood.

#### Acceptance Criteria

1. WHEN the user accesses the app THEN the system SHALL display a searchable emoji picker with 40+ curated mood emojis
2. WHEN the user selects an emoji THEN the system SHALL allow optional text input with an 80-character limit
3. WHEN the user enters text THEN the system SHALL display a real-time character counter
4. WHEN the user completes their mood input THEN the system SHALL provide a "Log Vybn" button with visual feedback
5. WHEN the user submits a vybn THEN the system SHALL timestamp and store the entry locally

### Requirement 2: LLM-Powered Mood Analysis

**User Story:** As a user, I want my emotional inputs to be intelligently interpreted with context awareness, so that I receive nuanced and appropriate music recommendations.

#### Acceptance Criteria

1. WHEN a vybn is submitted THEN the system SHALL analyze the emoji and text using Claude LLM
2. WHEN analyzing a vybn THEN the system SHALL consider the last 5 vybns from stored history for context
3. WHEN processing mood data THEN the system SHALL generate 8-12 contextual music search keywords
4. WHEN generating keywords THEN the system SHALL consider time of day, emotional patterns, and contextual factors
5. WHEN analysis is complete THEN the system SHALL return structured keyword sets for music discovery

### Requirement 3: Music Discovery and Queue Generation

**User Story:** As a user, I want each mood entry to generate exactly 30 new songs that match my emotional state, so that I have substantial new music to explore.

#### Acceptance Criteria

1. WHEN mood analysis is complete THEN the system SHALL fetch exactly 30 tracks from Apple Music Catalog API
2. WHEN fetching tracks THEN the system SHALL use LLM-generated keywords for search queries
3. WHEN selecting tracks THEN the system SHALL enforce diversity rules with maximum 2 songs per artist
4. WHEN tracks are retrieved THEN the system SHALL extract preview URLs and metadata
5. WHEN generation is complete THEN the system SHALL add tracks to both active and seed queues

### Requirement 4: Dual Queue Management System

**User Story:** As a user, I want my music queue to grow intelligently with each mood entry while maintaining smooth playback, so that I can enjoy continuous music discovery.

#### Acceptance Criteria

1. WHEN new tracks are generated THEN the system SHALL maintain an active playback queue and a seed queue
2. WHEN music is currently playing THEN new tracks SHALL be inserted "one full song later" (at index N+2)
3. WHEN music is not playing THEN new tracks SHALL be added immediately to the active queue
4. WHEN the seed queue reaches 60 tracks THEN the system SHALL remove oldest tracks using FIFO
5. WHEN tracks are added THEN the system SHALL update both queues and persist changes locally

### Requirement 5: Dual Playback Engine Support

**User Story:** As a user, I want to enjoy full tracks if I have Apple Music or preview tracks if I don't, so that I can experience the app regardless of my subscription status.

#### Acceptance Criteria

1. WHEN the user is authorized with Apple Music THEN the system SHALL use MusicKit for full-track playback
2. WHEN the user is not authorized THEN the system SHALL use preview mode with 30-second clips
3. WHEN switching between modes THEN the system SHALL maintain queue state and position
4. WHEN in preview mode THEN the system SHALL automatically advance after 30 seconds
5. WHEN in MusicKit mode THEN the system SHALL handle playback through Apple's APIs

### Requirement 6: Playback Controls and Interface

**User Story:** As a user, I want standard music player controls and visual feedback, so that I can control my listening experience intuitively.

#### Acceptance Criteria

1. WHEN music is loaded THEN the system SHALL display album art, title, artist, and progress bar
2. WHEN the user interacts with controls THEN the system SHALL provide play/pause, skip, and volume controls
3. WHEN the queue is empty and replay is triggered THEN the system SHALL load the seed queue (up to 60 tracks)
4. WHEN the user requests queue visibility THEN the system SHALL show/hide the current queue
5. WHEN using Apple Music content THEN the system SHALL display proper attribution badges

### Requirement 7: Local Data Persistence

**User Story:** As a user, I want my mood history and music preferences to be stored locally for privacy, so that I can maintain my data without creating accounts.

#### Acceptance Criteria

1. WHEN a vybn is logged THEN the system SHALL store up to 60 vybns using FIFO when at capacity
2. WHEN tracks are added to seed queue THEN the system SHALL persist up to 60 tracks locally
3. WHEN the app is reopened THEN the system SHALL restore previous session state including queues
4. WHEN storage limits are reached THEN the system SHALL remove oldest entries automatically
5. WHEN data is stored THEN the system SHALL use only browser localStorage without external servers

### Requirement 8: Performance and User Experience

**User Story:** As a user, I want fast responses and smooth interactions, so that I can quickly go from feeling to music without delays.

#### Acceptance Criteria

1. WHEN a vybn is submitted THEN the system SHALL complete LLM analysis within 2 seconds
2. WHEN tracks are being fetched THEN the system SHALL use parallel API calls for optimal performance
3. WHEN the app loads THEN the system SHALL comply with browser autoplay policies requiring user gesture
4. WHEN network issues occur THEN the system SHALL provide graceful error handling and recovery
5. WHEN memory usage grows THEN the system SHALL limit total cached tracks to 100 for performance

### Requirement 9: Apple Music Integration

**User Story:** As a user, I want seamless integration with Apple Music services, so that I can access the full music catalog and playback features.

#### Acceptance Criteria

1. WHEN the app initializes THEN the system SHALL generate valid MusicKit developer tokens
2. WHEN accessing music data THEN the system SHALL detect and handle regional storefronts
3. WHEN displaying Apple Music content THEN the system SHALL show required attribution
4. WHEN API limits are reached THEN the system SHALL implement proper backoff strategies
5. WHEN authorization is available THEN the system SHALL offer one-click Apple Music sign-in

### Requirement 10: Error Handling and Resilience

**User Story:** As a user, I want the app to handle errors gracefully and continue working even when issues occur, so that my music experience isn't interrupted.

#### Acceptance Criteria

1. WHEN LLM API calls fail THEN the system SHALL provide fallback keyword generation
2. WHEN music API calls fail THEN the system SHALL retry with exponential backoff
3. WHEN invalid input is provided THEN the system SHALL validate and provide helpful feedback
4. WHEN network connectivity is lost THEN the system SHALL continue with cached data
5. WHEN critical errors occur THEN the system SHALL log errors and maintain app functionality