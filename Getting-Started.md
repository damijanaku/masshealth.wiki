This is the MassHealth-Exercise development environment setup. This guide walks you through cloning the repository and running the app

# Installation

1. **Clone the repository**
   ```bash
   git clone <your-repo-url>
   cd masshealth
   ```

2. **Access the app through setup.bat**
   Click twice on setup.bat to run it, read the screen instructions to run the app, don't forget to open MQTT explorer and connect on localhost as 'host'

# In App Location Services & Map

- Ensure location permissions are enabled on your mobile device.
- After launching the app:
   - You should see your location on the map.
   - Your location should publish to MQTT.

# Profiles & Testing

- Launch the app using Expo.
- Register two accounts.
- Use profile.tsx to:
   - Add the accounts as friends.
   - Send and accept friend requests.

# Important Warnings

- Always sign out when you're done working, using the button in profile.tsx.
- JWT login tokens expire after ~1 hour. If expired:
   - Go to profile.tsx
   - Sign out, then log in again
- The token cannot be refreshed; reauthentication is required.
- ATTENTION! This is a temporary Supabase self hosted bug that can be solved