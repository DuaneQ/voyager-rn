# Patterns Discovered — voyager-RN

Reusable patterns, proven conventions, and anti-patterns to avoid. Read this before starting any session.

---

## Date & Time Handling

### ✅ Always use local timezone formatting
**Never** use `toISOString()` for user-facing dates — it converts to UTC and shifts the date.
```typescript
const formatDateLocal = (date: Date): string => {
  const year = date.getFullYear();
  const month = String(date.getMonth() + 1).padStart(2, '0');
  const day = String(date.getDate()).padStart(2, '0');
  return `${year}-${month}-${day}`;
};
```
Validate before converting: `!isNaN(new Date(dateString).getTime())`

---

## Authentication & User Profiles

### 🚨 NEVER overwrite existing user profiles
All `setDoc` / `updateDoc` on user documents MUST check if the doc already exists OR use `{ merge: true }`.
`onAuthStateChanged` fires on EVERY sign-in — including returning users. Code inside it must distinguish new vs existing users.

**Anti-pattern** (caused silent data loss in production):
```typescript
// ❌ Overwrites existing profile
await setDoc(doc(db, 'users', uid), { name, email });
```

**Correct pattern**:
```typescript
// ✅ Safe — merges, never overwrites
await setDoc(doc(db, 'users', uid), { name, email }, { merge: true });
```

---

## Firebase Cloud Functions

### ✅ All functions use httpsCallable with `{ data: {} }` wrapper
```typescript
const fn = httpsCallable(functions, 'functionName');
const result = await fn({ data: { ...payload } });
```
Functions return `{ success: boolean, error?: string, ...data }`.

### Field name contracts — verify before calling
- `searchFlights`: expects `departureDate` / `returnDate` — NOT `startDate` / `endDate`
- Always check `functions/src/` or the voyager-pwa equivalent before sending a payload

---

## Screen Focus & Data Refresh

### ✅ Use `useFocusEffect` for tab/screen focus refresh
`useEffect([], [])` does NOT re-run when navigating back to a screen. Use `useFocusEffect`:
```typescript
useFocusEffect(
  React.useCallback(() => {
    refreshData();
  }, [refreshData])
);
```

---

## EAS Builds

### 🚨 Always increment buildNumber before `eas build`
```json
// app.json
"ios": { "buildNumber": "14" },   // increment before each build
"android": { "versionCode": 14 }  // increment before each build
```
Test locally with `npx expo run:ios --configuration Release` first. Each EAS build counts against billing quota.

---

## Places API

### ✅ Google Places API key lives in `src/constants/apiConfig.ts`
Use `import.meta.env` is NOT available in React Native — API config is in `apiConfig.ts`.
The Android plugin is at `plugins/withGooglePlacesAndroid.js`.

---

## Cross-Platform (iOS / Android / Web)

### ✅ Use Platform.select or Platform.OS for platform differences
```typescript
import { Platform } from 'react-native';
const Storage = Platform.OS === 'web' ? webStorage : nativeStorage;
```
Date formatting bugs that appear only on Android must be caught before EAS builds.

---

## Testing

### ✅ Canonical test directories
- `src/__tests__/components/` — component tests
- `src/__tests__/integrations/` — integration tests (plural — matches `jest.integration.config.js`)
- `src/__tests__/hooks/` — hook tests
- `src/__mocks__/` — mock files

### 🚨 Delete tests when removing code
Integration tests calling live APIs (e.g. cloud functions) run on every CI push and cost money.
`searchActivities` cost $335 in 2 months because its integration tests were left after the function was deprecated.
