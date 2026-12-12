# eFootball Coach (Android)

Offline phone app: tactics coach, squad builder, match tracker and skills trainer for eFootball mobile.

## Get the APK
Every push to `main` makes GitHub build the app (Actions tab, about 4 minutes).
When it shows a green tick, open **Releases → eFootball Coach (latest build)** and download `EfootballCoach.apk` on your phone.

## Layout
- `app/src/main/assets/index.html` – the whole app screen (edit this to change the app)
- `app/src/main/java/ug/efootballcoach/MainActivity.java` – opens the screen, adds Share and toasts
- `.github/workflows/build-apk.yml` – builds the APK on GitHub

## Keep your data safe
Data lives in the app's storage. Uninstalling or "Clear data" deletes it.
Use **Match tracker → Share backup** and send it to yourself on WhatsApp; paste it into **Restore** to get everything back.
