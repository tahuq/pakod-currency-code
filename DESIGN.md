# pakod-currency-code design notes

These design notes explain why pakod-currency-code keeps its currency code report sorted, small and free of runtime dependencies.

Goal: currency code for locale identifiers. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Plural rules vary: some languages have six plural forms, so this case is handled explicitly.
