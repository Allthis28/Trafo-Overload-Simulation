# Simulasi Thermal Overload Transformator Distribusi
Model first principle untuk trafo 100 kVA dengan lima skenario pembebanan (50–150%). Menggunakan neraca energi satu simpul dan solusi analitik, diverifikasi dengan metode Euler.

## Cara menjalankan
1. Buka https://colab.research.google.com/.
2. Pilih File > Upload notebook, lalu unggah `Trafo_Overload.ipynb`.
3. Pilih Runtime > Run all. Tidak diperlukan file lokal atau data eksternal.
4. Ubah parameter pada sel input jika ingin menguji skenario lain.

## Isi repositori
- `Trafo_Overload.ipynb`: teori, kode, grafik, verifikasi, pembahasan dan referensi.
- `scenario.csv`: contoh input (juga tertanam dalam notebook agar mandiri).
- `requirements.txt`: dependensi.

## Batasan
Parameter dan ambang 90°C adalah asumsi akademis. Temperatur adalah temperatur ekuivalen, bukan hot-spot atau top-oil. Tidak untuk penetapan batas operasi aktual. Referensi IEC 60076-7:2018 digunakan sebagai konteks, bukan klaim kepatuhan model.
