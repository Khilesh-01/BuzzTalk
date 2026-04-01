# 📱 BuzzTalk – Real-Time Chat Application

BuzzTalk is a modern Android-based chatting application that enables users to communicate seamlessly using real-time messaging and secure phone authentication.

---

## 🚀 Features

* 🔐 Phone Number Authentication (Firebase)
* 💬 Real-time messaging
* ⚡ Fast and responsive UI
* 📡 Cloud-based backend using Firebase
* 🔒 Secure user verification

---

## 🛠️ Tech Stack

* **Frontend:** Android (Kotlin, XML)
* **Backend:** Firebase Authentication, Firebase Realtime Database / Firestore
* **Authentication:** Firebase Phone Auth (OTP-based)
* **Security:** Play Integrity API

---

## 📂 Project Structure

```
BuzzTalk/
│── app/
│   ├── java/com/example/buzztalk/
│   ├── res/
│   └── AndroidManifest.xml
│── build.gradle
│── settings.gradle
```

---

## ⚙️ Setup Instructions

### 1. Clone the repository

```bash
git clone https://github.com/your-username/BuzzTalk.git
cd BuzzTalk
```

---

### 2. Firebase Setup

1. Go to Firebase Console
2. Create a new project
3. Add Android app with package name: `com.example.buzztalk`
4. Add SHA-1 and SHA-256
5. Enable **Phone Authentication**
6. Download `google-services.json`
7. Place it inside: `app/google-services.json`

---

### 3. Run the App

Open in Android Studio and run:

```
Run → app (debug)
```

---

## 🔑 Important Notes

* Ensure SHA keys are correctly added in Firebase
* Phone Auth requires Play Integrity or reCAPTCHA
* Internet permission must be enabled

---

## 📸 Screenshots

*(Add screenshots here to improve your repository presentation)*

---

## 📜 Privacy Policy & Terms

* Privacy Policy: https://khilesh-01.github.io/khilesh/privacy.html
* Terms of Service: https://khilesh-01.github.io/khilesh/terms.html

---

## 👨‍💻 Author

**Khilesh Chaudhari**
GitHub: https://github.com/khilesh-01

---

## ⭐ Future Improvements

* Group chats
* Media sharing (images/videos)
* Push notifications
* End-to-end encryption

---

## 📄 License

This project is for educational and personal use.
