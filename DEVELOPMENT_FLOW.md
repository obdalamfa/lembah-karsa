# Lembah Karsa — Development Flow
## RnD, Gameplay Polish & Iterasi

---

## Gambaran Umum

Game ini adalah farming RPG bertema Indonesia (Harvest Moon + Rune Factory style) berbasis Python/Pygame-CE. Flow ini dirancang untuk memandu pengembangan dari fitur baru, riset gameplay, hingga pemolesan kualitas.

---

## Fase 0 — Setup & Baseline (Sebelum Iterasi Apapun)

```
[ Clone / Pull ] → [ Jalankan main.py ] → [ Catat bug/feel yang ada ]
      ↓
[ Baca data.py untuk memahami konten ]
[ Baca state.py untuk memahami save system ]
      ↓
[ Buat branch fitur: git checkout -b feat/<nama> ]
```

**Checklist sebelum mulai:**
- [ ] Game bisa dijalankan tanpa error (`python main.py`)
- [ ] Save/Load bekerja (F5 simpan, F9 load)
- [ ] Semua scene bisa diakses
- [ ] FPS stabil di 60

---

## Fase 1 — RnD (Research & Discovery)

Tujuan: menemukan apa yang perlu diperbaiki atau ditambahkan berdasarkan data nyata.

### 1A. Gameplay Feel Audit
Mainkan game selama 1 siklus penuh (1 tahun in-game = 4 musim × 28 hari). Catat:

| Aspek | Pertanyaan | Skala (1-5) |
|-------|-----------|-------------|
| **Movement** | Apakah gerakan terasa responsif? | |
| **Farming Loop** | Apakah menanam-merawat-panen terasa rewarding? | |
| **Economy** | Apakah gold mudah/sulit didapat? Apakah ada sink? | |
| **NPC Engagement** | Apakah interaksi NPC terasa bermakna? | |
| **Quest Pacing** | Apakah quest terasa terlalu lambat/cepat? | |
| **Supernatural** | Apakah elemen supranatural menambah excitement? | |
| **Day/Night Cycle** | Apakah ada tekanan waktu yang fun? | |

### 1B. Identifikasi Friction Points
Friction = momen di mana pemain berhenti atau frustrasi. Kategorikan:

```
FRICTION LOG
─────────────────────────────────────────────
[ ] Tutorial/Onboarding  — apakah pemain baru tahu apa yang harus dilakukan?
[ ] Control Clarity      — apakah semua tombol terasa intuitif?
[ ] Feedback Loop        — apakah aksi pemain langsung ada responnya?
[ ] Progression Clarity  — apakah pemain tahu apa yang akan unlock berikutnya?
[ ] Save Anxiety         — apakah pemain takut kehilangan progress?
─────────────────────────────────────────────
```

### 1C. Benchmark Referensi
Riset singkat terhadap game serupa untuk inspirasi mekanik:

| Game | Mekanik yang Relevan | Bisa Diadaptasi? |
|------|---------------------|-----------------|
| Harvest Moon: Back to Nature | Energy system, gift-giving | Ya |
| Stardew Valley | Skill leveling, artifact | Ya |
| Rune Factory | Combat + farming hybrid | Partial |
| Okami | Nature/spiritual theme | Inspirasi art |
| Spiritfarer | NPC relationship depth | Ya |

---

## Fase 2 — Backlog & Prioritas

Setelah RnD, buat atau update backlog dengan format ini:

```
PRIORITAS ITEM FORMAT:
[P1] Kritikal   — game-breaking atau sangat mengurangi fun
[P2] Penting    — menambah nilai signifikan
[P3] Nice-to-have — polish tambahan
[P4] Riset      — perlu diuji dulu sebelum commit
```

### Backlog Awal (Berdasarkan State Game Saat Ini)

