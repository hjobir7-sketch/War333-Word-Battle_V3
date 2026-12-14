WAR WORD BATTLE V8.8.4 — GROQ AI DO‘ST

AI Do‘st endpointi Groq OpenAI-compatible API ga yo‘naltirildi.
Render Environment Variables:
- GROQ_API_KEY = Groq Console'dan olingan maxfiy kalit
- GROQ_MODEL = openai/gpt-oss-120b (ixtiyoriy; standart qiymat shu)

Deploy:
1. ZIPni oching.
2. wwb_work ichidagi barcha fayllarni GitHub repository boshiga yuklab, eski fayllarni almashtiring.
3. Render deploy qiling.
4. Render > Environment da GROQ_API_KEY qo‘shing.

Eslatma: /api/friend Groq orqali ishlaydi. /api/tutor va /api/tts hali OPENAI_API_KEY talab qiladi.
API kalitlarini hech qachon frontendga yoki ommaviy repoga joylamang.
