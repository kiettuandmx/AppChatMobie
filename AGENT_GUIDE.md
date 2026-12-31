# AGENT_GUIDE — Hướng dẫn thiết lập, kiểm tra & sửa lỗi dự án Flutter Firebase Chat

> File này dùng cho lập trình viên hoặc AI Agent khi clone dự án sang máy khác (đặc biệt là **Windows**) để kiểm tra nhanh và xử lý triệt để các lỗi khiến app chạy được nhưng không đăng nhập / không cập nhật dữ liệu lên Firebase.

---

## 1. Thông tin dự án & Firebase hiện tại

- **Mục tiêu:** Ứng dụng **Chat thời gian thực** (Bài 6 – Giao tiếp mạng & CSDL P2, Slide 35–49) sử dụng **Cloud Firestore** + **Firebase Authentication** (Đăng nhập ẩn danh & Đăng nhập Google).
- **Firebase Project đang kết nối:**
  - **Project ID:** `flutter-app-hat` (`FLutter App Chat`)
  - **Project Number:** `837360818763`
  - **Android `applicationId`:** `com.example.flutter_app_chat` (cấu hình trong `android/app/build.gradle.kts`)
  - **Android Firebase App ID:** `1:837360818763:android:8ca72fa44f4fd92c490bce`
  - **Web OAuth Client ID (`serverClientId`):** `837360818763-74o7apjfh3igjfp37klcerg12jld8pi0.apps.googleusercontent.com`
- **Nền tảng đã cấu hình trong `lib/firebase_options.dart`:** `android`, `ios`, `macos`, `web` *(chưa cấu hình desktop `windows`/`linux`)*.
- **Cấu trúc dữ liệu Firestore:**
  - Database ID: `(default)`
  - Collection: `chat` (tự động tạo khi gửi tin nhắn đầu tiên)
  - Mỗi document gồm:
    - `text` (`String`): nội dung tin nhắn
    - `userId` (`String`): UID của người dùng từ `FirebaseAuth.instance.currentUser!.uid`
    - `createdAt` (`Timestamp`): thời gian gửi

---

## 2. Cấu trúc mã nguồn chính

- `lib/main.dart`: Khởi tạo `Firebase.initializeApp(options: DefaultFirebaseOptions.currentPlatform)` và `GoogleSignIn.instance.initialize(serverClientId: ...)`. Lắng nghe `FirebaseAuth.instance.authStateChanges()` để chuyển giữa màn hình đăng nhập (`_LoginScreen`) và `ChatScreen`.
- `lib/screens/chat_screen.dart`: Màn hình chat, hiển thị email/UID trên AppBar, menu **Đăng xuất**, danh sách `Messages` và ô nhập/gửi tin nhắn vào collection `chat`.
- `lib/widgets/messages.dart`: `StreamBuilder` lắng nghe `FirebaseFirestore.instance.collection('chat').orderBy('createdAt', descending: true).snapshots()`.
- `lib/widgets/message_bubble.dart`: Hiển thị bong bóng tin nhắn (UID, nội dung, giờ gửi, căn phải/trái theo `isMe`).
- `lib/firebase_options.dart` & `android/app/google-services.json`: File cấu hình kết nối Firebase cho project `flutter-app-hat`.

---

## 3. Quy trình kiểm tra & thiết lập trên máy mới (Windows / Linux)

### Bước 1: Kiểm tra file cấu hình và cài dependencies
1. Đảm bảo sau khi `git clone` vẫn tồn tại đủ 2 file:
   - `lib/firebase_options.dart` (kiểm tra `projectId == 'flutter-app-hat'`)
   - `android/app/google-services.json` (kiểm tra `"package_name": "com.example.flutter_app_chat"`)
2. Chạy cài gói và kiểm tra lỗi tĩnh:
   ```bash
   flutter pub get
   flutter analyze
   flutter test
   ```

### Bước 2: Chạy đúng nền tảng hỗ trợ
**Không chạy `flutter run -d windows`** vì `firebase_options.dart` chưa cấu hình desktop Windows. Hãy chạy trên:
- **Android Emulator / Điện thoại Android:**
  ```bash
  flutter run
  ```
- **Hoặc trình duyệt Chrome (Web):**
  ```bash
  flutter run -d chrome
  ```

### Bước 3: Thêm mã SHA-1 của máy Windows mới (Bắt buộc nếu dùng Google Sign-In trên Android)
Mỗi máy tính có một file `debug.keystore` khác nhau → mã **SHA-1 khác nhau**. Để Google Sign-In chạy ổn định trên máy mới:

