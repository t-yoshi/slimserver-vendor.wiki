#build

##Debian

```bash
apt-get install libgd-dev rsync yasm

cd CPAN
MAKEFLAGS=-j4 ./buildme.sh
```