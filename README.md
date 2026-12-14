# MR Uncensored — টেক টিপস

Programming, mobile tricks, website settings and uncommon digital tips — ধাপে ধাপে।

## ১. আপনার ফোন স্লো? এই সেটিংটি ট্রাই করে দেখতে পারেন

Developer options থেকে ৩টা animation scale 0.5x করে দিলে অ্যাপ খুলবে ঝটপট।

- সহজ উপায়: Settings-এর search-এ "Build number" লিখুন → ৭ বার ট্যাপ করুন → search-এ "Developer options" খুলুন
- সার্চ না থাকলে: Settings → About phone → Build number → ৭ বার ট্যাপ করুন
- Drawing অংশে Window / Transition / Animator scale → প্রতিটা 0.5x

## ২. Google-এ প্রো-দের মতো সার্চ করুন

- `site:youtube.com python` — শুধু ওই ওয়েবসাইটের রেজাল্ট
- `"python tutorial"` — হুবহু ওই কথাটাই খুঁজবে
- `filetype:pdf` — শুধু PDF ফাইল
- `apple -fruit` — ওই শব্দের রেজাল্ট বাদ

## ৩. মাত্র ৪ লাইন Python-এ QR কোড

```bash
pip install "qrcode[pil]"
```

```python
import qrcode
img = qrcode.make("MR Uncensored")
img.save("qr.png")
```

মাঝের লাইনে যেকোনো লেখা, নম্বর বা লিংক বসালেই হবে।

---
প্রতিদিন এমন uncommon টিপস পেতে follow করে রাখুন।
