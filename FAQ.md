# FAQ — RHP Press

**Is RHP Press a WordPress fork?**
No. Your WordPress site is compiled into a Rust program, and the new RHP Press dashboard is written from scratch in Rust. Your content stays in the same database, so the WordPress dashboard keeps working until you decide to cut over.

**Do I have to learn a new dashboard?**
No. The familiar wp-admin keeps working. The RHP Press dashboard follows the same layout and names, so it feels familiar from the first minute.

**What happens to my plugins?**
They move with the site. Where RHP Press has a built-in module (SEO, forms, analytics, redirects, backups, two-factor login), the plugin can be retired. Moving its settings as a proposal you approve in the dashboard is on the way; plugin secrets and code are never copied.

**Can I leave?**
Yes, at any time: database backups to download and a full export in the WordPress format (WXR).

**Is the source code available?**
Not at this time. This repository is a product card.

**Who makes it?**
Sebastian Markowski (@seboszka) and ATRUOS sp. z o.o., Wrocław, Poland.
