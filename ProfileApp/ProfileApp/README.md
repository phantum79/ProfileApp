# 📱 Profile App - Android (Java)

Ek simple 3-screen Android Profile App!

---

## 📂 Project Structure

```
ProfileApp/
├── app/
│   ├── src/main/
│   │   ├── java/com/example/profileapp/
│   │   │   ├── MainActivity.java       ← Home Screen
│   │   │   ├── ProfileActivity.java    ← Profile Screen
│   │   │   └── AboutActivity.java      ← About Screen
│   │   ├── res/layout/
│   │   │   ├── activity_main.xml
│   │   │   ├── activity_profile.xml
│   │   │   └── activity_about.xml
│   │   └── AndroidManifest.xml
│   └── build.gradle
├── build.gradle
└── settings.gradle
```

---

## 🚀 Android Studio Mein Kaise Open Karein

1. **Android Studio** open karein (download: https://developer.android.com/studio)
2. `File → Open` karein
3. **ProfileApp** folder select karein
4. Gradle sync hone dein (2-3 min lag sakte hain)
5. Upar se **Run** button dabayein ya `Shift+F10`

---

## 📱 App Ki Screens

| Screen | Kya dikhta hai |
|--------|----------------|
| 🏠 Home | Welcome message + 2 buttons |
| 👤 Profile | Name, email, phone, location |
| ℹ️ About | App ki jankari |

---

## ✏️ Customize Kaise Karein

- `activity_profile.xml` mein apna naam, email, phone number badlein
- Colors badlene ke liye `#4361EE` aur `#3A0CA3` hex codes change karein
- Apni photo add karne ke liye `ImageView` use karein `res/drawable` folder mein

---

## 📦 APK Banane ke liye

`Build → Build Bundle(s) / APK(s) → Build APK(s)`

APK milegi: `app/build/outputs/apk/debug/app-debug.apk`
