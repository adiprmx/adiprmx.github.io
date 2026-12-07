Fallback lokal khusus header profil (prioritas 2 dual-path, dipakai
otomatis lewat onerror kalau CDN di bawah gagal/404):

  banner.jpg    disarankan 1500x500 (rasio 3:1), dipakai kalau
                https://images.unsplash.com/... putus
  profile.jpg   disarankan 400x400 (persegi), dipakai kalau
                https://github.com/adiprmx.png putus

Taruh dua file itu persis dengan nama di atas. Aset lain (banner
tech-stack lama, cover proyek, dll) tetap di /assets/img/ — folder
ini ("images", bukan "img") khusus buat avatar & banner profil sesuai
path yang diset di src/data/portfolio.js.
