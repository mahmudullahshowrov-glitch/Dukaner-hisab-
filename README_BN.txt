Dokan Hisab — Android Studio project

এই ZIP-এ Android WebView wrapper project দেওয়া হয়েছে। মূল HTML অ্যাপটি Android app-এর assets-এর মধ্যে রাখা আছে, তাই অ্যাপটি ইন্টারনেট ছাড়াও চালু হতে পারবে।

APK তৈরি:
1. কম্পিউটারে Android Studio ইনস্টল করুন।
2. ZIP Extract করুন।
3. Android Studio > Open থেকে Dokan_Hisab_Android_Project ফোল্ডারটি খুলুন।
4. Gradle sync শেষ হওয়া পর্যন্ত অপেক্ষা করুন এবং প্রয়োজন হলে Android SDK Platform 35 ইনস্টল করুন।
5. Build > Build Bundle(s) / APK(s) > Build APK(s) নির্বাচন করুন।
6. APK সাধারণত app/build/outputs/apk/debug/app-debug.apk-এ পাওয়া যাবে।

Play Store AAB:
Build > Generate Signed Bundle / APK > Android App Bundle নির্বাচন করুন।
নিজের release keystore তৈরি/নির্বাচন করে signed AAB তৈরি করুন।

গুরুত্বপূর্ণ:
- এটি Android Studio project source; এই ZIP নিজে APK নয়।
- এই পরিবেশে Android SDK/Gradle দিয়ে APK compile ও device test করা হয়নি।
- অ্যাপের হিসাব এই ডিভাইসের WebView local storage-এ থাকে। অ্যাপ uninstall বা app data clear করলে ডেটা মুছে যেতে পারে; Settings থেকে JSON backup রাখুন।
- applicationId বর্তমানে com.dokanhisab.app। Play Store-এ প্রকাশের আগে নিজের স্থায়ী unique package ID নির্ধারণ করুন।


শুধু Android মোবাইল দিয়ে APK বানানোর পদ্ধতি (GitHub cloud build):
1. GitHub অ্যাকাউন্ট খুলুন/লগইন করুন: https://github.com
2. New repository তৈরি করুন; নাম দিন Dokan-Hisab এবং Public বা Private রাখুন।
3. প্রজেক্টের ZIP ফোনে Extract করুন।
4. GitHub ওয়েবসাইটে repository খুলে Add file > Upload files নির্বাচন করুন।
5. Extract করা প্রজেক্টের ভেতরের সব ফাইল ও .github ফোল্ডারসহ আপলোড করে Commit changes দিন।
6. Repository-এর Actions ট্যাবে যান। "Build Dokan Hisab APK" workflow নির্বাচন করে Run workflow চাপুন।
7. Build সফল হলে workflow run-এর নিচে Artifacts থেকে Dokan-Hisab-debug-APK ZIP ডাউনলোড করুন।
8. ZIP Extract করে app-debug.apk ফোনে ইনস্টল করুন। Android চাইলে Settings-এ ওই উৎস থেকে Install unknown apps অনুমতি দিতে হবে।

নোট: GitHub-এর cloud runner APK compile করে; ফোনে Android Studio লাগবে না। GitHub account ও ইন্টারনেট প্রয়োজন। Debug APK পরীক্ষার জন্য; Play Store-এর জন্য signed release AAB আলাদাভাবে তৈরি করতে হবে।
