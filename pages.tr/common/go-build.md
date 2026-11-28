# go build

> Go kaynaklarını derle.
> Daha fazla bilgi için: <https://pkg.go.dev/cmd/go#hdr-Compile_packages_and_dependencies>.

- Bir 'package main' dosyasını derle (çıktı uzantısız bir dosya ismi olacak):

`go build {{yol/main.go}}`

- Çıktı dosya ismini belirterek derle:

`go build -o {{yol/binary}} {{yol/kaynak.go}}`

- Bir paket yarat:

`go build -o {{yol/binary}} {{yol/paket}}`

- Bir ana paketi veri yarış tanımlayıcısını etkinleştirerek çalıştırılabilir olarak derle:

`go build -race -o {{yol/çalıştırılabilir}} {{yol/ana_paket}}`
