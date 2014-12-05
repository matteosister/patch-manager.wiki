[[Next (Bundle Configuration) ►|Bundle Configuration]]

To install the Symfony Bundle just require the library with composer

``` json
{
    "require": {
        "cypresslab/patch-manager": "1.0.*@dev"
    }
}
```

and add it to the **app/AppKernel.php** file inside the *registerBundles()* method

``` php
public function registerBundles() {
    // other bundles...
    $bundles[] = new PatchManager\Bundle\PatchManagerBundle();
}
```

[[Next (Bundle Configuration) ►|Bundle Configuration]]