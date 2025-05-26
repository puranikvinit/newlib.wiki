### Eric
* ~~`stpcpy()`~~
* ~~`strcpy()`~~
* ~~`strlen()`~~
* ~~`memset()`~~
* ~~`memchr()`~~
* ~~`memrchr()`~~
* Branches: `memchr`, `memset`, `stropt_v4`, and `stropt_v5`

<br>

### Mahmoud
* `memcpy()`

<br>

### Marlene
* `memmove()`
* Branch: `memmove_opt_v1`, `memmove_speed_opt`

<br>

### Vinit
* `strcmp()`
* `setjmp()`
* Branches: `strcmp-opt`, `setjmp-opt`

<br>

### Code size and speed optimizations status

**In Upstream:**
* `memcpy()` done by Mahmoud
* `memset()` (size) done by Eric, Marlene
* `memmove()` done by Marlene
* `memchr()`, `memrchr()`, `stpcpy()`, `strcpy`, and `strlen()` done by Eric

<br>

**In Progress:**
* `strcmp()`, `setjmp()` worked on by Vinit
* `memset()` (speed), maintainer reviewed and approved, now waiting to be upstreamed, worked on by Eric

<br>

**To Do:**
* `memclr()` doesn't exist at all yet, probably similiar to `memset()`