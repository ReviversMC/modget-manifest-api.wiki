## Adding a repository
To be able to work with manifests, you first have to instantiate a repository containing them. In the API, you can do this via the `ManifestRepository` class and its implementation:
```java
ManifestRepository repo
        = new ManifestRepositoryImpl(0, "https://raw.githubusercontent.com/ReviversMC/modget-manifests");
```

As you can see, each `ManifestRepositoryImpl` has to have an ID (should be unique) and a URL leading to the parent folder of your repository.#

## Reading the lookup table
It's mandatory for each Modget manifest repository to have a lookup table in its root directory. You can download it via the `LookupTableDownloader` class:
```java
LookupTable lookuptable = LookupTableDownloader.create().downloadLookupTable(repo);
```

Although it's easier to call
```java
LookupTable lookuptable = repo.getOrDownloadLookupTable();
```
This method downloads the lookup table if not already done, and returns the downloaded one otherwise.