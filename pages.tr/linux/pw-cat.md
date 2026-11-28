# pw-cat

> PipeWire üzerinden ses dosyalarını çalın ve kaydedin.
> Ayrıca bakınız: `wpctl`, `pw-cli`.
> Daha fazla bilgi için: <https://docs.pipewire.org/page_man_pw-cat_1.html>.

- Varsayılan hedef üzerinden bir WAV dosyası oynat:

`pw-cat {{[-p|--playback]}} {{yol/dosya.wav}}`

- Örnek bir kaydı farklı bir ses seviyesinde kayda al:

`pw-cat {{[-r|--record]}} --volume={{0.1}} {{yol/dosya.wav}}`

- Örnek bir kaydı farklı bir örnek oran kullanarak kayda al:

`pw-cat {{[-r|--record]}} --rate={{6000}} {{yol/dosya.wav}}`

- Yardımı görüntüle:

`pw-cat {{[-h|--help]}}`
