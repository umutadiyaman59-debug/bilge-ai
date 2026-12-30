# Bilge

[Build checks](https://github.com/umutadiyaman59-debug/bilge-ai/actions) · [Mobil görünüm](docs/mobile.webp) · [Türkçe](#türkçe)

Bilge is a Turkish and English chat interface built with React, TypeScript and Vite. Start a conversation, read a streamed reply and export the exchange as a PDF.

![Local production build with no conversation history](docs/desktop.webp)

## Run the interface

Use Node 22 and npm from the repository root.

```sh
npm ci
npm run dev -- --host 127.0.0.1
```

Open http://localhost:8080. To check the production interface run `npm run build` and `npm run preview`. A static preview does not run the server functions.

## Where a message goes

- The React client lives in `src/`. The separate `bilge/` folder is not the root build.
- The production chat adapter calls [api/chat.js](api/chat.js), which reads `GROQ_API_KEY` on the server. The development proxy follows a different path.
- Keep private credentials out of browser builds. Vite exposes variables prefixed with `VITE_`. Use test data for interface previews.
- [Language settings](src/contexts/LanguageContext.tsx) and [chat services](src/services/) are good starting points for contributors.

## Türkçe

Bilge, Türkçe ve İngilizce sohbet etmek için geliştirdiğim bir arayüz. Yanıt geldikçe metni okuyabilir, konuşmayı PDF olarak dışa aktarabilirsin. Proje kökünde yukarıdaki komutları çalıştır. Yerel önizleme sunucu işlevlerini başlatmaz. Ekran görüntüsü örnek hesabın boş sohbet sayfasını gösterir.
