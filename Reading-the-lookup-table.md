It's mandatory for each Modget manifest repository to have a lookup table in its root directory. You can download it via the `LookupTableDownloader` class:
```java
LookupTable lookuptable = LookupTableDownloader.create().downloadLookupTable(repo);
```

Although it's easier to call
```java
LookupTable lookuptable = repo.getOrDownloadLookupTable();
```
This method downloads the lookup table if not already done, and returns the downloaded one otherwise.