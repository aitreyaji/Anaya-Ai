Anaya v1.6.0 (fixed)

Kaise chalayein:
- Is folder ko Netlify / GitHub Pages / kisi hosting par daal do (ya Chrome mein index.html kholo).
  Mic (Speak button) file:// par aksar kaam nahi karta, hosted link par karta hai.
- Settings -> AI Brain mein provider chuno aur API key daalo (bina key ke basic offline replies aate hain).
  Recommended: Google Gemini (free key: aistudio.google.com/apikey) ya Groq (console.groq.com/keys).
  OpenRouter free ki limit roz ~50 requests hai; 429 error ka matlab wahi limit khatam hui.

Voice (free, koi API nahi):
- Auto mode sabse acchi Hindi LADKI ki voice chunta hai, male voices (Madhur, Hemant...) skip karta hai.
- Style: Cute girl / Soft / Normal.
- "Hindi pronunciation sudhaaro" ON rakho: Roman Hindi ko bolne se pehle Devanagari mein badal deta hai.
- Best awaaz: Android = Google Speech Services me Hindi (India) download | Edge = Microsoft Swara (Natural) | iPhone = Lekha.

Fix kiye gaye bugs:
 1. Numbers/#/* bolne se pehle delete ho jaate the (emoji regex galat).
 2. "nahi", "this" jaise words ko hi/hello samajh leta tha.
 3. 2+3*4 = 20 aata tha, ab 14. 0.1+0.2 ab 0.3.
 4. Mobile CSS toota tha (.@media), sidebar close button kabhi dikhta nahi tha.
 5. Lambe jawab beech me kat jaate the (Chrome bug), ab sentence-wise bolta hai.
 6. Voice list khaali aane par (Android) pehla jawab bina voice ke jata tha.
 7. Error messages chat history me save hokar AI ko bhej diye jaate the.
 8. Save AI settings baar-baar alert deta tha, Settings kholne par default endpoint/model gayab ho jaate the.
 9. Duplicate functions + ElevenLabs ka bacha hua code hata diya.
10. Chat delete ka option nahi tha; mic ke errors dikhte nahi the; 60s timeout nahi tha.
11. Bina API key ke ab offline replies aate hain (pehle sirf error).
12. AI ko ladki ki tarah (rahi hoon / karti hoon) aur chhote voice-friendly jawab dene bole gaye hain.

v1.7.0: Realistic Indian girl voice via Google Gemini TTS (same Gemini key). Settings -> Voice -> 'Realistic Indian girl voice'.
  Free-tier limit/error par apne aap phone voice par chali jaati hai (1 min cooldown).