1. **Lấy SHA-1 của máy Windows (CMD / PowerShell):**
   ```powershell
   keytool -list -v -keystore "$env:USERPROFILE\.android\debug.keystore" -alias androiddebugkey -storepass android -keypass android
   ```
   *(Nếu dùng Git Bash/Linux: `keytool -list -v -keystore ~/.android/debug.keystore -alias androiddebugkey -storepass android -keypass android`)*
   Copy dòng `SHA1: XX:XX:...`.

2. **Thêm SHA-1 lên Firebase cho app Android `com.example.flutter_app_chat`:**
   - **Cách 1 (Firebase CLI — nhanh nhất):**
     ```bash
     firebase login
     firebase apps:android:sha:create 1:837360818763:android:8ca72fa44f4fd92c490bce <MA_SHA1_MAY_MOI> --project=flutter-app-hat
     ```
   - **Cách 2 (Firebase Console):** Mở `https://console.firebase.google.com/project/flutter-app-hat/settings/general` → mục **Your apps** → chọn **`com.example.flutter_app_chat`** → **Add fingerprint** → dán SHA-1 → **Save**.

3. **Tải lại `android/app/google-services.json`** (nếu cần đồng bộ OAuth mới):
   ```bash
   firebase apps:sdkconfig android 1:837360818763:android:8ca72fa44f4fd92c490bce --project=flutter-app-hat -o android/app/google-services.json
   ```
   *(Xóa file cũ trước nếu CLI báo file đã tồn tại).*

### Bước 4: Kiểm tra cấu hình trên Firebase Console (`flutter-app-hat`)
1. **Authentication:** `https://console.firebase.google.com/project/flutter-app-hat/authentication/providers`
   - Đảm bảo **Google** ở trạng thái `Enabled/Activated`.
   - Đảm bảo **Anonymous** ở trạng thái `Enabled/Activated` (nếu dùng nút *Đăng nhập ẩn danh*).
2. **Cloud Firestore Rules:** `https://console.firebase.google.com/project/flutter-app-hat/firestore/databases/-default-/rules`
   - Đảm bảo Rules **không phải** `allow read, write: if false;`.
   - Rules khuyến nghị:
     ```
     rules_version = '2';
     service cloud.firestore {
       match /databases/{database}/documents {
         match /{document=**} {
           allow read, write: if request.auth != null;
         }
       }
     }
     ```
   - Nhớ bấm **Publish** sau khi sửa.

---

## 4. Bảng chẩn đoán lỗi thường gặp cho Agent

| Hiện tượng / Lỗi | Nguyên nhân | Cách khắc phục |
|---|---|---|
| Chạy được app, gửi tin nhắn nhưng lên web Firebase không thấy gì | 1) Mở nhầm project khác trên web (ví dụ `flutter-firebase-9a892` hoặc `d0511`) hoặc nhìn nhầm tab **Realtime Database** thay vì **Firestore**.<br>2) Firestore Rules chặn ghi (`PERMISSION_DENIED` trong log terminal).<br>3) Chưa F5 trình duyệt khi collection `chat` mới được tạo lần đầu. | Kiểm tra `projectId` trong `lib/firebase_options.dart` (`flutter-app-hat`), mở đúng tab **Firestore → Data**, kiểm tra Rules ở Bước 4 và xem log `flutter run`. |
| `[firebase_auth/admin-restricted-operation]` khi bấm *Đăng nhập ẩn danh* | Chưa bật nhà cung cấp **Anonymous** trong Authentication của project `flutter-app-hat`. | Vào Authentication → Sign-in method → bật **Anonymous** → Save. |
| `No credentials available` khi bấm *Đăng nhập Google* trên Android Emulator | Máy ảo Android chưa đăng nhập tài khoản Google trong Play Store / Settings. | Code trong `lib/main.dart` đã có fallback tự mở trình duyệt qua `FirebaseAuth.instance.signInWithProvider(GoogleAuthProvider())`. Nếu vẫn lỗi, đăng nhập 1 Gmail trong Play Store của máy ảo hoặc kiểm tra SHA-1 máy mới (Bước 3). |
| `UnsupportedError: DefaultFirebaseOptions have not been configured for windows` | Đang chạy `flutter run -d windows`. | Chạy bằng Android Emulator (`flutter run`) hoặc Web (`flutter run -d chrome`). |
| `Oauth client already exists in a different project` khi thêm SHA-1 | Trùng cặp `(applicationId, SHA-1)` với một Firebase project khác. | Đổi `applicationId` trong `android/app/build.gradle.kts`, chạy lại `flutterfire configure --project=flutter-app-hat --platforms=android,ios,macos,web --android-package-name=<new_id> --yes -f`, sau đó thêm SHA-1 và cập nhật `serverClientId` mới trong `lib/main.dart`. |
