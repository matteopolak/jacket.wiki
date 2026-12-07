Exporting declarations from a scope and what is visible where.

## Export into the parent scope

Declarations are public by default, and a declaration is exported into the scope that contains it. The language also has a separate export scope for module declarations. When an overload is exported, every declaration on that overload's list is exported with it. <sup>[1](https://www.youtube.com/watch?v=iUYZNbUKVAc&t=1575s "jblow-2017-01-22-demo-renamers-static-if, 0:26:15") [2](https://www.youtube.com/watch?v=T-zZoQMHNQc&t=3793s "jblow-stream-2021-06-24-bugsnax-little-old-place-where, 1:03:13") [3](https://www.youtube.com/watch?v=HG0pzy_PMiQ&t=809s "jblow-2018-06-01-livestream-early-morning-bug-fixes-30, 0:13:29")</sup>

## Visibility

Declarations in the export scope are visible to whoever exports them. Restoring the public scope makes the code that follows it available to `import` and `load`. <sup>[1](https://www.youtube.com/watch?v=6CH82aUc0DA&t=10156s "jblow-stream-2021-04-18-game-gramming-pro-edition, 2:49:16") [2](https://www.youtube.com/watch?v=tsxsLgvSkTs&t=1817s "steven-mccauley-2026-11-22-learning-jai-programming-episode-5, 0:30:17")</sup>

## Assignment after export

Exporting the values of the current scope changes how assignments resolve. A plain assignment to a name, such as `program_name`, sets the field of that name in the enclosing flag context. <sup>[1](https://www.youtube.com/watch?v=DMuahT5Ae08&t=3152s "tsoding-daily-2026-06-30-my-approach-parsing-command-line-arguments, 0:52:32")</sup>

---

Generated from [`docs/language/scope-export.md`](https://github.com/matteopolak/jacket/blob/main/docs/language/scope-export.md). Fix the source, not this page.
