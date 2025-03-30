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

<br>

### Vinit
* `strcmp()`
* `setjmp()`
* Branches: `strcmp-opt`, `setjmp-opt`

<br>

### Code size optimizations status

**Done/In progress:**
* `memcpy()` done by Mahmoud
* `stpcpy()`, `strcpy`, `strlen()` done by Eric
* `memmove()` done by Marlene

**In progress:**
* `memset()` worked on by Eric
* `strcmp()`, `setjmp()` worked on by Vinit

**To do:**
* `memclr()` doesn't exist at all yet, probably similiar to `memset()`
* `setjmp()` needs different approach than the other functions