```sh
# in msys2
pacman -S yacc zip
make
mv a.exe awk.exe
cp /usr/bin/msys-2.0.dll .
zip "onetrueawk-$(git describe --abbrev --tags)-x86_64.zip" awk.exe msys-2.0.dll
```