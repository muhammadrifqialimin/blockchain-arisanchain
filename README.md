<picture>
  <source media="(prefers-color-scheme: dark)" srcset="frontend/public/logo/logo-terang.svg">
  <img src="frontend/public/logo/logo-warna.svg" alt="ArisanChain" width="320">
</picture>

# BlockChain - ArisanChain

Website arisan berbasis blockchain. Iuran dan jaminan disimpan smart contract, pemenang diundi dari angka rahasia semua anggota, dan pot langsung dikirim ke wallet pemenang. Mata uangnya koin CointMU, koin bawaan jaringan blockchain kampus.

Tugas Mata Kuliah Blockchain, Program Studi Teknologi Informasi, Universitas Muhammadiyah Yogyakarta, Kelompok 5.

![Arisan yang sudah selesai di jaringan CointMU](docs/screenshot/cointmu-selesai.png)

## Status

| Bagian | Status |
|---|---|
| Smart contract | Selesai, 103 tes lulus |
| Website | Selesai, 5 halaman |
| Jaringan CointMU | Terpasang sejak 28 Desember 2026 |
| Uji satu arisan penuh di CointMU | Berhasil, 34 transaksi |
| Uji bersama beberapa orang dari laptop berbeda | Belum dilakukan |

Alamat smart contract di CointMU (chain ID 1912):

```
0xf9a663Db2B7991C195831e524d5b9Cd98E185615
```

## Daftar isi

