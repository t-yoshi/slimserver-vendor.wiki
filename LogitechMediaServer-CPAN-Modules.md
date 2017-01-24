#build

##Debian 9 (perl-5.24, arm)

```bash
dpkg -i logitechmediaserver_7.9.0~XXXXX_arm.deb

apt-get install libgd-dev rsync yasm

cd slimserver-vendor/CPAN
MAKEFLAGS=-j4 ./buildme.sh

cp -r build/5.24/lib/perl5/* /usr/share/squeezeboxserver/CPAN/arch/5.24
```