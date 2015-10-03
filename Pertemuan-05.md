## Tipe Data

Pada dasarnya hanya tipe data angka BOOLEAN ('0' dan '1') yang dapat di proses atau dikenali oleh komputer. Namun demikian dalam Bahasa C telah dikembangakan beberapa jenis tipe data lain yang dapat di proses dalam program. Tipe data tersebut di bagi dalam tiga kelompok sebagai berikut:

No | Tipe data dan Keterangan 
--- | ---
1 | ***Dasar*** berupa data aritmatik yang terdiri atas (a) angka Integer (bilangan bulat) dan (b) angka pecahan (folating-point)
2 | ***Enumerated*** serupa dengan aritmatik (integer) digunakan untuk mendefinisikan variabel yang hanya dapat diisi dengan nilai bilangan bulat tertentu.
3 | ***Void*** kata (penentu) void digunakan untuk variabell atau fungsi yang tidak memiliki nilai apapun (kosong).
4 | ***Turunan*** termasuk di dalamnya adalah Pointer, Array, Sturcture, Union, dan Function.

Tipe data Array dan Structure termasuk dalam kelompok kolektif, tipe data untuk Function adalah tipe data yang akan dihasilkan dari sebuah function (fungsi). Berikut adalah contoh detail dari tipe data dasar.

# Integer

Tabel berikut ini berisi daftar tipe data integer yang dikenal dalam bahasa C

Tipe | Ukuran dalam memori | Range nilai 
--- | --- | ---
char | 1 byte | -128 to 127 or 0 to 255
unsigned char | 1 byte | 0 to 255
signed char | 1 byte | -128 to 127
int | 2 or 4 bytes | -32,768 to 32,767 or -2,147,483,648 to 2,147,483,647
unsigned int | 2 or 4 bytes | 0 to 65,535 or 0 to 4,294,967,295
short | 2 bytes | -32,768 to 32,767
unsigned short | 2 bytes | 0 to 65,535
long | 4 bytes | -2,147,483,648 to 2,147,483,647
unsigned long | 4 bytes | 0 to 4,294,967,295

Untuk mendapatkan ukuran variabel yang sebenarnya (dalam platform tertentu) dapat menggunakan operator ` sizeof `. Ekspresi ` sizeof(obyek) ` menghasilkan ukuran memori dari ` obyek ` dalam satuan ` byte `. Berikut ini adalah contoh kode untuk mendapatkan ukuran memeori sebuah variabel:

	#include <stdio.h>
	#include <limits.h>
	
	int main()
	{
		printf("int memerlukan memori : %d byte\n", sizeof(int));
		
		return 0;
	}

# Floating-Point (angka Pecahan)

Tabel berikut ini berisi tipe data angka pecahan yang terdapat dalam bahasa C:

Tipe | Ukuran memori | range nilai | Kepresisian 
--- | --- | --- | ---
float | 4 byte | 1.2E-38 s/d 3.4E+38 | 6 decimal places
double | 8 byte | 2.3E-308 s/d 1.7E+308 | 15 decimal places
long double | 10 byte | 3.4E-4932 s/d 1.1E+4932 | 19 decimal places




