# তানভীরের গল্প — "প্রথমে নিজেকে টাকা দাও" (Animation Video)

Audio + SRT থেকে তৈরি ১০৮০p animation-style storytelling video।

## ফাইল
- `tanvir_golden_rule.mp4` — চূড়ান্ত ভিডিও (1920×1080, 30fps, 2 মিনিট ৩৫ সেকেন্ড, AAC অডিও)
- `tanvir_golden_rule.srt` — সাবটাইটেল (বাংলা, অডিওর সাথে sync করা)

## যেভাবে বানানো হয়েছে
1. অডিওর শব্দ-বিরতি (energy pause) বিশ্লেষণ করে ১১টি দৃশ্যে (scene) ভাগ করা হয়েছে — প্রতিটি paragraph-এর timing speech-rate-consistent DP alignment দিয়ে মেলানো।
2. প্রতিটি দৃশ্যের জন্য AI দিয়ে cinematic image জেনারেট করা হয়েছে (Black Forest API)।
3. প্রতিটি দৃশ্যে Ken Burns (zoom/pan) motion + crossfade প্রয়োগ করা হয়েছে।
4. বাংলা সাবটাইটেল HarfBuzz shaping + FreeType rendering (Noto Sans Bengali) দিয়ে frame-এ burn করা হয়েছে।
5. ffmpeg দিয়ে সব সেগমেন্ট কনক্যাট করে অডিও মেক্স করা হয়েছে (শেষে fade-out সহ)।
