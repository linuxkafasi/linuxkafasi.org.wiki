Bu rehber sisteminizin Ubuntu 18.04 olduğunu ve `git` istemcisinin kurulu olduğun baz alarak nasıl:

* Ruby programlama dilinin çalışma ortamının kurulacağını
* RubyGems ve Bundler'ın nasıl kurulacağını
* GCC ve Make'in nasıl kurulacağını

göstercek

## Paket deposunu ve yazılımlarını güncelleyin

En başta emin olmamız gereken en önemli kısım yazılım paket depolarımızın güncel olmasıdır.

```bash
sudo apt update # depoları gunceller
sudo apt -y upgrade # en son paket güncellemelerini indirir
```

## Ruby dilini indirilmesi

> Ubuntu'da Ruby dilini indirdiğiniz zaman RubyGems ile birlikte gelmektedir

```bash
sudo apt install -y ruby ruby-dev
```

## Bundler indirilmesi

```bash
sudo gem install bundler
```

### GCC ve Make indirilmesi

```bash
sudo apt install -y build-essential
```

Artık README.md de ki [Kurulum](https://github.com/linuxkafasi/linuxkafasi.org#kurulum) aşamasını takip edebilirsiniz