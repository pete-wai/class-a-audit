# FedRAMP 20x Class A rules audit

[Read the report](https://pwai.dev/class-a-audit/) or inspect the [review register](review.html), [independent provider review](provider.html) and [unmodified Class A export](class-a.json).

The December 3, 2026 edition reviews 71 provider rules and 46 indicators. It uses only the 20x Class A export. This independent AI-assisted research is unofficial.

## Reproduce the source

Check out FedRAMP/rules at eb4b502feda7897f9027f0917c83646791d2b64b. In its tools directory, with Bun 1.3.14, run:

~~~sh
bun install --frozen-lockfile
bun export-profile.ts 20x A > class-a.json
~~~

The SHA-256 of the reviewed file is e13a0a389274f6616732b6b84d929394b566b5ff6b957f972ad8cdd7627b9f7a. GitHub Pages serves the static report from the root of main. The November edition is available in Git history at 32d421c.