**[P1] — Kritikal**
- [ ] Energy/Stamina system — saat ini tidak ada batasan aksi per hari
- [ ] Tutorial interaktif — pemain baru tidak dibimbing
- [ ] Sound feedback lebih kaya — aksi penting butuh audio response

**[P2] — Penting**
- [ ] Combat system untuk supernatural creature (bukan hanya tangkap)
- [ ] NPC jadwal lebih dinamis — reaksi terhadap cuaca/musim
- [ ] Mini-map atau petunjuk arah quest
- [ ] Item description di inventory
- [ ] Fishing system (umum di farming RPG Indonesia)

**[P3] — Polish**
- [ ] Screen shake saat tebang pohon / event dramatis
- [ ] Transisi scene yang lebih smooth
- [ ] Achievement / milestone notification
- [ ] Seasonal BGM yang berbeda (procedural variation)
- [ ] NPC memori — ingat hadiah sebelumnya

**[P4] — Riset**
- [ ] Crafting system (apakah menambah depth atau complexity?)
- [ ] Multiple ending (evaluasi setelah main quest stabil)
- [ ] Co-op / asynchronous multiplayer (jauh, tapi riset worth it)

---

## Fase 3 — Sprint Pengembangan

### Siklus Sprint (2 Minggu Per Sprint)

```
Hari 1-2   : DESAIN  — tulis spec fitur (1 halaman max)
Hari 3-8   : IMPLEMENT — koding & test incremental  
Hari 9-11  : PLAYTEST — mainkan, catat rasa
Hari 12-13 : POLISH   — fix friction, tuning angka
Hari 14    : REVIEW & COMMIT — merge ke main, dokumentasi
```

### Template Spec Fitur (1 Halaman)

```markdown
## Fitur: [NAMA]
**Sprint:** #X  
**Prioritas:** P1/P2/P3

### Masalah yang Diselesaikan
[1-2 kalimat]

### Solusi yang Diusulkan
[Deskripsi mekanik, bukan implementasi teknis]

### Kriteria Selesai
- [ ] [Kondisi testable 1]
- [ ] [Kondisi testable 2]

### Angka Awal (bisa diubah saat playtest)
- Parameter A: X
- Parameter B: Y

### Risiko
[Apa yang bisa salah?]
```

---

## Fase 4 — Gameplay Polish Pipeline

Polish bukan "bikin bagus", tapi "bikin terasa benar". Pipeline:

### 4A. Game Feel Checklist

```
AKSI PEMAIN → [Cek setiap aksi utama]
─────────────────────────────────────────────────────────────
Aksi              | Visual FB | Audio FB | Angka Terasa Benar
─────────────────────────────────────────────────────────────
Berjalan          |    ✓/✗    |    ✓/✗   |        ✓/✗
Menanam           |    ✓/✗    |    ✓/✗   |        ✓/✗
Menyiram          |    ✓/✗    |    ✓/✗   |        ✓/✗
Panen             |    ✓/✗    |    ✓/✗   |        ✓/✗
Bicara NPC        |    ✓/✗    |    ✓/✗   |        ✓/✗
Beri hadiah       |    ✓/✗    |    ✓/✗   |        ✓/✗
Jual item         |    ✓/✗    |    ✓/✗   |        ✓/✗
Tangkap creature  |    ✓/✗    |    ✓/✗   |        ✓/✗
Tebang pohon      |    ✓/✗    |    ✓/✗   |        ✓/✗
Masuk scene baru  |    ✓/✗    |    ✓/✗   |        ✓/✗
─────────────────────────────────────────────────────────────
```

### 4B. Economy Tuning
Lakukan playthrough dan catat data ini setiap playtest:

```
ECONOMY LOG — Hari [X] In-Game
────────────────────────────────
Gold saat ini       : 
Crop terlaris       : 
Crop tidak dibeli   : 
Item paling sering dibeli di shop :
Item tidak pernah dibeli          :
Upgrade mana yang dibeli pertama  :
────────────────────────────────
Target: pemain tidak kaya/miskin secara ekstrem di hari ke-14
```

