# Amar Gallery

**মালিক ও উদ্ভাবক: মোঃ মিলন মিয়া (Milon2526)।**
এই সফটওয়্যারটি Amar Gallery নামে একমাত্র তাঁরই; অন্য কারো নামে চালানো যাবে না।
**Owner and creator: Md. Milon Mia (Milon2526). Amar Gallery belongs solely to him.**

Aves Gallery (deckerst/aves, BSD 3-Clause) ভিত্তি করে বানানো গ্যালারি অ্যাপ,
Screenshot Guard আর নিজের Photo Edit (crop, rotate, flip, filter, আলো-রং, লেখা, আঁকা) ফিচারসহ। সেভ করলে নতুন ছবি হয়, আসল ছবি নষ্ট হয় না। আসল লেখকের নাম ও লাইসেন্সের লেখা রাখা হয়েছে।

Drawer-এর "টুলস"-এ আছে: প্রাইভেট ভল্ট (PIN + ফিঙ্গারপ্রিন্ট), ডুপ্লিকেট ছবি খোঁজা,
কোলাজ, ভিডিও কাটা, ছবি থেকে লেখা তোলা (OCR, ইংরেজি/সংখ্যা), ছবি থেকে PDF।
Gmail লগইন + Drive ব্যাকআপ এখনো চালু হয়নি — মালিকের Google সেটআপ লাগবে।

- App name: Amar Gallery
- Package: com.milon.amargallery
- Version: 13.12.0 (144)
- Upstream base: deckerst/aves @ d9cf3ea321772c01a1049d02e2c6016b6e497018 (v1.15.14 libre)

## ডাউনলোড ও আপডেট

- সরাসরি APK: GitHub **Releases** পেজ থেকে `AmarGallery-<version>.apk` নামাও।
  (সবার জন্য সরাসরি ডাউনলোড চালু হতে repo **public** থাকতে হবে।)
- আপডেট: অ্যাপের ভিতরেই ডাউনলোড হয়ে ইনস্টল খুলবে (progress দেখা যাবে)। আগের Amar Gallery **মুছতে হবে না** — নতুন APK ওপরেই বসবে,
  কারণ প্রতিটা ভার্সন একই স্থায়ী signing key দিয়ে সাইন করা।
- অ্যাপের ভিতর থেকে আপডেট: অ্যাপ খুললেই প্রতিবার Release দেখে; নতুন
  ভার্সন থাকলে জানায়, "আপডেট করো" চাপলে সরাসরি APK ডাউনলোড হয়।
  Settings/About-এ "আপডেট দেখো" বোতামেও নিজে দেখা যায়।

## নতুন ভার্সন বের করা

1. `patches/amar.patch`-এ ভার্সন বাড়িয়ে push করো।
2. Tag দাও, যেমন `v13.3.0` — Actions নিজে APK বানিয়ে Release-এ তুলে দেবে।

এই repo-তে শুধু আমাদের বদলগুলোর প্যাচ (`patches/amar.patch`) আর
GitHub Actions workflow আছে। Actions আসল Aves সোর্স নামিয়ে প্যাচ লাগিয়ে
APK বানায়।

লাইসেন্স: Aves BSD 3-Clause — আসল লেখকের নাম ও লাইসেন্সের লেখা রাখতে হবে।
