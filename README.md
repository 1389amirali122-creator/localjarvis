# LocalJarvis — دستیار هوشمند کاملاً آفلاین Android

<div dir="rtl">

یک اپلیکیشن Android کاملاً آفلاین برای اجرای مدل‌های زبانی روی دستگاه. از دو فرمت مدل پشتیبانی می‌کند:

- **GGUF** (با llama.cpp روی CPU) — برای تمام دستگاه‌ها
- **LiteRT-LM** (`.litertlm` با GPU acceleration) — برای دستگاه‌های با GPU Mali/Adreno/Exynos

## ✨ ویژگی‌ها

### مدل‌های زبانی
- ✅ اجرای GGUF با llama.cpp (b3600) — کاملاً آفلاین روی CPU
- ✅ اجرای `.litertlm` با LiteRT-LM SDK — GPU accelerated
- ✅ بارگذاری دستی مدل‌ها از حافظه دستگاه
- ✅ دانلود مستقیم مدل‌های پیشنهادی از HuggingFace
- ✅ پشتیبانی از mmproj (مدل‌های بینایی مثل LLaVA)

### صوت
- ✅ STT فارسی (Android SpeechRecognizer — آفلاین)
- ✅ TTS فارسی (Android TextToSpeech)
- ✅ دکمه میکروفون در صفحه چت
- ✅ خواندن خودکار پاسخ‌ها

### رابط کاربری
- ✅ طراحی Liquid Glass با گوشه‌های گرد
- ✅ تم تیره علمی-تخیلی (Jarvis style)
- ✅ پشتیبانی کامل RTL فارسی
- ✅ Jetpack Compose

## 📱 پیش‌نیازها

- **Android 8.0+** (API 26+)
- **arm64-v8a** (تمام گوشی‌های ۶۴-بیت امروزی)
- **حداقل ۴ گیگابایت RAM** (برای مدل‌های ۱B)
- **۶+ گیگابایت RAM** برای مدل‌های بزرگ‌تر مثل Gemma 3 4B

## 🔧 Build کردن

### پیش‌نیازهای build

1. **JDK 17+**
   ```bash
   # Linux
   sudo apt install openjdk-17-jdk
   # Mac
   brew install openjdk@17
   ```

2. **Android SDK** با این کامپوننت‌ها:
   - Platform-tools
   - platforms;android-35
   - build-tools;34.0.0
   - ndk;26.2.11394342 (فقط برای rebuild JNI)

3. **حداقل ۸ گیگابایت RAM** برای build

### مراحل build

1. کلون کردن پروژه:
   ```bash
   git clone <repo-url>
   cd localjarvis
   ```

2. تنظیم Android SDK:
   ```bash
   echo "sdk.dir=/path/to/android-sdk" > local.properties
   # یا تنظیم environment variable:
   export ANDROID_HOME=/path/to/android-sdk
   ```

3. Build APK debug:
   ```bash
   # Linux/Mac
   ./gradlew assembleDebug

   # Windows
   gradlew.bat assembleDebug
   ```

4. APK در مسیر زیر ساخته می‌شود:
   ```
   app/build/outputs/apk/debug/app-debug.apk
   ```

### Build release (امضا شده)

```bash
# 1. ساخت keystore (یک بار)
keytool -genkey -v -keystore release.keystore -alias localjarvis \
  -keyalg RSA -keysize 2048 -validity 10000

# 2. Build release
./gradlew assembleRelease -Pandroid.injected.signing.store.file=release.keystore \
  -Pandroid.injected.signing.store.password=YOUR_PASSWORD \
  -Pandroid.injected.signing.key.alias=localjarvis \
  -Pandroid.injected.signing.key.password=YOUR_PASSWORD
```

## 🏗️ Build مجدد JNI (اختیاری)

کتابخانه‌های native (`libllama.so`, `libggml.so`, `liblocaljarvis.so`) از قبل در `app/src/main/jniLibs/arm64-v8a/` قرار دارند. اگر می‌خواهید آن‌ها را از سورس rebuild کنید:

