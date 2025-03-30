### Eric
* ~~`stpcpy()`~~
* ~~`strcpy()`~~
* ~~`strlen()`~~
* `memset()`
* Branches: `stropt_v4`, `stropt_v5`

<br>

### Mahmoud
* `memcpy()`

<br>

### Marlene
* `memmove()`
* Branch: `memmove_opt_v1`

<br>

### Vinit
* `strcmp()`
* `setjmp()`
* Branches: `strcmp-opt`, `setjmp-opt`

<br>

### Code size optimizations status
Branch: `size-opt`

**Done**
* `memcpy()` done by Mahmoud
* `memset()` done by Eric, Marlene
* `memmove()` done by Marlene
* `stpcpy()`, `strcpy`, `strlen()` done by Eric (already upstreamed)

**In progress:**
* `strcmp()`, `setjmp()` worked on by Vinit

**To do:**
* `memchr()`, `memrchr()`
* `memclr()` doesn't exist at all yet, probably similiar to `memset()`