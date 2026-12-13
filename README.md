# Fractal Dynamics (mobile)

The whole app is `www/index.html`. GitHub Actions wraps it with Capacitor and builds an Android APK.

## Build
1. Push this folder to a GitHub repo (branch `main`).
2. Open the **Actions** tab → **Build APK** (runs on every push, or press *Run workflow*).
3. When it finishes, download **FractalDynamics-apk** from the run page, unzip, install `app-debug.apk`.

## Controls
- One finger: pan (or move the Julia seed in **Seed** / **Seed 2** mode)
- Pinch: zoom · two-finger drag: pan · double-tap: zoom in
- Settings button: Fractal / Color / Traps / View tabs
- Download button: renders a full-res PNG and opens the share sheet (save to Photos, Drive, etc.)
- Eye button: hides all controls; tap the small dot top-right to bring them back
