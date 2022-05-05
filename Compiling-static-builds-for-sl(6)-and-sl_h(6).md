### Requirements
- MSYS2
- [sl source tree](https://github.com/mtoyoda/sl), or if you want, one with [sl-h](https://github.com/kerolasa/sl/tree/sami)

### Build dependencies:
In the `mingw32` or `mingw64` shell, install `gcc` and `ncurses`:
```bash
# mingw32
pacman -S mingw-w64-i686-ncurses mingw-w64-i686-gcc

# mingw64
pacman -S mingw-w64-x86_64-ncurses mingw-w64-x86_64-ncurses
```
### Patching sl
The `curses.h` header file is located under `ncurses/curses.h`:
```diff
diff --git a/sl-h.c b/sl-h.c
index a56dc1a..945fdcb 100644
--- a/sl-h.c
+++ b/sl-h.c
@@ -34,7 +34,7 @@
 #include <stdlib.h>
 #include <string.h>
 #include <time.h>
-#include <curses.h>
+#include <ncurses/curses.h>
 #include <signal.h>
 #include <unistd.h>
 #include "sl-h.h"
```

### Patching sl-h
Aside from the previous header location change, `sl-h.c` uses `seed48(3)` and `srand48(3)` which isn't available on MinGW. Instead, change them to `srand(3)` and `(float) rand() / RAND_MAX`:
```diff
diff --git a/sl-h.c b/sl-h.c
index a56dc1a..945fdcb 100644
--- a/sl-h.c
+++ b/sl-h.c
@@ -646,7 +643,7 @@ int main(int argc, char *argv[])
     }
     time(&t);
     s = (unsigned short int)t;
-    seed48(&s);
+    srand(s);
 #ifdef DEBUG
     PASSNUM = 3;
     ONEDIREC = 1;
@@ -656,13 +656,13 @@ int main(int argc, char *argv[])
     if (INTR == 0) {
         signal(SIGINT, SIG_IGN);
     }
-    PASSNUM = (int)(drand48() * 20.0) + 10;
-    if (drand48() > 0.5) {
+    PASSNUM = (int)((float) rand()/RAND_MAX * 20.0) + 10;
+    if ((float) rand()/RAND_MAX > 0.5) {
       ONEDIREC = 1;
     } else {
       ONEDIREC = 0;
     }
-    WAIT_TIME = (USLEEP_ARG0_TYPE)(drand48() * 50000.0);
+    WAIT_TIME = (USLEEP_ARG0_TYPE)((float) rand()/RAND_MAX * 50000.0);
 #endif
     ALL_LENGTH = (3 * D51LENGTH + (PASSLENGTH * (PASSNUM - 1)) + LPASSLENGTH);
```

### Compiling
Defining `NCURSES_STATIC` is required to link some symbols:
```bash
gcc -O -Wall -o sl sl.c -lncursesw -static -DNCURSES_STATIC
gcc -O -Wall -o sl-h sl-h.c -lncursesw -static -DNCURSES_STATIC
```