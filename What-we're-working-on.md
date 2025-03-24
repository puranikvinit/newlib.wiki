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

<br>

### Code size optimizations status

**Done/In progress:**
* `memcpy()` done by Mahmoud
* `strcmp()` done/worked on by Vinit
* `stpcpy()`, `strcpy`, `strlen()` done by Eric
* `memmove()` done by Marlene
* `memset()` worked on by Eric

**To do:**
* `memchr()`, `memrchr()` compiler does ok job, maybe bne instruction could be replaced with bnez
* `memclr()` doesn't exist at all yet, probably similiar to `memset()`
* `setjmp()` needs different approach than the other functions