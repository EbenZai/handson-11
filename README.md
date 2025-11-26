**Nama:**[Eben Heyjer Zai]
**NIM:** [2481014]
**Kelas:** [Teknik Informatika]
**Mata Kuliah:** Pemrograman Berorientasi Objek

## Catatan Pembelajaran

SOLID Principles: ISP & DIP
Praktikum penerapan Interface Segregation Principle dan Dependency Inversion Principle.
ISP (Interface Segregation Principle)
Bad: Satu interface Document dengan 5 method. PDF dan Image dipaksa implement method yang tidak mereka pakai, jadinya banyak throw exception.
Good: Pecah jadi 5 interface kecil (Readable, Editable, Printable, Calculable, Resizable). Tiap class cuma implement yang diperlukan.
Hasil: Lebih clean, tidak ada exception, compile-time checking.
DIP (Dependency Inversion Principle)
Bad: PaymentService langsung bikin object dengan new. Susah diganti dan susah ditest.
Good: Pakai interface untuk semua dependency. Inject lewat constructor. Bisa ganti implementasi dengan mudah (misal Stripe ke PayPal).
Hasil: Loose coupling, gampang test pakai mock, flexible.