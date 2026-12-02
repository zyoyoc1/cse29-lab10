# My CSE 29 Page

**Welcome to my first website!**

[Meet my study buddy](./buddy.html)

![My study buddy, Octocat](https://octodex.github.com/images/original.png)


---

## Octocat’s pointer puzzle

> Two variables, one address. What changes when the pointer writes?

### The setup

- `snacks` starts at **2**.
- `paw` points to `snacks`.

```c
int snacks = 2;
int *paw = &snacks;
*paw += 1;
```

### Trace it

1. Read `&snacks` as *the address of snacks*.
2. Follow `paw` back to that address.
3. Add one to the value stored there.

**Answer:** Octocat now has *three* snacks.  
The \* in `*paw` means “follow the pointer.”