### 4C. Pacing Check

```
PACING TIMELINE (target)
─────────────────────────────────────────────────────────
Hari 1-3  : Tutorial fase (tahu dasar farming)
Hari 4-7  : Temukan supernatural pertama
Hari 8-14 : Quest stage 2-3 terbuka
Hari 15-28: Mid-game twist, relationship berkembang
Hari 29+  : Late-game content, menuju ending
─────────────────────────────────────────────────────────
Evaluasi: apakah pemain punya GOAL yang jelas di setiap fase?
```

---

## Fase 5 — Testing Protocol

### Per-Fitur Test
Setiap fitur baru harus melewati:

```
1. SMOKE TEST    — apakah tidak crash?
2. EDGE CASE     — bagaimana jika inventory penuh? gold 0? hari terakhir?
3. SAVE/LOAD     — apakah state fitur tersimpan dengan benar?
4. REGRESSION    — apakah fitur lama masih berjalan?
```

### Playtest Session (Per Sprint)
```
Durasi      : 30-60 menit tanpa panduan
Pencatatan  : timestamp momen bingung/frustrasi/senang
Output      : 3 hal yang berjalan baik + 3 hal yang harus diperbaiki
```

---

## Fase 6 — Dokumentasi & Knowledge Base

Setiap sprint, update file berikut:

```
CHANGELOG.md        — apa yang berubah (bisa dibuat otomatis)
game/data.py        — jika ada konten baru (NPC, crop, quest)
BALANCE_LOG.md      — catatan perubahan angka dan alasannya
KNOWN_ISSUES.md     — bug yang diketahui tapi belum diprioritaskan
```

---

## Panduan Branching

```
main
 └── develop
      ├── feat/energy-system
      ├── feat/fishing
      ├── feat/combat-supernatural
      ├── fix/npc-schedule-bug
      └── polish/game-feel-pass-1
```

**Aturan merge:**
- `feat/*` → `develop` setelah playtest internal
- `develop` → `main` setelah sprint review
- Hotfix langsung ke `main` + cherry-pick ke `develop`

---

## Roadmap Rekomendasi (3 Sprint Pertama)

### Sprint 1 — Foundation Polish
Fokus: bikin yang ada terasa lebih "hidup"

- [ ] Energy/stamina system (50-100 energy per hari, aksi menguras)
- [ ] Screen shake untuk aksi berdampak (tebang pohon, panen besar)
- [ ] Sound feedback untuk setiap aksi utama
- [ ] Item tooltip di inventory

### Sprint 2 — Depth & Engagement
Fokus: alasan untuk terus bermain

- [ ] Fishing system (lokasi khusus, musim mempengaruhi ikan)
- [ ] NPC dialogue variatif berdasarkan musim/cuaca
- [ ] Skill progression (farming level meningkatkan hasil)
- [ ] Mini-quest harian dari NPC (fetch quest sederhana)

### Sprint 3 — Supernatural Expansion
Fokus: identitas unik game

- [ ] Combat vs supernatural creature (bukan hanya tangkap)
- [ ] Ritual/offering system untuk supernatural NPC
- [ ] Area tersembunyi yang unlock setelah kondisi tertentu
- [ ] Lore fragments dari artifact yang bisa dikumpulkan

---

## Metrik Sukses

Game dianggap "siap dipolish untuk rilis" ketika:

| Metrik | Target |
|--------|--------|
| Playtest 30 menit tanpa frustasi | 3/3 tester |
| Quest terselesaikan tanpa panduan | >80% tester |
| Economy tidak game-breaking | Gold maks hari-28 < 10x gold hari-1 |
| FPS stabil | 60 FPS di scene paling padat |
| Zero crash di gameplay normal | 100% |
| "Masih mau main lagi?" | >80% tester bilang Ya |

---

*Dokumen ini hidup — update setiap sprint sesuai temuan aktual.*
