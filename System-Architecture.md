# Legacy mermaid chart
![StateMachine](https://github.com/user-attachments/assets/63a00bd3-70d8-43c4-985f-292eca0a1c31)

# Fitness Competition App - System Architecture & Analysis

## Summary

This document outlines the architecture for a competitive fitness application with real-time features, comprehensive exercise tracking, and administrative analytics. The solution addresses the current MQTT dependency issue while adding a robust admin dashboard and maintaining scalability.

```
┌─────────────────────────────────────────────────────────────┐
│                     Mobile Application                      │
│  (iOS/Android - Flutter/React Native/Native)                │
│  - Exercise tracking                                        │
│  - Location sharing                                         │
│  - Real-time friend updates                                 │
│  - Bluetooth microcontroller connection                     │
└──────────┬──────────────────────────────┬───────────────────┘
           │                              │
           │ REST/GraphQL                 │ MQTT over WSS
           │                              │
    ┌──────▼──────────┐          ┌───────▼────────────┐
    │  Django Backend │          │  Cloud MQTT Broker │
    │   (API Server)  │          │   (HiveMQ Cloud/   │
    │                 │          │    AWS IoT Core)   │
    │  - Auth         │          │                    │
    │  - Business     │◄─────────┤  - Location pub/   │
    │    Logic        │  Webhook │    sub             │
    │  - Exercise DB  │          │  - Real-time sync  │
    └────────┬────────┘          └────────────────────┘
             │
             │ Read/Write
             │
    ┌────────▼─────────────────────────────────────────┐
    │              Supabase                            │
    │  - PostgreSQL Database                           │
    │  - Realtime Subscriptions (Alternative to MQTT)  │
    │  - Storage (exercise videos/images)              │
    │  - Row Level Security                            │
    └────────┬─────────────────────────────────────────┘
             │
             │ Query/Aggregate
             │
    ┌────────▼────────────────────────────────┐
    │     React Admin Dashboard               │
    │     (Vercel Deployment)                 │
    │                                         │
    │  - Authentication (admin only)          │
    │  - Map visualization (Mapbox/Leaflet)   │
    │  - Analytics dashboards                 │
    │  - User statistics                      │
    │  - Rivalry monitoring                   │
    └─────────────────────────────────────────┘
```


## Current State Analysis

### Problems Identified

1. **MQTT Broker Dependency**: Currently requires local Docker container, forcing phone-to-laptop cable connection
2. **Limited Scalability**: Local MQTT broker cannot support multiple users simultaneously
3. **No Administrative Interface**: Missing analytics and monitoring capabilities
4. **Real-time Communication Bottleneck**: Current setup prevents true mobile independence

### Strengths to Preserve

- Django backend with Supabase integration
- 2500+ exercise database
- Rivalry/competition system concept
- Planned Duolingo-inspired UX

---

## Detailed Component Architecture

### 1. Mobile Application Layer with React Native

**Key Features**:
- Authentication with JWT tokens
- Exercise tracking with offline support
- Real-time location sharing (opt-in)
- Bluetooth Low Energy (BLE) for gyrosensor
- Local caching with SQLite
- Push notifications

**Communication Protocols**:
- REST API for CRUD operations with Django
- MQTT over WebSocket (WSS) for real-time features
- Bluetooth for microcontroller

**State Management**: 
- Redux for global state
- Local storage for offline mode

---

### 2. Django Backend API

**Responsibilities**:
- User authentication and authorization
- Exercise CRUD operations
- Rivalry system logic
- Workout session management
- Data aggregation for analytics
- MQTT message routing/validation

**Key Endpoints**:
```
POST   /api/auth/register
POST   /api/auth/login
GET    /api/exercises
POST   /api/workouts/session/start
POST   /api/workouts/session/complete
GET    /api/rivalries
POST   /api/rivalries/challenge
GET    /api/friends/locations
POST   /api/admin/analytics
```

**Django Apps Structure**:
```
fitness_app/
├── authentication/
├── exercises/
├── workouts/
├── social/
│   ├── rivalries/
│   └── friends/
├── analytics/
└── mqtt_integration/
```

**Key Libraries**:
- Django REST Framework
- Django Channels (WebSocket support)
- Celery (background tasks)
- paho-mqtt (MQTT client)
- supabase-py (Supabase integration)

---

### 3. Cloud MQTT Broker Solution - HiveMQ Cloud
- **Pros**: Easy setup, scalable, free tier available, WebSocket support
- **Cons**: Cost at scale
- **Setup**: Serverless, managed service

**MQTT Topic Structure**:
```
users/{user_id}/location
users/{user_id}/status
rivalries/{rivalry_id}/updates
friends/{user_id}/online
gyrosensor/{device_id}/data
```

**Security**: (TBA)
- TLS/SSL encryption (WSS protocol)
- Per-user authentication tokens
- Topic-level ACLs (Access Control Lists)

---

### 4. Supabase Database Architecture

**Schema Overview**:

- Users
- Exercises
- Workout Sessions
- Session Exercises
- Rivalries
- Locations (for map visualization)
- User Preferences

**Indexes for Performance**:
- `workout_sessions`: (user_id, started_at)
- `user_locations`: (logged_at, user_id) -- for time-based map queries
- `rivalries`: (user1_id, user2_id, status)

---

### 5. React Admin Dashboard

**Hosting**: Vercel 

**Technology Stack**:
- React 18+
- TypeScript
- Leaflet (map visualization)
- Recharts
- Tailwind CSS (styling)
- React Query (data fetching)
- Zustand (state management)

**Key Features**:

#### Authentication
- Admin-only login with JWT
- Role-based access control
- Session management

#### Dashboard Views

**1. Geographic Heatmap** - Shows where users login most frequently
- Cluster markers for user concentrations
- Time-based filters (day/week/month)
- Click for user details

**2. Workout Analytics**
- Average workout duration
- Most popular exercises
- Peak usage times
- Completion rates

**3. User Sentiment**
- Mood tracking over time
- Satisfaction scores
- Churn prediction indicators

**4. Rivalry Dashboard**
- Active rivalries count
- Competition engagement metrics
- Most competitive users
- Challenge completion rates

**Component Structure**:
```
src/
├── components/
│   ├── Map/
│   │   ├── HeatMap.tsx
│   │   └── UserMarkers.tsx
│   ├── Analytics/
│   │   ├── WorkoutStats.tsx
│   │   ├── SentimentChart.tsx
│   │   └── RivalryMetrics.tsx
│   └── Layout/
├── hooks/
│   ├── useAuth.ts
│   ├── useAnalytics.ts
│   └── useRealTimeData.ts
├── services/
│   ├── api.ts
│   └── supabase.ts
└── pages/
    ├── Dashboard.tsx
    ├── Maps.tsx
    └── Login.tsx
```

---

## Data Flow Architecture

### Real-Time Location Sharing Flow

```
1. User A opens app
   ↓
2. App authenticates with Django
   ↓
3. Django issues MQTT credentials
   ↓
4. App connects to Cloud MQTT Broker via WSS
   ↓
5. App subscribes to: friends/{user_a_id}/locations
   ↓
6. User A's location updates → Published to: users/{user_a_id}/location
   ↓
7. Django MQTT listener receives update
   ↓
8. Django stores in Supabase: user_locations table
   ↓
9. Friend B (subscribed to User A) receives real-time update
   ↓
10. Map updates with User A's location (Snapchat style)
```

### Workout Session Flow

```
1. User starts workout
   ↓
2. POST /api/workouts/session/start
   ↓
3. Django creates session in Supabase
   ↓
4. User completes exercises (tracked locally)
   ↓
5. POST /api/workouts/session/complete (with exercises array)
   ↓
6. Django updates session, creates session_exercises records
   ↓
7. Django checks for active rivalries
   ↓
8. If rivalry exists, publish update to MQTT: rivalries/{rivalry_id}/updates
   ↓
9. Rival receives notification
   ↓
10. Background job aggregates data for admin dashboard
```

### Admin Analytics Data Flow

```
1. Admin logs into React dashboard
   ↓
2. Dashboard queries Django: GET /api/admin/analytics
   ↓
3. Django runs aggregation queries on Supabase:
      - COUNT locations grouped by geography
      - AVG workout duration
      - COUNT rivalries WHERE status='active'
      - User sentiment aggregation
   ↓
4. Django returns JSON
   ↓
5. React renders visualizations
   ↓
6. Optional: Real-time updates via Supabase subscriptions
```

## Bluetooth Gyrosensor Integration

### Architecture

```
[Gyrosensor] --BLE--> [Mobile App] --MQTT--> [Cloud] ---> [Django] ---> [Supabase]
```

### Data Flow

1. Gyrosensor on STE with broadcasts with ESP - BLE data
2. Mobile app scans and connects
3. App receives sensor data (accelerometer, gyroscope)
4. App processes data:
   - Rep counting algorithm
   - Form analysis (if applicable)
5. App publishes to MQTT: `gyrosensor/{device_id}/data`
6. Django listener receives and stores
7. Real-time feedback to user in app

### Mobile Implementation - `react-native-ble-plx`

---

## Security Architecture

### Authentication & Authorization

**Mobile App**:
- JWT tokens with refresh mechanism
- Token expiry: 1 hour (access), 7 days (refresh)
- Secure storage (Keychain/KeyStore)

**Admin Dashboard**:
- Separate admin JWT with elevated permissions
- IP whitelist (optional)
- 2FA recommended

### MQTT Security

- TLS/SSL required (port 8883/8884)
- Per-user credentials generated by Django
- Topic ACLs:
  ```
  user123 can:
    - PUBLISH to users/user123/*
    - SUBSCRIBE to friends/user123/*
    - SUBSCRIBE to rivalries/{where user123 is participant}/*
  ```

### Supabase Row Level Security (RLS)

```sql
-- Users can only read their own data
CREATE POLICY "Users can view own profile"
ON users FOR SELECT
USING (auth.uid() = id);

-- Workout sessions
CREATE POLICY "Users can view own workouts"
ON workout_sessions FOR SELECT
USING (auth.uid() = user_id);

-- Admin policy
CREATE POLICY "Admins can view all"
ON workout_sessions FOR SELECT
USING (auth.jwt()->>'role' = 'admin');
```

---

## Scalability Considerations

### Current Scale Targets
- Users: 100-10,000
- Concurrent connections: 50-500
- MQTT messages/sec: 100-1000

### Horizontal Scaling Strategy if 

**Django**: 
- Deploy on Railway/Render/AWS ECS
- Use Gunicorn with multiple workers
- Separate Celery workers for background tasks

**MQTT**: 
- Cloud provider handles scaling automatically
- Monitor connection limits

**Supabase**: 
- Scales automatically
- Consider connection pooling with PgBouncer at high scale

**Admin Dashboard**: 
- Vercel scales automatically
- Use React Query caching to reduce API calls

---

## UX Implementation Guidance

### Duolingo-Inspired Animations

**Key Elements**:
1. **Streaks**: Daily workout tracking with fire icon
2. **Achievements**: Animated badges with confetti effects
3. **Progress Bars**: Smooth animations with micro-interactions
4. **Character/Avatar**: Animated fitness buddy that reacts to progress
5. **Friendly Reminders**: Gentle push notifications

**Libraries**:
- Lottie (JSON animations)
- React Spring (web) / Animated API (mobile)
- Rive (advanced interactive animations)

### Onboarding Flow

```
Onboarding Screen 1:
"Every body is different. Every journey starts somewhere. Pick what feels right for you today:"

Gentle Stretches - "Work on flexibility and ease tension" (5-10 min)
Light Walk - "Get moving at your own pace" (any distance/time)
Beginner Workout - "Build strength with simple exercises" (10-15 min)

"You can always switch or do multiple activities. What matters is showing up."

After they complete their choice:
"That's your baseline! [Activity] for [duration/reps]. Tomorrow, even 1% better counts as progress."

Then introduce Dixy:
"Meet Dixy - they just did [different activity than user picked]. In this rivalry, you both earn points for ANY improvement. They got stronger at stretching, you got better at [user's choice]. Different paths, same goal."

Week 1 could mix it up:
"Dixy added a new activity today and got bonus points. Want to try one of the other two options to diversify your score?"

THEN:

Screen 1: Welcome + Value Proposition
   ↓
Screen 2: Create Account / Login
   ↓
Screen 3: Fitness Goals Selection & Special preferences
   ↓
Screen 4: Experience Level OR User test if unsure?
   ↓
Screen 5: Notification Preferences
   ↓
Screen 6: Exercise Instruction Preferences
   ├── Audio coaching? Audio cues? No special sound?
   ├── Background music? Silence? Personal music?
   ├── Text instructions? Full? Summary?
   └── Video/Animation preference?
   ↓
Screen 7: Connect with Friends (optional)
   ↓
Screen 8: Show off the app and how to use
```

### Exercise Experience Options

**For each exercise, user can choose**:

1. **Speech**: Text-to-speech coaching
   - "3, 2, 1, start!"
   - "Great job! 5 more reps"
   - "Rest for 30 seconds"
   - "Try another rep?"
   - "This excercise is done in (sumamry of how to do excercise)"

2. **Music**: Background workout playlist
   - Built-in music library (royalty free lol)
   - Your own music player?

3. **Text Instructions**: On-screen text
   - Step-by-step guide
   - Tips for proper form
   - Muscle groups targeted
   - Summary or full text

4. **Visual Aid**: 
   - **Animation**: Lady or Mistah animated character
   - **Video**: Real trainer demonstration?
   - **Static Images**: Photo sequence

**Implementation**:
- Store preferences in `user_preferences` table
- Load on workout start
- Allow mid-workout toggle

---

## Risk Analysis & Mitigation

### Technical Risks

**Risk 1: MQTT Message Latency**
- **Mitigation**: Use QoS 1 for important messages, implement exponential backoff
- **Fallback**: Supabase real-time as secondary option

**Risk 2: Bluetooth Connectivity Issues**
- **Mitigation**: Thorough BLE testing, graceful degradation (manual rep entry)
- **Fallback**: App works without gyrosensor

**Risk 3: Database Performance at Scale**
- **Mitigation**: Proper indexing, query optimization, caching layer (Redis)
- **Monitoring**: Set up Supabase metrics, query performance tracking

**Risk 4: Admin Dashboard Data Freshness**
- **Mitigation**: Implement caching with 5-min TTL, use Supabase real-time subscriptions
- **Trade-off**: Balance real-time vs. query cost

### Product Risks

**Risk 1: User Engagement Drop-off**
- **Mitigation**: Gamification, social features, push notifications
- **Metrics**: Track DAU/MAU ratio, session length, retention

**Risk 2: Privacy Concerns (Location Sharing)**
- **Mitigation**: Clear opt-in, granular permissions, data retention policies
- **Communication**: Transparent privacy policy

---

## Testing Strategy

### Unit Tests
- Django: pytest, pytest-django
- React: Jest, React Testing Library
- Mobile: Widget tests (Flutter) / Jest (RN)

### Integration Tests
- API endpoint tests
- MQTT pub/sub flows
- Database transactions

### End-to-End Tests
- Cypress (web dashboard)
- Appium/Detox (mobile)

### Load Tests
- Locust for API load testing
- MQTT connection stress tests

---

## Monitoring & Observability

### Metrics to Track

**Application Metrics**:
- API response times
- MQTT connection stability
- Database query performance
- Error rates

**Business Metrics**:
- Daily/Monthly Active Users
- Workout completion rate
- Rivalry engagement
- Average session duration

**Tools**:
- Sentry (error tracking)
- Mixpanel/Amplitude (analytics)
- Supabase built-in metrics
- Custom Django metrics with Prometheus