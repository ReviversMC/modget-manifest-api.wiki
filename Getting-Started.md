## Adding a repository
To be able to work with manifests, you first have to instantiate a repository containing them. In the API, you can do this via the `ManifestRepository` class and its implementation:
```java
ManifestRepository repo
        = new ManifestRepositoryImpl(0, "https://raw.githubusercontent.com/ReviversMC/modget-manifests");
```

As you can see, each `ManifestRepositoryImpl` has to have an ID (should be unique) and a URL leading to the parent folder of your repository.