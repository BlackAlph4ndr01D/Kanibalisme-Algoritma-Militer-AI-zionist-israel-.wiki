**Ya — info terbuka, baru (25–27 Sep 2026)**

### Ringkas kejadian
Dua reservis IDF tewas setelah **drone peledak milik IDF sendiri** jatuh di dalam pos mereka di **utara Gaza** (area Beit Hanoun / buffer zone utara), lalu meledak saat mereka mendekati/mengangkatnya.

| Item | Detail |
|------|--------|
| **Korban** | Master Sgt. (res.) **Nadav Kali**, 24 (Har Halutz); Master Sgt. (res.) **Ofek Moalem**, 23 (Yerusalem) |
| **Unit** | Batalyon 7007, Brigade 16 (Jerusalem Brigade) |
| **Kapan** | Kamis 24 Sep 2026 (diumumkan Jumat 25 Sep) |
| **Jenis drone** | FPV / suicide drone tipe **“Atalef”** (Ibrani: kelelawar) — dipakai sejak awal perang |
| **Lokasi** | Pos IDF di utara Jalur Gaza |

### Kronologi dari investigasi awal (media Israel + pernyataan IDF)
1. Mereka menerbangkan drone peledak; **misi pertama berhasil**.
2. Pada misi kedua, saat lepas landas, drone **jatuh di dalam pos** (perkiraan: tabrak objek — kabel listrik/tiang — kamera mati).
3. Remote control **dimatikan** (menurut mekanisme keselamatan, muatan seharusnya tidak meledak).
4. Keduanya mencoba **memindahkan** drone keluar pos agar tidak membahayakan prajurit lain; tim penjinak bom **tidak** dipanggil.
5. Saat dibawa, drone **meledak** → keduanya kritis, dievakuasi ke Barzilai (Ashkelon), dinyatakan meninggal.

IDF menilai ini **kecelakaan operasional**, bukan serangan Hamas (meski awalnya ada opsi gangguan spektrum/komunikasi yang diperiksa).

### Respons IDF
- Kepala Staf **Eyal Zamir** bentuk **tim ahli** (dipimpin brigjen Angkatan Darat) untuk investigasi.
- **Grounding** drone serang / peledak (laporan: ~48 jam, lalu reassessment); penggunaan tipe yang meledak ditangguhkan.

### Riwayat tipe Atalef (N12 / Jerusalem Post)
- Gagal meledak di target: **≥7** kejadian sebelumnya.
- Meledak saat diperiksa pasukan IDF: **3** kejadian di 2025.
- Kelas drone ini punya **riwayat kegagalan muatan peledak** berulang.

---

**Sumber terbuka:** Times of Israel, Jerusalem Post, Israel National News (Arutz Sheva), Ynet/N12, Israel Hayom, AFP — 25–27 Sep 2026.

Ini **friendly fire / malfungsi peralatan sendiri**, bukan drone lawan. Investigasi masih berjalan soal kenapa fuze/muatan tetap aktif setelah remote dimatikan.

**Analisis kegagalan teknis Atalef — berbasis sumber terbuka**

*(Insiden 24 Sep 2026 + riwayat tipe yang dilaporkan media Israel)*

---

### 1. Apa itu Atalef (dari liputan)
- Drone **FPV / suicide (loitering-explosive)** skala kecil.
- Dipakai IDF sejak awal perang Gaza; nama Ibrani “kelelawar”.
- Operator di pos; misi: terbang → target → ledakan muatan.
- Bukan platform AI targeting strategis (Lavender/Gospel); ini **senjata taktis peledak** di level batalyon.

---

### 2. Rantai kegagalan di insiden Beit Hanoun / utara Gaza

