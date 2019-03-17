## Windows için Jekyll Kurulum Rehberi

Bu rehber Windows sisteminize *RubyInstaller* vasıtasıyla *Jekyll* kurulumunu gösterecek.

Windows, resmi olarak desteklenmeyen bir platform olsa da, doğru adımlar ile Windows üzerinde kullanılabilir. Windows’ta Jekyll çalıştırmanın en kolay yolu RubyInstaller kullanmaktır.

1. RubyInstaller’ın Ruby+Devkit versiyonunu [buradan](https://rubyinstaller.org/downloads/) indirin ve kurun
2. Yeni bir komut istemcisi açın ve : 
        `gem install jekyll bundler`
   komutunu kullanarak Jekyll ve paketleyiciyi(Bundler) kurun.
3. Şu komutu kullanarak düzgün yüklenip yüklenmediğini kontrol edin: 
        `jekyll -v`

Bu kadar, artık Jekyll kullanmaya hazırsınız!

### Kodlama Biçimi Uyarısı

Özellikle Windows üzerinde çalıştığımız için, *UTF-8* kodlama kullananların, dosyalarında *“BOM olmadan UTF-8”* kodlama seçeneğinin bulunmasına kesinlikle dikkat etmeleri gerekiyor, aksi takdirde bu durum bazı karakterlerin ve hatta sayfaların tamamen bozulmasına sebep olabilir. 
