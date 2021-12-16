Once you have the lookup table, you can already do basic workflows like searching for mods. Each lookup table is comprised of multiple `LookupTableEntries`, which contain basic metadata like the mod's `id`, `alternativeNames`, the associated `tags` and a list of available `packages`.

So if you want to search for mods matching a specific criteria, you can do it like this:
```java
String searchTerm = "fabric";
List<LookupTableEntry> foundEntries = new ArrayList<>();

for (LookupTableEntry entry : lookupTable.getEntries()) {
    if (entry.getId().toLowerCase().contains(searchTearm.toLowerCase())) {
        foundEntries.add(entry);
    }
    else if (entry.getAlternativeNames.contains(searchTerm)) {
        foundEntries.add(entry);
    }
    else if (entry.getTags.contains(searchTerm)) {
        foundEntries.add(entry);
    }
}
```