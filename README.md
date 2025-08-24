# Belajar Git
Ini adalah repository yang saya buat untuk belajar dasar dasar git dan github
berikut ini adalah rangkuman saya saat belajar git

## Rangkuman
Menentukan username dalam git
```bash
git config --global user.name "ibrfajerr"
```

Menentukan email dalam git
```bash
git config --global user.email "namaemail@gmail.com"
```

Dalam git itu ada 3 bagian ada
- Working directory
- Staging index
- Repository

Menginisialisasi folder git
Cara membuat folder kita bahwa ini adalah folder git dengan menuliskan kode
```bash
git init
```

Cara melihat status git
```bash
git status
```

Cara memasukan proyek di working directory ke staging index
```bash
git add <namafile>
```

Atau bisa juga dengan mengetik
```bash
git add .
```
untuk memindahkan semua file yang ada di working directory ke staging index

Cara memindahkan file di staging index ke repository dengan mengetik
```bash
git commit -m "Pesan commit"
```

Untuk melihat perbedaan saat kita memodifikasi file bisa dengan mengetik 
```bash
git diff
```

Ketika kita melakukan perubahan di working directory lalu ingin melakukan rollback ke sebelum perubahan bisa dengan
```bash
git restore <namafile>
```
ini hanya bisa dilakukan jika perubahan masih di working directory

Untuk memindahkan file dari staging index ke working directory bisa dengan mengetik
```bash
git restore --staged <namafile>
```

Untuk melihat history/log commit bisa dengan mengetik
```bash
git log
```

Atau jika hanya ingin melihat satu baris agar lebih pendek bisa dengan
```bash
git log --oneline
```
dan jika ingin melihat branchnya 
```bash
git log --oneline --graph
```

Cara untuk melihat perubahan/modifikasi apa yang dilakukan saat commit bisa dilihat dengan 
```bash
git show <hash>
```
( ganti hash dengan kode hash commit mu, bisa dilihat dengan mengetik git log --oneline )

Cara melihat perbedaan kedua commit bisa dengan
```bash
git diff <hash1> <hash2>
```

Cara memindahkan commit sekarang ( HEAD ) ke commit yang kita mau ada 3, pindah lalu berada di staging index, ke working directory, terakhir ke commit nya benar benar berakhir. Secara berurutan bisa dengan
```bash
git reset --soft <hash>
git reset --mixed <hash>
git reset --hard <hash>
```

Kalau typo dalam menulis pesan commit terakhir bisa dengan
```bash
git commit --amend -m <pesan commit>
```

Untuk pindah commit tapi hanya melihat bisa dengan
```bash
git checkout <hash>
```
Dan jika ingin kembali ke commit terakhir
```bash
git checkout <nama branch>
```

Untuk melihat branch 
```bash
git branch --show-current
```

Untuk membatalkan commit tertentu dan membuat commit baru
```bash
git revert <hash>
```

Untuk membuat file/folder tidak bisa didetect oleh git ( diabaikan ) kita akan membuat file bernama ".gitignore" lalu dalam file itu bisa isi dengan
```bash
# Ignore folder log
log/

# Ignore file extension .backup
*.backup

# Ignore spesifik file
ignore.txt
```
Kita bisa membuat alias dimana untuk mengubah perintah git
```bash
git config --global alias.co commit
git config --global alias.logline "log --oneline"
```
Agar perintah git commit bisa pakai git co, dan git log --oneline bisa dengan git logline juga

Untuk menghubungkan git dengan github 
```bash
git remote add origin <url repository github>
```

Untuk memasukan file/folder dari git ke github 
```bash
git push -u origin <branch kamu>
```