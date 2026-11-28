# git check-ignore

> Git yoksayma / dışlama (`.gitignore`) dosyalarını analiz et.
> Daha fazla bilgi için: <https://git-scm.com/docs/git-check-ignore>.

- Bir dosya veya dizinin yoksayıldığı veya sayılmadığını kontrol et:

`git check-ignore {{yol/dosya_veya_dizin}}`

- Birden fazla dosya veya dizinin yoksayıldığı veya sayılmadığını kontrol et:

`git check-ignore {{yol/dosya_veya_dizin1 yol/dosya_veya_dizin2 ...}}`

- Her bir satıra tekabül edecek şekilde `stdin`'den yolisimleri kullan:

`git <{{yol/dosya_listesi}} check-ignore --stdin`

- İndeksi kontrol etme:

`git check-ignore --no-index {{yol/dosya_veya_dizin1 yol/dosya_veya_dizin2 ...}}`

- Her yol için eşleşen desene dair detayları dahil et:

`git check-ignore {{[-v|--verbose]}} {{yol/dosya_veya_dizin1 yol/dosya_veya_dizin2 ...}}`