1. [Masalah dan solusinya](#masalah-dan-solusinya)
2. [Fitur](#fitur)
3. [Cara kerja arisan](#cara-kerja-arisan)
4. [Cara pemenang dipilih](#cara-pemenang-dipilih)
5. [Kalau ada anggota yang terlambat](#kalau-ada-anggota-yang-terlambat)
6. [Arsitektur dan teknologi](#arsitektur-dan-teknologi)
7. [Struktur folder](#struktur-folder)
8. [Menjalankan di laptop](#menjalankan-di-laptop)
9. [Mencoba satu arisan](#mencoba-satu-arisan)
10. [Memakai jaringan CointMU kampus](#memakai-jaringan-cointmu-kampus)
11. [Smart contract](#smart-contract)
12. [Keamanan](#keamanan)
13. [Pengujian](#pengujian)
14. [Kalau ada masalah](#kalau-ada-masalah)
15. [Keterbatasan](#keterbatasan)
16. [Anggota Kelompok 5](#anggota-kelompok-5)

## Masalah dan solusinya

Pada arisan biasa, satu orang (bandar) memegang uang, mengocok pemenang, dan menyimpan catatan. ArisanChain memindahkan ketiga tugas itu ke smart contract.

| Arisan biasa | ArisanChain |
|---|---|
| Bandar bisa kabur membawa uang | Uang disimpan smart contract. Tidak ada fungsi untuk menariknya di luar aturan |
| Kocokan bisa diatur | Pemenang dihitung dari angka rahasia semua anggota, dan hasilnya bisa dihitung ulang |
| Pemenang menunggu transfer dari bandar | Pot masuk ke wallet pemenang di transaksi undian yang sama |
| Catatan hanya dipegang bandar | Semua kejadian tercatat di blockchain dan tampil di halaman Riwayat |
| Pemenang awal bisa berhenti bayar | Setiap anggota menyetor jaminan. Iuran yang tidak dibayar diambil dari situ |

Yang diundi adalah urutan menerima pot. Kalau semua anggota membayar, jumlah yang diterima setiap orang sama. Yang menang duluan bisa memakai uangnya lebih cepat.

## Fitur

| Fitur | Penjelasan |
|---|---|
| Buat grup | Menentukan iuran, jaminan, jumlah anggota (3 sampai 10), dan lama setiap fase |
| Gabung dengan jaminan | Satu transaksi. Grup aktif otomatis setelah penuh |
| Setor iuran | Jumlahnya harus tepat, kurang atau lebih ditolak |
| Undian commit-reveal | Angka rahasia dibuat dan disimpan di browser. Cadangannya bisa diunduh |
| Pencairan otomatis | Pot dikirim begitu pemenang terpilih |
| Majukan fase | Siapa saja bisa menekannya setelah tenggat lewat, jadi arisan tidak macet |
| Tarik jaminan | Sisa jaminan ditarik pemiliknya setelah arisan selesai |
| Riwayat | Semua kejadian dibaca langsung dari blockchain dan bisa disaring per grup |
| Dua jaringan | Blockchain lokal untuk pengembangan, CointMU untuk di kampus |

### Halaman website

| Halaman | Alamat | Isi |
|---|---|---|
| Beranda | `/` | Penjelasan ArisanChain. Bisa dibuka tanpa wallet |
| Daftar grup | `/app.html#/groups` | Semua grup dan tombol Gabung |
| Buat grup | `/app.html#/groups/new` | Form aturan grup dan ringkasannya |
| Detail grup | `/app.html#/groups/1` | Fase, sisa waktu, pot, status anggota, dan tombol aksi |
| Riwayat | `/app.html#/history` | Daftar kejadian beserta hash transaksinya |

| Fase commit | Riwayat di CointMU |
|---|---|
| ![Detail grup saat fase commit](docs/screenshot/detail-commit.png) | ![Halaman Riwayat di jaringan CointMU](docs/screenshot/cointmu-riwayat.png) |

## Cara kerja arisan

![Alur arisan dari membuat grup sampai menarik jaminan](docs/diagram/alur-arisan.png)

1. Seseorang membuat grup. Pembuat grup tidak otomatis menjadi anggota dan tidak punya hak khusus.
2. Anggota bergabung sambil menyetor jaminan. Setelah grup penuh, ronde 1 langsung dimulai.
3. Setiap ronde punya tiga fase:

   | Fase | Yang dilakukan anggota | Yang dilakukan smart contract |
   |---|---|---|
   | Setor | Membayar iuran | Mengecek jumlahnya, lalu memasukkannya ke pot |
   | Commit | Mengirim hash dari angka rahasia | Menyimpan hash itu |
   | Reveal | Membuka angka rahasia | Mencocokkan dengan hash, mengundi, lalu mengirim pot |

4. Fase berpindah sendiri setelah semua anggota selesai.
5. Jumlah ronde sama dengan jumlah anggota, dan setiap anggota menang satu kali. Yang sudah menang tetap wajib setor.
6. Setelah ronde terakhir, setiap anggota menarik sisa jaminannya.

### Contoh

Tiga anggota, iuran 5 CMU, jaminan 15 CMU:

| | Per anggota | Tiga anggota |
|---|---|---|
| Jaminan | 15 CMU | 45 CMU |
| Iuran 3 ronde | 15 CMU | 45 CMU |
| Pot yang diterima | 15 CMU | 45 CMU |
| Jaminan kembali | 15 CMU | 45 CMU |

Masuk 90 CMU, keluar 90 CMU. Isi jaminan paling sedikit sebesar iuran dikali jumlah anggota supaya semua iuran tertutup kalau ada yang berhenti bayar.

## Cara pemenang dipilih

![Contoh sederhana commit-reveal](docs/diagram/commit-reveal.png)

Kalau semua orang langsung mengirim angka, orang terakhir bisa memilih angka yang menguntungkan dirinya. Karena itu angkanya dikunci dulu, baru dibuka bersama.

1. Website membuat secret acak sepanjang 32 byte dan menyimpannya di browser.
2. Saat commit, yang dikirim hanya hash-nya:

   ```solidity
   keccak256(abi.encodePacked(secret, msg.sender, groupId, uint256(round)))
   ```

   Alamat, nomor grup, dan nomor ronde ikut dihitung supaya hash milik orang lain atau dari ronde lama tidak bisa dipakai.
3. Saat reveal, smart contract menghitung ulang hash itu. Kalau cocok, hash dari secret digabung ke seed dengan XOR. Urutan reveal tidak memengaruhi hasilnya.
4. Pemenang diambil dari anggota yang belum menang dan bukan defaulter, sesuai urutan bergabung:

   ```solidity
   winner = eligible[uint256(seed) % eligible.length];
   ```

### Menghitung ulang hasil undian

Secret yang sudah dibuka tersimpan di data transaksi reveal, jadi siapa pun bisa mengulang hitungannya. Kami melakukannya untuk arisan di CointMU, dan ketiga pemenangnya cocok:

| Ronde | Peserta undian | Sisa bagi | Pemenang hasil hitungan | Tercatat di blockchain |
|---|---|---|---|---|
| 1 | 3 | 1 | `0xB6d2...cd69` | `0xB6d2...cd69` |
| 2 | 2 | 1 | `0x53c4...9CAD` | `0x53c4...9CAD` |
| 3 | 1 | 0 | `0xB916...6856` | `0xB916...6856` |

## Kalau ada anggota yang terlambat

Setiap fase punya tenggat. Setelah lewat, siapa saja bisa menekan **Majukan fase**.

| Yang terjadi | Akibatnya |
|---|---|
| Tidak setor, jaminan cukup | Iuran diambil dari jaminan. Tetap ikut undian, tapi tidak bisa commit di ronde itu |
| Tidak setor, jaminan kurang | Sisa jaminan diambil dan ia menjadi defaulter. Keluar dari undian dan tidak punya kewajiban lagi |
| Sudah setor, tidak commit | Denda 10% dari iuran, diambil dari jaminan |
| Sudah commit, tidak reveal | Denda 10% dari iuran, diambil dari jaminan |

Potongan dan denda masuk ke pot ronde itu.

## Arsitektur dan teknologi

![Arsitektur ArisanChain](docs/diagram/arsitektur.png)

Tidak ada server backend dan tidak ada database. Website berjalan di browser, membaca data dari smart contract, dan mengirim transaksi lewat MetaMask. Browser hanya menyimpan secret milik penggunanya.

```mermaid
sequenceDiagram
    participant A as Anggota
    participant W as Website
    participant M as MetaMask
    participant C as Smart contract
    A->>W: Klik Setor
    W->>M: Minta persetujuan
    M->>C: deposit + iuran
    C-->>W: event Deposited
    A->>W: Klik Commit
    W->>W: Buat dan simpan secret
    W->>M: Minta persetujuan
    M->>C: commit(hash)
    C-->>W: event Committed
    A->>W: Klik Reveal
    W->>M: Minta persetujuan
    M->>C: reveal(secret)
    C->>C: Cocokkan hash, undi pemenang
    C->>A: Pot masuk ke wallet pemenang
    C-->>W: event WinnerDrawn
```

| Bagian | Teknologi |
|---|---|
| Smart contract | Solidity 0.8.24, versi EVM `paris` |
| Pengembangan dan tes | Hardhat 2 dengan hardhat-toolbox |
| Library contract | OpenZeppelin Contracts 5, hanya `ReentrancyGuard` |
| Website | React 19, Vite 8, react-router 7 |
| Tampilan | Tailwind CSS 4 |
| Koneksi blockchain | ethers.js 6 |
| Wallet | MetaMask |

Versi EVM `paris` dipakai karena node CointMU menjalankan Geth 1.10.26, yang belum mendukung fitur EVM lebih baru.

## Struktur folder

```
ArisanChain/
├── blockchain/                     Project Hardhat
│   ├── contracts/
│   │   ├── ArisanChain.sol         Smart contract utama
│   │   └── test/                   Contract jahat, khusus untuk tes keamanan
│   ├── scripts/
│   │   ├── deploy-arisan.js        Memasang contract dan mencatat alamatnya
│   │   ├── export-to-frontend.js   Menyalin ABI dan alamat ke website
│   │   └── simulate-arisan.js      Simulasi satu arisan penuh
│   ├── test/                       103 tes dalam 5 file
│   ├── deployments/                Alamat contract di setiap jaringan
│   ├── hardhat.config.js           Pengaturan compiler dan jaringan
│   └── .env.example                Contoh pengaturan untuk deploy ke CointMU
├── frontend/                       Website
│   ├── index.html                  Beranda
│   ├── app.html                    Aplikasi React
│   ├── .env.example                Contoh pengaturan jaringan website
│   └── src/
│       ├── pages/                  Satu file untuk setiap halaman
│       ├── components/             Navbar, tabel anggota, hitung mundur, dan lainnya
│       ├── components/ui/          Tombol, kartu, input, badge
│       ├── hooks/                  Membaca grup, saldo, dan riwayat
│       ├── lib/                    Commit-reveal, format angka, pesan kesalahan
│       ├── context/                Koneksi MetaMask
│       ├── config/                 Daftar jaringan
│       └── contracts/              ABI dan alamat, dibuat otomatis oleh script
└── docs/                           Diagram dan gambar
```

## Menjalankan di laptop

Cara ini memakai blockchain lokal dan koin tes, jadi bisa dicoba di mana saja tanpa jaringan kampus.

### Yang dibutuhkan

- Node.js versi LTS
- Git
- Browser dengan MetaMask

### 1. Unduh kode dan pasang paketnya

```bash
git clone https://github.com/muhammadrifqialimin/blockchain-arisanchain.git
cd blockchain-arisanchain

cd blockchain
npm install

cd ../frontend
npm install
```

### 2. Nyalakan blockchain lokal

Terminal 1, dari folder `blockchain`. Biarkan tetap terbuka.

```bash
npx hardhat node
```

Terminal ini menampilkan 20 akun tes beserta private key-nya. Setiap akun berisi 10.000 koin tes.

### 3. Pasang smart contract

Terminal 2, dari folder `blockchain`:

```bash
npx hardhat run scripts/deploy-arisan.js --network localhost
npx hardhat run scripts/export-to-frontend.js --network localhost
```

### 4. Nyalakan website

Terminal 3, dari folder `frontend`:

```bash
npm run dev
```

Buka http://localhost:5173.

### 5. Siapkan MetaMask

Tambahkan jaringan baru:

| Isian | Nilai |
|---|---|
| Nama jaringan | Hardhat Lokal |
| URL RPC | `http://127.0.0.1:8545` |
| Chain ID | `31337` |
| Simbol | `ETH` |

Lalu impor tiga akun tes dari Terminal 1 dengan private key-nya, dan hubungkan ketiganya ke website.

> [!WARNING]
> Private key akun tes Hardhat sama di semua komputer dan diketahui umum. Jangan pernah mengirim koin sungguhan atau CMU ke akun itu.

## Mencoba satu arisan

Minimal butuh tiga akun. Kalau sendirian, satu orang bisa memerankan ketiganya dengan berganti akun di MetaMask.

1. **Buat grup.** Contoh: iuran 10, jaminan 30, anggota 3, setiap fase 5 menit.
2. **Gabung** dari ketiga akun. Waktu mulai berjalan setelah akun ketiga masuk.
3. **Setor** dari ketiga akun.
4. **Commit** dari ketiga akun. Unduh cadangan secret untuk berjaga-jaga.
5. **Reveal** dari ketiga akun. Pemenang muncul dan saldonya langsung bertambah.
6. Ulangi langkah 3 sampai 5 untuk ronde berikutnya.
7. **Tarik** jaminan dari setiap akun setelah arisan selesai.

Pastikan alamat di kanan atas website ikut berubah setiap kali berganti akun.

Untuk melihat alurnya tanpa website, jalankan simulasi dari folder `blockchain`:

```bash
npx hardhat run scripts/simulate-arisan.js
```

## Memakai jaringan CointMU kampus

Jaringan ini hanya bisa dibuka dari jaringan kampus. Smart contract-nya sudah terpasang, jadi tidak perlu deploy lagi.

1. Salin `frontend/.env.example` menjadi `frontend/.env`, lalu ubah satu baris ini:

   ```
   VITE_DEFAULT_CHAIN_ID=1912
   ```

2. Jalankan `npm run dev` dari folder `frontend`.
3. Tambahkan jaringan di MetaMask:

   | Isian | Nilai |
   |---|---|
   | Nama jaringan | CointMU |
   | URL RPC | `http://10.64.24.106:8585` |
   | Chain ID | `1912` |
   | Simbol | `CMU` |

4. Pakai wallet sendiri yang berisi CMU.

Satu transaksi perlu sekitar 15 detik. Kalau satu orang memegang tiga akun, beri waktu 5 menit untuk setiap fase.

### Memasang contract sendiri

Langkah ini hanya diperlukan kalau isi contract berubah.

1. Salin `blockchain/.env.example` menjadi `blockchain/.env`, lalu isi `DEPLOYER_PRIVATE_KEY`.
2. Dari folder `blockchain`, jalankan:

   ```bash
   npx hardhat run scripts/deploy-arisan.js --network cointmu
   npx hardhat run scripts/export-to-frontend.js --network cointmu
   ```

> [!CAUTION]
> Jangan membagikan atau meng-commit file `.env`. Yang memegang private key bisa mengambil seluruh isi wallet. Pakai wallet khusus dengan saldo secukupnya untuk gas.

Wallet pemasang tidak mendapat hak apa pun atas uang di dalam contract.

## Smart contract

Kodenya ada di [`ArisanChain.sol`](blockchain/contracts/ArisanChain.sol).

### Fungsi yang mengubah data

| Fungsi | Siapa | Syarat utama |
|---|---|---|
| `createGroup` | Siapa saja | Anggota 3 sampai 10, iuran lebih dari 0, jaminan tidak lebih kecil dari iuran |
| `joinGroup` | Siapa saja | Grup masih terbuka, koin yang dikirim tepat sebesar jaminan |
| `deposit` | Anggota | Fase setor, koin yang dikirim tepat sebesar iuran |
| `commit` | Anggota yang sudah setor | Fase commit, belum commit |
| `reveal` | Anggota yang sudah commit | Fase reveal, secret cocok dengan hash |
| `advancePhase` | Siapa saja | Tenggat sudah lewat |
| `withdrawCollateral` | Anggota | Arisan selesai dan masih ada sisa jaminan |

### Fungsi untuk membaca data

| Fungsi | Hasil |
|---|---|
| `groupCount` | Jumlah grup yang pernah dibuat |
| `getGroup` | Aturan dan keadaan sebuah grup |
| `getMembers` | Alamat anggota sesuai urutan bergabung |
| `getMemberStatus` | Status setor, commit, reveal, menang, defaulter, dan sisa jaminan |
| `getEligible` | Peserta undian di ronde berjalan |
| `getRoundWinner` | Pemenang ronde tertentu |

### Event

`GroupCreated`, `MemberJoined`, `GroupActivated`, `Deposited`, `Committed`, `Revealed`, `PhaseAdvanced`, `MemberPenalized`, `WinnerDrawn`, `GroupFinished`, dan `CollateralWithdrawn`. Halaman Riwayat dibuat dari event ini.

### Gas

Diukur untuk grup 3 anggota di blockchain lokal dan CointMU. Saat diperiksa, harga gas di CointMU sekitar 1 gwei.

| Kegiatan | Gas |
|---|---|
| Memasang contract | Sekitar 2,65 juta |
| Membuat grup | 119.107 sampai 136.231 |
| Bergabung | 104.542 sampai 138.580 |
| Setor | 76.769 sampai 96.982 |
| Commit | 71.871 sampai 93.656 |
| Reveal | 83.049 sampai 166.119 |
| Majukan fase | 90.279 sampai 195.232 |
| Tarik jaminan | 39.939 |

## Keamanan

- Tidak ada owner, admin, fungsi upgrade, atau `selfdestruct`.
- Saldo dicatat dulu, baru koin dikirim. Fungsi yang menerima atau mengirim koin memakai `nonReentrant`.
- Kalau pot gagal dikirim, jumlahnya dicatat ke jaminan pemenang supaya arisan tetap jalan.
- Gas untuk pengiriman pot dibatasi, jadi pemenang berupa contract jahat tidak bisa menggagalkan undian.
- Koin yang dikirim langsung ke alamat contract ditolak.
- Website tidak pernah meminta private key. Setiap transaksi disetujui pemiliknya di MetaMask.

Percobaan curang yang sudah dites:

| Percobaan | Jawaban smart contract |
|---|---|
| Setor dua kali di ronde yang sama | `AlreadyDeposited` |
| Mengirim koin kurang atau lebih | `WrongAmount` |
| Reveal dengan secret palsu atau milik orang lain | `InvalidReveal` |
| Majukan fase sebelum tenggat | `DeadlineNotPassed` |
| Pembuat grup menarik uang grup | `NotMember` |
| Tarik jaminan sebelum arisan selesai | `GroupNotFinished` |
| Tarik jaminan berkali-kali dalam satu transaksi | Uang hanya keluar sekali |

## Pengujian

Dari folder `blockchain`:

```bash
npx hardhat test
npx hardhat coverage
```

| File tes | Yang diperiksa | Jumlah |
|---|---|---|
| `group.test.js` | Membuat grup, batas aturan, gabung, grup penuh | 23 |
| `deposit.test.js` | Jumlah setoran, setor dua kali, tenggat | 20 |
| `draw.test.js` | Commit, reveal, pemilihan pemenang, jumlah pot | 32 |
| `defaulter.test.js` | Iuran dari jaminan, denda, defaulter | 15 |
| `security.test.js` | Percobaan mengambil uang, reentrancy, pemenang yang menolak koin | 13 |
| **Jumlah** | | **103** |

Tes itu menjalankan 100% baris dan fungsi `ArisanChain.sol`, serta 92,8% percabangannya.

### Uji di jaringan CointMU

Pada 28 Desember 2026, satu orang menjalankan arisan penuh dengan tiga wallet lewat website dan MetaMask. Iurannya 5 CMU dan jaminannya 15 CMU.

| Yang dicek | Hasil |
|---|---|
| Transaksi | 34, semuanya berhasil |
| Uang masuk | 90 CMU |
| Uang keluar | 90 CMU |
| Sisa di contract | 0 CMU |
| Gas seluruh arisan | Sekitar 0,003 CMU |
| Lama | Sekitar 28 menit |

Anggota terlambat, denda, dan secret yang hilang sudah dicoba lewat MetaMask di blockchain lokal.

## Kalau ada masalah

| Yang muncul | Yang harus dilakukan |
|---|---|
| Data tidak bisa dibaca dari blockchain | Di lokal, pastikan `npx hardhat node` masih menyala. Di CointMU, pastikan laptop tersambung ke jaringan kampus |
| Contract tidak ditemukan di jaringan ini | Blockchain lokal baru dinyalakan ulang. Ulangi deploy dan export |
| Pesan nonce tidak cocok | Hapus data aktivitas akun tes di pengaturan MetaMask, lalu coba lagi |
| Semua grup hilang | Blockchain lokal kembali kosong setiap kali dinyalakan ulang |
| Tombol ganti ke CointMU ditolak MetaMask | Tambahkan jaringannya secara manual |
| MetaMask menampilkan "Unable to connect to Hardhat Lokal" | Ganti pilihan Network di daftar token MetaMask |
| Alamat di website tidak ikut berganti | Hubungkan akun itu ke website lewat MetaMask |
| Secret tidak ditemukan saat reveal | Tempel nilai `Secret` dari berkas cadangan |

## Keterbatasan

- Jaminan yang kecil tidak menutup semua iuran.
- Anggota yang reveal paling akhir bisa menahan angkanya kalau hasilnya merugikan dia. Dendanya mengurangi hal ini, tapi tidak menghilangkannya.
- Kalau tidak ada yang reveal, angka acak diambil dari hash blok sebelumnya. Penambang blok itu berpeluang memengaruhinya.
- Tidak ada fitur keluar grup. Kalau grup tidak pernah penuh, jaminannya tertahan.
- Contract hanya mengenal alamat. Satu orang bisa ikut dengan beberapa wallet.
- Kalau semua anggota menjadi defaulter, sisa pot tertahan di contract.
- Secret yang hilang tanpa cadangan tidak bisa dipulihkan.
- Contract yang sudah terpasang tidak bisa diubah.

Rencana pengembangan: batas waktu untuk grup yang tidak penuh, perhitungan jaminan minimal otomatis, denda reveal yang bisa diatur, dan nama panggilan untuk setiap alamat.

## Anggota Kelompok 5

| NIM | Nama |
|---|---|
| 20230140147 | Muhammad Rifqi Alimin |
| 20230140148 | Syandy Arda Syahnuari |
| 20230140068 | Wahyu Agung Prasetyo |
| 20230140057 | Ahmad Ajo Pratama |
| 20230140215 | Junior Ahmad Faisal |
| 20240140199 | Naufal Fazhila Zulkarnain |