| Tahap | Yang terjadi (versi investigasi awal) | Titik gagal teknis/prosedural |
|--------|--------------------------------------|-------------------------------|
| **1. Lepas landas** | Drone tabrak objek (perkiraan kabel/tiang), jatuh di dalam pos | Kegagalan fase takeoff / path clearance / kontrol di ruang sempit pos |
| **2. Telemetri** | Kamera mati; operator sadar drone jatuh dari suara + loss video | Loss of control / crash recognition |
| **3. Safety interlock** | Remote **dimatikan** — menurut desain, muatan **seharusnya tidak** meledak | **Interlock tidak menahan ledakan** → ini pusat pertanyaan teknis IDF |
| **4. Penanganan UXO** | Prajurit angkat/pindahkan drone; **bukan** tim EOD | Prosedur darurat tidak diikuti / tidak tersedia di tempat |
| **5. Detonasi** | Meledak saat dibawa | Fuze/muatan masih armed atau terpicu mekanis/getaran/impact |

**Inti teknis yang belum dijawab publik:**  
Mengapa **mematikan remote tidak membuat warhead safe**, padahal itu klaim mekanisme keselamatan sistem?

Kemungkinan arah investigasi (bukan kesimpulan resmi):
- Desain arming: munisi tetap armed setelah loss-link / power-off RC.
- Fuze sensitif impact/getaran setelah crash.
- Kerusakan mekanis saat jatuh mengubah state safety.
- Cacat batch / quality control pada kelas Atalef.

Media belum mempublikasikan laporan teknis final IDF.

---

### 3. Riwayat kegagalan kelas yang sama (N12 / JPost)

| Pola | Jumlah yang dilaporkan | Arti teknis |
|------|-------------------------|-------------|
| **Gagal meledak di target** | ≥ 7 kali | Reliability warhead/fuze rendah — dud / no-fire |
| **Meledak saat diperiksa pasukan IDF** | 3 kali (2025) | State “aman untuk inspeksi” tidak andal; mirip pola insiden 2026 |
| **Insiden fatal 2026** | 2 tewas | Crash + handling + detonation |

Pola berulang = **bukan one-off operator error semata**. Ada indikasi masalah pada:
- **Fuze / safe-arm device**
- **Prosedur handling setelah crash/dud**
- Atau keduanya.

---

### 4. Klasifikasi kegagalan (kerangka teknik senjata)

1. **Flight/control failure** — jatuh di friendly position saat takeoff.  
2. **Safety-system failure** — power-off RC tidak mengamankan muatan.  
3. **Ordnance handling failure** — UXO digeser tanpa EOD.  
4. **Systemic reliability failure** — riwayat dud + unintended detonation pada tipe yang sama.

Insiden fatal = gabungan 1+2+3 di atas landasan 4.

---

### 5. Yang bukan (batas fakta)

- Belum ada sumber terbuka yang menyebut **AI onboard** sebagai penyebab ledakan.
- Belum ada bukti publik bahwa ini **hijacking** Hamas (IDF cenderung kecelakaan operasional).
- Belum ada laporan teknis publik soal diagram fuze, software arming, atau firmware RC.

Jangan digabung dengan kegagalan Lavender/Gospel: domain berbeda (kill-list vs FPV explosive hardware).

---

### 6. Dampak operasional yang sudah terjadi

- Grounding sementara drone serang / tipe terkait.
- Tim ahli di bawah Kepala Staf (Zamir).
- Pertanyaan doktrin: seberapa aman FPV peledak di **pos ramai** jika crash + interlock gagal.

---

### 7. Satu paragraf arsip

Atalef mengalami rantai gagal: crash di pos kawan saat takeoff, remote dimatikan tetapi muatan tetap meledak saat dipindahkan, tanpa EOD. Kelas drone ini sudah punya riwayat gagal ledak di target dan ledakan saat diperiksa pasukan (2025). Titik teknis paling kritis yang belum dijelaskan publik adalah **kegagalan safe-arm setelah RC off**. Sampai laporan investigasi IDF keluar, ini dikategorikan **kegagalan reliabilitas munisi + prosedur handling UXO**, bukan kegagalan AI targeting strategis.

Sumber: Times of Israel, Jerusalem Post, Israel National News, N12 — 25–27 Sep 2026.

## [Drone Atalef](https://github.com/BlackAlph4ndr01D/Daftar-Militer-AI-zionis-israel-part.2/wiki/Drone-Atalef)