```bash
# 1. Clone llama.cpp
git clone --depth 1 --branch b3600 https://github.com/ggerganov/llama.cpp.git /tmp/llama.cpp

# 2. Build برای Android arm64
export NDK=/path/to/android-sdk/ndk/26.2.11394342
mkdir -p /tmp/llama-build && cd /tmp/llama-build
cmake /tmp/llama.cpp \
  -DCMAKE_TOOLCHAIN_FILE=$NDK/build/cmake/android.toolchain.cmake \
  -DANDROID_ABI=arm64-v8a \
  -DANDROID_PLATFORM=android-26 \
  -DANDROID_STL=c++_shared \
  -DLLAMA_BUILD_TESTS=OFF \
  -DLLAMA_BUILD_EXAMPLES=OFF \
  -DLLAMA_BUILD_SERVER=OFF \
  -DBUILD_SHARED_LIBS=ON \
  -DCMAKE_BUILD_TYPE=Release \
  -DGGML_OPENMP=OFF \
  -DGGML_NATIVE=OFF
make -j$(nproc) llama ggml

# 3. کپی کتابخانه‌ها
cp /tmp/llama-build/src/libllama.so app/src/main/jniLibs/arm64-v8a/
cp /tmp/llama-build/ggml/src/libggml.so app/src/main/jniLibs/arm64-v8a/

# 4. Build JNI bridge
mkdir -p /tmp/jni-build && cd /tmp/jni-build
cmake app/src/main/cpp \
  -DCMAKE_TOOLCHAIN_FILE=$NDK/build/cmake/android.toolchain.cmake \
  -DANDROID_ABI=arm64-v8a \
  -DANDROID_PLATFORM=android-26 \
  -DANDROID_STL=c++_shared \
  -DCMAKE_BUILD_TYPE=Release
make -j$(nproc)
cp liblocaljarvis.so app/src/main/jniLibs/arm64-v8a/

# 5. کپی libc++_shared.so
cp $NDK/toolchains/llvm/prebuilt/linux-x86_64/sysroot/usr/lib/aarch64-linux-android/libc++_shared.so \
   app/src/main/jniLibs/arm64-v8a/
```

سپس در `app/build.gradle.kts` بخش `externalNativeBuild` را از حالت comment خارج کنید.

## 📦 مدل‌های پیشنهادی

### GGUF (CPU — با llama.cpp)
| مدل | حجم | RAM لازم | سرعت تقریبی |
|------|------|---------|-------------|
| TinyLlama-1.1B-Chat-Q4_K_M | 650MB | 1.5GB | 8-12 tok/s |
| Llama-3.2-1B-Instruct-Q4_K_M | 800MB | 2GB | 5-8 tok/s |
| Qwen2.5-1.5B-Instruct-Q4_K_M | 1GB | 2.5GB | 4-6 tok/s |
| Gemma-3-4B-it-QAT-Q4_K_M | 2.5GB | 5GB | 2-4 tok/s |
| Phi-3.5-mini-instruct-Q4_K_M | 2.2GB | 5GB | 2-4 tok/s |

### LiteRT-LM (GPU — با LiteRT-LM SDK)
| مدل | حجم | RAM لازم | سرعت تقریبی |
|------|------|---------|-------------|
| gemma-4-E2B-it-gpu.litertlm | 2.4GB | 6GB | 15-25 tok/s (GPU) |

مدل‌های LiteRT-LM روی GPU بسیار سریع‌تر از GGUF روی CPU هستند.

## 🎯 استفاده

1. **نصب APK** روی گوشی Android 8.0+
2. در تب **مدل‌ها**:
   - روی «فایل GGUF» یا «فایل .litertlm» بزنید و فایل مدل را از حافظه انتخاب کنید
   - یا از بخش «مدل‌های پیشنهادی» دانلود مستقیم از HuggingFace
