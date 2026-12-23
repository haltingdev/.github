# Small apps for groups that run themselves

Some groups have no office to do the organising for them, like the parents who run their children's daycare, or a small team without anyone in admin. We build software for them that takes over the routine work and leaves everything else alone.

This is where the code lives. A good place to start is [fundament](https://github.com/haltingdev/fundament), the groundwork under our Rust services. It covers the parts every service needs and nobody wants to write twice, from sign-in to a clean shutdown. We made it for small services that run as one process with one SQLite file, and you're welcome to build on it too.

If something is broken or unclear, open an issue in the repository it belongs to. For anything else, write to [hello@halting.dev](mailto:hello@halting.dev).

### Why "halting"?

After the [halting problem](https://en.wikipedia.org/wiki/Halting_problem): there is no general way to tell whether a program will ever finish. We can't solve that either. So we keep our software small enough that you can see where it ends.
