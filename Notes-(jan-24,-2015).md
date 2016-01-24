- Use JSON to store the data
- For IDs, use random UUID-ish strings
- The 3 main types will each have a separate 2 level deep taxonomy of types to choose from
- The very rough beginning of the hierarchy is [here](https://docs.google.com/document/d/12kkh5xpJ5t8TJ7TYsNfPfZaXtPuN_5a1Pgl0SMj5LMM/edit?usp=sharing)
- I think we should probably use slugs instead of IDs for the types
- users will be able to add and remove "states" to the diagram. A default "base" state is implicit
- elements will need be able to be marked as "inactive" in a certain state. This could make them 100% transparent, or maybe just partially transparen
- a color legend will be available for the market chain elements. Users can add new colors to the legend with a title
- values from the default state should be displayed on other states unless a new value is present

-------------------

Stuff to implement if we have time:

- color legend for connections
- line type legend for connections (dashed, dotted, etc)
- connections b/w element in all 3 sections, not just chain
- better auto-layout for environment & infrastructure
