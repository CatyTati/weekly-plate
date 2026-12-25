# Weekly Plate – phone app (React Native / Expo)

The design matches the Figma file "Weekly Plate – App Design". Hebrew (right to
left), English and Russian. Data is kept on the phone for now; connecting to
the Python API in `../backend` comes next.

## Run it on your iPhone

1. Install **Expo Go** from the App Store on the iPhone.
2. On the Mac, open Terminal and run:

   ```bash
   cd ~/Documents/GitHub/weekly-plate/app
   npm install
   npm run setup      # matches every package to the installed Expo version (run again after a pull)
   npx expo start
   ```

3. Scan the QR code with the iPhone camera. The app opens in Expo Go.

The Mac and the iPhone must be on the same Wi-Fi. If they can't see each other
(for example on an office network), use `npx expo start --tunnel`.

Node.js is required on the Mac (`node --version`). If it's missing, install the
LTS version from nodejs.org.

## Screens

| Screen | What it does |
| --- | --- |
| Sign in / Sign up | Google, Apple, email and password, password reset, field checks |
| Home | Greeting, cooks you follow, tonight's dinner, week at a glance, shortcuts |
| Week (tab) | Plan for 7 dinners, budget bar, swap a day, open a recipe, big-cook plan |
| Feed (tab) | Posts from cooks you follow: like, save, add a dish to your week, copy a week |
| Shopping (tab) | List built from the week, grouped by aisle, tick items, send by WhatsApp/Share |
| Menu | Side menu with every section, settings, language and log out |
| Settings | Account, language, home preferences, what the home page shows, log out |
| Recipes, Cooks | From the menu: your recipes (add with up to 3 photos), cooks to follow |

Cooks and feed posts are example content until the backend serves real ones.

## Accounts

Without settings the app runs in **demo mode**: sign-in works on the phone only,
so every screen can be tried. To use real accounts with Supabase:

1. In Supabase: Authentication > Providers, turn on **Email**, **Google** and **Apple**
   and paste the client IDs from Google Cloud and Apple Developer.
2. Authentication > URL Configuration > Redirect URLs: add `weeklyplate://**`
   and, for Expo Go, `exp://**`.
3. Copy `.env.example` to `.env` and fill in the project URL and anon key.
4. Restart with `npx expo start --clear`.

### Google sign-in with the phone's own account picker

The browser page Google shows says "Sign in to xxxx.supabase.co". With the steps
below, Android builds use the phone's account picker instead, which shows
**Weekly Plate**. Expo Go always uses the browser.

1. expo.dev > the **weekly-plate** project > Credentials > Android: copy the
   **SHA-1 fingerprint** of the keystore.
2. Google Cloud > Google Auth Platform > Clients > Create client > **Android**:
   package `com.catytati.weeklyplate` and that SHA-1.
3. Copy the **Web application** client's ID (the one in Supabase) and add it as
   `EXPO_PUBLIC_GOOGLE_WEB_CLIENT_ID`: on expo.dev > project > Environment variables
   (preview and production, plain text), and in `.env` for `npx expo start`.
4. In Supabase > Providers > Google, that Web client ID must be in **Client IDs**.
5. Build again: `npx eas-cli build -p android --profile preview`.

Without the variable, Google sign-in keeps using the browser.

**iPhone** also needs:

- Google Cloud > Clients: the **iOS** client (bundle ID `com.catytati.weeklyplate`).
  Its URL scheme is already in `app.json` (the google-signin plugin).
- expo.dev > Environment variables: `EXPO_PUBLIC_GOOGLE_IOS_CLIENT_ID` = the iOS
  client's ID (and in `.env`).
- Supabase > Providers > Google: add the iOS client ID to **Client IDs** after the Web
  one (comma between them), and turn on **Skip nonce checks** (Google's iOS sign-in
  puts a nonce in the token that the app can't read).

Without `EXPO_PUBLIC_GOOGLE_IOS_CLIENT_ID`, the iPhone uses the browser for Google.

## Code

| Path | What it is |
| --- | --- |
| `src/theme.js` | Colors, type and shapes from Figma |
| `src/logic.js` | Planner, shopping list, quantities, validation (tested with `npm test`) |
| `src/data.js` | Built-in recipes and the three languages, shared with the HTML prototype |
| `src/store.js` | App state, saved on the phone |
| `src/auth.js` | Sign in, sign up, log out (Supabase, or demo mode) |
| `src/feed.js`, `src/strings2.js` | Example feed posts; strings for accounts, home, feed and menu |
| `src/components/ui.js` | Buttons, cards, tags, fields, tab bar |
| `src/screens/` | One file per screen |
