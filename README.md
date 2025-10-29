# Avoid the Blocks!

A simple Kotlin + Jetpack Compose arcade game. Drag or tilt to avoid falling blocks, score points, and survive. Includes audio, animations, high-score persistence, and AdMob (banner + interstitial).

## Build Instructions
- Install Android Studio (use JDK 17).
- Open the project folder in Android Studio.
- Let Gradle sync. If prompted, install missing SDK platforms.
- Connect a device or start an emulator.
- Click Run.

## Requirements
- Android Studio with Android Gradle Plugin matching this repo
- Min SDK 24, Target/Compile SDK 35
- Kotlin + Compose (Material 3)

## Features
- Dynamic HSV gradient background with parallax, twinkling stars
- Touch and accelerometer controls (tilt) for a glowing paddle
- Falling blocks with rounded corners and soft shadows
- Difficulty scaling by score and time; “danger” boost and bonus blocks
- Combo bonus (+2 every 5 consecutive avoids)
- Optional 60s timer; per-second survival score
- Particle burst on collision; score pop-ups; confetti on new high score
- Background music (looped) and SFX; vibration on collision; mute toggle
- Game Over screen with final/best scores and animations; share score
- Splash screen with logo and title; About screen with version + policy link
- AdMob monetization: banner (bottom), interstitial (every 3 games), rewarded (+10)

## Replace AdMob IDs (Production)
Use Google sample IDs for development; replace with your real IDs for production.

- App ID: `app/src/main/AndroidManifest.xml`
  - `com.google.android.gms.ads.APPLICATION_ID`
  - Example (sample): `ca-app-pub-3940256099942544~3347511713`

- Banner Unit ID: `app/src/main/java/com/example/avoidtheblocks/MainActivity.kt`
  - In the `AdView` factory, replace: `ca-app-pub-3940256099942544/6300978111`

- Interstitial Unit ID: `app/src/main/java/com/example/avoidtheblocks/GameOverActivity.kt`
  - In `InterstitialAd.load(...)`, replace: `ca-app-pub-3940256099942544/1033173712`
  - Shows every 3 completed games (tracked in SharedPreferences)

- Rewarded Unit ID: `app/src/main/java/com/example/avoidtheblocks/GameOverActivity.kt`
  - In `RewardedAd.load(...)`, replace: `ca-app-pub-3940256099942544/5224354917`
  - Grants +10 points if the user watches the ad fully

Notes:
- Keep sample IDs during testing to comply with AdMob policy.
- Add your test devices as needed.

## Add New Block Types / Colors
Open `MainActivity.kt` and locate the spawn section inside the game loop.

- Colors list (add/remove colors):
```kotlin
val color = listOf(
    Color(0xFFE53935),
    Color(0xFF1E88E5),
    Color(0xFF43A047),
    Color(0xFFFDD835),
    Color(0xFF8E24AA)
).random()
```
- Dimensions and base speed (per spawn):
```kotlin
val blockW = with(density) { (28 + Random.nextInt(18)).dp.toPx() }
val blockH = with(density) { 18.dp.toPx() }
val speed  = with(density) { (160 + Random.nextInt(120)).dp.toPx() }
```
Adjust ranges to create new block variants, e.g., bigger blocks, faster/slower, etc.

## Adjust Difficulty
Open `MainActivity.kt` and tune these values:

- Speed multiplier (per-frame):
```kotlin
val speedMult = min(3f, 1f + score * 0.02f) // +2% per point, cap 3x
```
- Spawn interval (shrinks with score):
```kotlin
spawnIntervalSec = max(0.3f, 0.9f - score * 0.01f)
```
- Combo behavior:
```kotlin
val comboWindowSec = 1.0f
val comboBonusPerChain = 1
```
Lowering `comboWindowSec` or raising `comboBonusPerChain` makes quick avoids more rewarding.

## Audio
Raw audio files (place real `.ogg` files) in `app/src/main/res/raw/`:
- `bg_music.ogg` (looped)
- `sfx_avoid.ogg`
- `sfx_collision.ogg`
- `sfx_victory.ogg`

Controls:
- Bottom-left `Slider` controls master volume. Set to 0 to mute.

## Screen Sizes and Ads
- The banner uses Adaptive Anchored Banner size and reserves its height via `adReservedHeightDp`; the gameplay and UI avoid overlapping the ad area.
- The player’s Y position and collision box account for reserved ad height.

## Monetization Cadence (GameOver)
- Interstitial: Every 3 completed games, shown on the Game Over screen.
- Rewarded: Optional button on Game Over offers +10 score if the ad is watched fully.

## Smooth Transitions
- Activity transitions use a simple fade (`overridePendingTransition`) when moving between `MainActivity` and `GameOverActivity`.

## Build & Run
- Sync Gradle, run on device/emulator.
- Replace sample AdMob IDs before publishing.
- Replace placeholder audio files with real `.ogg` assets.

## Brand & Screens
- App Icon: `res/drawable/ic_game_logo.xml` (vector), used by adaptive `ic_launcher`.
- Splash: `SplashActivity` shows logo + title before `MainActivity`.
- About: `AboutActivity` shows version, developer name, and privacy policy link.
  - Update developer name and `https://example.com/privacy` with your URL.
