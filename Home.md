# Be Legitimate. Period.

### C++

1. Do not use `delete` or `delete[]`. Use of `new` or `new[]` is *deprecated*. Use `std::make_unique` and `std::vector` where possible.
2. Prefer **unsigned** integers to signed ones. Do not use signed ones unless you *have* to.
3. Use **declarative** integral types such as `std::size_t`, `std::ptrdiff_t`, `std::int32_t` etc. Never mistake `long` for `std::int64_t` whatsoever. **Avoid** plain `int`.
4. Always *declare* a **virtual** destructor as the **first** virtual function of the class it belongs to.
5. Do not *define* the virtual destructor of a class (but not that of a *class template*) in a header, including **implicitly defined** ones. That is, should it be useful, *declare* it explicitly in that header, then define it elsewhere.

### Git

1. `git merge` without `--ff-only` is prohibited.
2. `git pull` is prohibited as well, because it is equivalent to `git fetch && git merge FETCH_HEAD`. However `git pull --rebase` is allowed in addition to `git pull --ff-only`.
3. Force-pushing is disallowed for master or release branches.
