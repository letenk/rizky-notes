---
title: "Apa Itu Closure dan Kenapa Berguna? (Contoh Golang)"
slug: "memahami-closure-pada-golang"
description: "Closure adalah function yang membawa state dari tempat ia dibuat. Apa itu closure, kenapa berguna, dan contohnya di Go lewat logger dan middleware HTTP."
date: 2026-12-15T10:00:00+07:00
tags: ["go", "golang", "fundamental"]
cover:
  image: "/images/memahami-closure-pada-golang/cover.webp"
draft: false
ShowReadingTime: true
ShowBreadCrumbs: true
ShowPostNavLinks: true
ShowToc: true
---

##### Photo by <a href="https://unsplash.com/@porkbellysteve?utm_source=unsplash&amp;utm_medium=referral&amp;utm_content=creditCopyText">Stephen Andrews</a> on <a href="https://unsplash.com/photos/a-green-sign-with-an-arrow-pointing-to-the-right-wDh2ukjB0lU?utm_source=unsplash&amp;utm_medium=referral&amp;utm_content=creditCopyText">Unsplash</a>

Terkadang kita butuh function yang "ingat" sesuatu tentang dirinya sendiri: konfigurasi, nilai awal, atau state yang berbeda untuk setiap instance-nya. Cara paling cepat yang biasa dipakai adalah menaruh nilai tersebut di global variabel.

Masalahnya, global variabel punya efek samping: nilainya bisa diubah dari mana saja, sulit dilacak, dan saat butuh dua konfigurasi berbeda kita jadi harus membuat dua variabel global lagi. Nah, di sinilah `closure` berperan.

## Definisi: apa itu closure?

Closure adalah konsep yang ada di banyak bahasa pemrograman. Pada artikel ini saya memakai Go sebagai contoh, tapi idenya berlaku sama di JavaScript, Python, dan bahasa lain.

Secara definisi, closure adalah kemampuan sebuah function untuk mempertahankan akses terhadap variabel dari *lexical scope* tempat function tersebut dibuat. Artinya, walaupun function induknya sudah selesai dieksekusi, function hasilnya tetap bisa membaca (bahkan mengubah) variabel yang ada di sekitarnya.

Dengan closure, kita bisa membuat function yang **membawa konfigurasi atau state sendiri** tanpa harus menggunakan global variabel.

Mari kita pakai analogi sederhana: bayangkan closure seperti tas yang dikemas saat function dibuat. Isinya adalah variabel-variabel di sekitarnya. Ke mana pun function itu dipanggil, tasnya ikut dibawa, dan setiap function punya tasnya sendiri.

## Closure di Go: anonymous function

Di Go, closure umumnya dibuat menggunakan anonymous function, yaitu *function literal* tanpa nama. Anonymous function tersebut dapat mengakses variabel dari lexical scope tempat ia dideklarasikan.

Contoh pada kode di bawah, kita ingin membuat function yang memiliki konfigurasi berbeda saat diinisialisasi. Idenya, function di bawah dapat mengembalikan informasi berdasarkan variabel yang kita inisialisasi.

```go
package main

import "fmt"

func NewLogger(prefix string) func(string) {
    return func(message string) {
        fmt.Println(prefix, message)
    }
}

func main() {

    infoLogger := NewLogger("[INFO]")
    errorLogger := NewLogger("[ERROR]")

    infoLogger("Server started")
    errorLogger("Database connection failed")

}
```

Ketika dijalankan, hasilnya akan seperti ini:

```bash
go run main.go
[INFO] Server started
[ERROR] Database connection failed
```

Kenapa function `NewLogger` ketika dipanggil dua kali memiliki nilai `prefix` yang berbeda? Kenapa ketika inisialisasi pertama diberikan nilai `[INFO]` dan diinisialisasi lagi dengan nilai `[ERROR]`, hasil dari variabel `infoLogger` tetap `[INFO]`?

Jawabannya adalah **state**. Setiap pemanggilan `NewLogger` membuat *environment* baru dengan variabel `prefix` miliknya sendiri. Function yang dikembalikan menyimpan referensi ke environment tersebut, sehingga `infoLogger` dan `errorLogger` tidak saling mengganggu walaupun dibentuk oleh function yang sama.

Jadi dengan closure, kita bisa membuat satu function menghasilkan beberapa function lain yang masing-masing memiliki konfigurasi atau state sendiri. Function tersebut kemudian bisa digunakan berulang kali tanpa kehilangan akses terhadap konfigurasi atau state yang dibawanya.

## Digunakan dalam middleware dan HTTP handler

Mungkin kamu familiar dengan function seperti ini:

```go
func AuthMiddleware(secret string) func(http.Handler) http.Handler {
    return func(next http.Handler) http.Handler {
        return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
            // Validasi token sederhana sebagai contoh
            token := r.Header.Get("Authorization")
            if token == "" || token != secret {
                http.Error(w, "Unauthorized", http.StatusUnauthorized)
                return
            }

            // Jika token sesuai, izinkan masuk
            next.ServeHTTP(w, r)
        })
    }
}
```

Yap, benar. Function di atas adalah contoh middleware dengan pengecekan token sederhana. Tapi poinnya bukan pada validasinya, melainkan pada bentuknya: `AuthMiddleware()` mengembalikan function yang menerima `http.Handler` dan menghasilkan `http.Handler`, dan di dalamnya kita membuat anonymous function untuk validasi token yang dikirimkan user.

Di sini kita bisa melihat dengan jelas peran closure: `secret` yang dikirim saat `AuthMiddleware()` dipanggil tetap bisa diakses oleh handler yang baru dijalankan belakangan, saat request masuk.

Contoh pemakaiannya bisa kurang lebih seperti ini (potongan kode, bukan file lengkap):

```go
func main() {

    auth := AuthMiddleware("my-secret")

    mux := http.NewServeMux()
    mux.Handle("/me", auth(http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        w.Write([]byte("Hello, authenticated user!"))
    })))

    http.ListenAndServe(":8080", mux)
}
```

Perhatikan `auth := AuthMiddleware("my-secret")`. Sekali secret diinisialisasi, setiap request ke `/me` akan divalidasi memakai secret tersebut tanpa kita perlu mengirimkannya sebagai parameter tambahan ke handler.

> Contoh di atas sengaja disederhanakan. Di aplikasi nyata, token biasanya dikirim dengan format `Bearer <token>` dan validasinya lebih kompleks (mengecek signature, masa berlaku, dan lain-lain).

## Kesimpulan

Closure sangat membantu ketika kita ingin membuat sebuah function yang dapat mempertahankan akses terhadap variabel dari lingkungan tempat function tersebut dibuat.

Contohnya pada middleware di atas, konfigurasi `secret` bisa diinisialisasi di `main.go`, kemudian digunakan oleh handler yang implementasinya berada di file terpisah seperti `routes.go`. Kita tidak perlu mengirimkan `secret` berulang kali sebagai parameter karena closure sudah mempertahankan akses terhadap variabel tersebut.

Gimana, cukup jelas? Kalau kamu sebelumnya terbiasa mengandalkan global variabel untuk hal seperti ini, closure adalah alternatif yang lebih rapi: state-nya tetap tersembunyi, cakupannya jelas, dan setiap instance bisa punya konfigurasi sendiri.

Pembahasan di atas adalah catatan pembelajaran saya pribadi. Kesalahan penjelasan dan pemahaman bisa saja terjadi, jadi jika kamu memiliki tambahan atau koreksi, mari kita diskusikan di kolom komentar untuk memperkuat pemahaman kita bersama. Semoga membantu 👋.
