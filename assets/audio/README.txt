Taruh file cadangan lokal buat pemutar musik di sini.

Playlist-nya diatur di src/data/audio.js. Tiap track punya:
  - audio.cdn   -> URL online (jsDelivr / Supabase Storage / Cloudflare R2 dll)
  - audio.local -> path lokal ke file di folder ini, contoh: /assets/audio/track-1.mp3

Kalau CDN gagal/404, pemutar otomatis switch ke file lokal (lihat
AudioPlayer.astro, sama persis logikanya kaya SmartImage.astro buat gambar).
