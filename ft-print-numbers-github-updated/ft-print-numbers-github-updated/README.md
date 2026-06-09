# ft_print_numbers

Bu proje, C dili ile yazılmış basit bir sayı yazdırma uygulamasıdır. Program `0` rakamından `9` rakamına kadar olan karakterleri sırayla ekrana yazdırır.

## Özellikler

- `0-9` arasındaki rakamları yazdırır.
- `ft_print_numbers` fonksiyonu ayrı bir dosyada tutulur.
- `ft_putchar` fonksiyonu karakter yazdırmak için kullanılır.
- Test için basit bir `main.c` dosyası eklenmiştir.
- Dosyalar 42-style header formatına göre düzenlenmiştir.

## Kullanılan Teknolojiler

- C
- GCC
- Makefile

## Dosya Yapısı

```text
ft-print-numbers-github-updated/
├── src/
│   ├── ft_print_numbers.c
│   ├── ft_putchar.c
│   └── main.c
├── Makefile
├── README.md
├── .gitignore
└── LICENSE
```

## Kurulum ve Çalıştırma

Projeyi indirdikten sonra klasörün içine girin:

```bash
cd ft-print-numbers-github-updated
```

Projeyi derleyin:

```bash
make
```

Programı çalıştırın:

```bash
./ft_print_numbers
```

Beklenen çıktı:

```text
0123456789
```

Derlenen dosyaları temizlemek için:

```bash
make clean
```

## Not

Asıl fonksiyon `src/ft_print_numbers.c` dosyasındadır. `main.c` ve `ft_putchar.c` dosyaları GitHub üzerinde projenin kolayca test edilebilmesi için eklenmiştir.

## Lisans

Bu proje MIT lisansı ile paylaşılmıştır.