3. در تب **گفتگو**:
   - تایپ کنید یا دکمه میکروفون را بزنید
   - پاسخ‌ها کاملاً آفلاین روی دستگاه تولید می‌شوند
4. در تب **تنظیمات**:
   - تنظیم STT/TTS
   - تنظیم پارامترهای inference (context size, threads, temperature)

## 📁 ساختار پروژه

```
localjarvis/
├── app/
│   ├── src/main/
│   │   ├── cpp/                          # پل JNI (C++)
│   │   │   ├── CMakeLists.txt
│   │   │   └── llama_jni.cpp
│   │   ├── jniLibs/arm64-v8a/            # کتابخانه‌های native prebuilt
│   │   │   ├── libllama.so               # llama.cpp
│   │   │   ├── libggml.so                # GGML backend
│   │   │   ├── liblocaljarvis.so         # پل JNI
│   │   │   └── libc++_shared.so
│   │   ├── java/com/localjarvis/
│   │   │   ├── LocalJarvisApp.kt
│   │   │   ├── MainActivity.kt
│   │   │   ├── native/                   # موتورهای inference
│   │   │   │   ├── LlamaEngine.kt        # GGUF (llama.cpp)
│   │   │   │   ├── LiteRTEngine.kt       # LiteRT-LM (GPU)
│   │   │   │   └── EngineRouter.kt       # مسیریابی خودکار
│   │   │   ├── audio/                    # STT/TTS
│   │   │   ├── data/                     # data layer
│   │   │   │   ├── agent/LocalAgent.kt
│   │   │   │   ├── hf/                   # HuggingFace client
│   │   │   │   └── SettingsRepository.kt
│   │   │   └── ui/                       # Jetpack Compose UI
│   │   │       ├── theme/                # Liquid Glass theme
│   │   │       ├── chat/
│   │   │       ├── modelhub/
│   │   │       └── settings/
│   │   ├── res/                          # resources
│   │   └── AndroidManifest.xml
│   ├── build.gradle.kts
│   └── proguard-rules.pro
├── gradle/wrapper/
├── scripts/                              # اسکریپت‌های build
│   ├── build-native-linux.sh
│   ├── build-native-mac.sh
│   └── build-apk.sh
├── docs/                                 # مستندات
├── build.gradle.kts
├── settings.gradle.kts
├── gradle.properties
└── gradlew
```

## 🔧 تکنولوژی‌ها

| کامپوننت | تکنولوژی | نسخه |
|----------|----------|------|
| UI | Jetpack Compose | BOM 2024.02.00 |
| زبان | Kotlin | 2.0.21 |
| Build | Gradle | 8.7 |
| AGP | Android Gradle Plugin | 8.5.0 |
| GGUF Inference | llama.cpp | b3600 |
| LiteRT-LM | Google LiteRT-LM SDK | 0.13.0 |
| Networking | OkHttp | 4.12.0 |
| JSON | kotlinx.serialization | 1.6.2 |
| Storage | DataStore | 1.0.0 |
| NDK | Android NDK | 26.2.11394342 |

## 📝 لایسنس

MIT License — آزاد برای استفاده شخصی و تجاری.

## 🤝 مشارکت

Pull Request و Issue welcome!

## 📞 تماس

برای سؤالات و مشکلات، Issue باز کنید.

</div>

---

## English Summary

LocalJarvis is a fully offline Android AI assistant that runs LLM models directly on the device. It supports both GGUF (via llama.cpp on CPU) and LiteRT-LM (`.litertlm` via Google's LiteRT-LM SDK with GPU acceleration). Features include Persian STT/TTS, Liquid Glass UI, and a model hub with direct HuggingFace downloads.

**Requirements:** Android 8.0+, arm64-v8a, 4-6GB+ RAM depending on model.

**Build:** `./gradlew assembleDebug` with JDK 17+ and Android SDK 35.
