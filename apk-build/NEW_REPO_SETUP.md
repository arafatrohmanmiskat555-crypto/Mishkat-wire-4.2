# MISKAT WIRE Version 4.2 (V4.2) — নতুন GitHub Repository ও APK Build গাইড

## ১. AI Studio-তে অ্যাপ Publish করুন (সবচেয়ে জরুরি)
1. AI Studio-র উপরের ডানদিকের **Publish** বাটনে ক্লিক করে নতুন **V4.2** ভার্সনটি লাইভ করুন।
2. লাইভ সার্ভার URL: `https://mishkat-bd-8900.ai.studio`
3. Publish না করলে নতুন APK-ও পুরোনো সার্ভারের Privacy, Seen Tick ও Last Seen লজিক ব্যবহার করবে।

## ২. (ঐচ্ছিক কিন্তু সুপারিশকৃত) Free TURN Server সেটআপ
বাংলাদেশের 4G/5G নেটওয়ার্কের মধ্যে নির্ভরযোগ্য Voice/Video কলের জন্য AI Studio Secrets-এ সেট করতে পারেন:
- `METERED_TURN_DOMAIN` ও `METERED_TURN_API_KEY`
অথবা:
- `TURN_URLS`, `TURN_USERNAME`, `TURN_CREDENTIAL`

## ৩. নতুন GitHub Repository তৈরি ও কোড পুশ
1. GitHub-এ সম্পূর্ণ নতুন একটি Repository খুলুন (যেমন: `miskat-wire-v4-2`)।
2. AI Studio থেকে এই প্রজেক্টের সব ফাইল নতুন Repository-তে Sync/Push করুন।
3. **গুরুত্বপূর্ণ:** AI Studio sync অনেক সময় `.github/workflows/` ফোল্ডার বাদ দেয়। তাই GitHub-এ ম্যানুয়ালি:
   - নতুন ফাইল তৈরি করুন: `.github/workflows/build-apk.yml`
   - `apk-build/build-android-apk.yml` ফাইলের সম্পূর্ণ কনটেন্ট কপি করে পেস্ট করুন এবং **Commit** করুন।

## ৪. (ঐচ্ছিক) Background Push Notification (FCM)
GitHub Repo → **Settings → Secrets and variables → Actions → New repository secret**:
- Name: `GOOGLE_SERVICES_JSON`
- Value: `com.miskatwire.chat`-এর `google-services.json` ফাইলের সম্পূর্ণ JSON।

## ৫. MISKAT WIRE v4.2 APK Build ও Download
1. GitHub Repo → **Actions** ট্যাব → **Build MISKAT WIRE APK v4.2** নির্বাচন করুন।
2. **Run workflow** ক্লিক করুন (URL: `https://mishkat-bd-8900.ai.studio`)।
3. Build সফল হলে **Artifacts** থেকে **`MISKAT-WIRE-v4.2-APK`** ডাউনলোড করে unzip করুন।
4. ভেতরে পাবেন: **`MISKAT-WIRE-v4.2.apk`** (`versionName: 4.2`, `versionCode: 421+`)।

## ৬. ফোনে V4.2 টেস্ট চেকলিস্ট
1. **Chat Lock (Real Phone Security):** কোনো চ্যাট Lock বা Unlock করতে গেলে সরাসরি ফোনের আসল Fingerprint / Face Unlock / Screen Lock (PIN, Pattern বা Password) চাইবে। Cancel বা ভুল হলে চ্যাট খুলবে না বা লক পরিবর্তন হবে না।
2. **Privacy (WhatsApp-এর মতো):**
   - `Everyone` → Contact List-এ Save না থাকা নাম্বার থেকেও Profile Photo, Last Seen, Online এবং About দেখা যাবে।
   - `My Contacts` → শুধু যাঁরা Contact List-এ Save আছেন তাঁরা দেখবেন।
   - `Nobody` → কেউই দেখতে পাবে না।
3. **Seen Status Tick:** মেসেজ পাঠালে ১টি ধূসর টিক (`sent`), পৌঁছালে ২টি ধূসর টিক (`delivered`), এবং দেখলে Chat List ও Inbox—দুই জায়গাতেই স্পষ্ট ২টি নীল টিক (`seen`)।
4. **প্রথম Emoji-তেই Send বাটন:** চ্যাট বক্সে কোনো টেক্সট না লিখেই মাত্র ১টি Emoji দিলে সঙ্গে সঙ্গে Camera সরে গিয়ে Send বাটন দেখাবে এবং Emoji-only মেসেজ পাঠানো যাবে।
5. **পুরোনো সব ফিচার:** Last Seen (V4.1), Two-way Voice/Video Call, Reaction, End Call notification এবং Back Button আগের মতোই কাজ করছে কিনা যাচাই করুন।
