# State Machine / Mermaid Chart
![StateMachine](https://github.com/user-attachments/assets/63a00bd3-70d8-43c4-985f-292eca0a1c31)

# Whole architecture

┌─────────────────────────────────────────────────────────────┐
│                     Mobile Application                       │
│  (iOS/Android - Flutter/React Native/Native)                │
│  - Exercise tracking                                         │
│  - Location sharing                                          │
│  - Real-time friend updates                                  │
│  - Bluetooth microcontroller connection                      │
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
    │              Supabase                             │
    │  - PostgreSQL Database                            │
    │  - Realtime Subscriptions (Alternative to MQTT)   │
    │  - Storage (exercise videos/images)               │
    │  - Row Level Security                             │
    └────────┬──────────────────────────────────────────┘
             │
             │ Query/Aggregate
             │
    ┌────────▼────────────────────────────────┐
    │     React Admin Dashboard               │
    │     (Vercel Deployment)                 │
    │                                          │
    │  - Authentication (admin only)          │
    │  - Map visualization (Mapbox/Leaflet)   │
    │  - Analytics dashboards                 │
    │  - User statistics                      │
    │  - Rivalry monitoring                   │
    └──────────────────────────────────────────┘