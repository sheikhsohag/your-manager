# Your Manager: Project Rules

Master plan: [docs/PROJECT_PLAN.md](docs/PROJECT_PLAN.md)

## উত্তর

- খুব ছোট উত্তর দেবে। শুধু যতটুকু দরকার। লম্বা ব্যাখ্যা, অপশনের তালিকা বা recap না।
- Bengali script-এ লিখবে না। Default English; ইউজার বাংলা বা Banglish-এ লিখলে Banglish-এ উত্তর দেবে। Code, path, command, identifier থাকবে English-এ।

## Spec ছাড়া কাজ না

প্রতিটা feature বা fix এই ক্রমে হবে:

1. **পড়া:** `docs/PROJECT_PLAN.md` আর `docs/specs/`-এর যেসব spec একই অংশ নিয়ে, সেগুলো পড়বে।
2. **আলোচনা:** কী পেলে আর কোন সিদ্ধান্ত বাকি, ছোট করে জানাবে। ইউজার ঠিক না করা পর্যন্ত code লিখবে না।
3. **Spec লেখা:** ঠিক হওয়া design `docs/specs/YYYY-MM-DD_who_what.md`-এ লিখবে (যেমন `2026-12-21_sohag_cpu-collector.md`)।
4. **কাজ:** Spec-এ যা আছে ঠিক ততটুকুই করবে। বাড়তি কিছু লাগলে আগে spec আপডেট করবে।

প্রশ্নের উত্তর আর এক লাইনের fix-এ এই ধাপগুলো লাগবে না।

## Design: সব জায়গায় এক রকম

- রং, font, spacing, radius, shadow, button একটাই design system থেকে আসবে: `docs/design/design-system.md` আর তার token ফাইল।
- প্রথম UI কাজের আগে design system বানাতে হবে, আর ইউজারকে দিয়ে approve করাতে হবে।
- Tauri (PC) আর Flutter (mobile) একই token ব্যবহার করবে। নাম, মান আর রূপ দুই জায়গায় এক।
- Button-এর type নির্দিষ্ট: `primary`, `secondary`, `danger`, `ghost`, `icon`। নতুন type লাগলে আগে design system-এ যোগ করবে।
- Hard-coded রং, আলাদা height/padding/radius বা এককালীন hover style চলবে না।
- একই কাজের UI (list, form, dialog, alert, empty state, loading) সব module-এ একই component দিয়ে হবে।

## Code pattern: সব module-এ এক রকম

- প্রতিটা module (`mod-*`) একই গঠনে থাকবে: `collector/service → storage → api → ui`।
- নতুন module বানানোর সময় আগের কোনো module-এর গঠন অনুসরণ করবে।
- টাকা সবসময় `i64` পয়সায়। Sync হওয়া টেবিলে `id` (UUIDv7), `updated_at`, `device_id`, `deleted`, `version` থাকবে।
- যেটা undo করা যায় না, সেটা কখনো নিজে থেকে করবে না।

## যাচাই

- কাজ শেষ মানে চালিয়ে দেখা: test, binary চালানো, DB-তে row দেখা। শুধু compile হলে চলবে না।
- যেটা যাচাই করা যায়নি, শেষে "যাচাই হয়নি" বলে আলাদা করে লিখবে।
