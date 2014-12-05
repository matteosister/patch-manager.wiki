To use your own handlers you just need to register your handler in the container.

You can follow the [[Implement your own handler]] guide to create the class.

Then register it as a service in the container, adding the **patch_manager.handler** tag

``` xml
<services>
    <service id="cypress.test_bundle.patch_manager.my_custom_handler"
             class="Cypress\TestBundle\PatchManager\MyCustomHandler">
        <tag name="patch_manager.handler" />
    </service>
</services>
```

or in yaml:

``` yaml
services:
  cypress.test_bundle.patch_manager.my_custom_handler:
    class: Cypress\TestBundle\PatchManager\MyCustomHandler
    tags:
      - { name: patch_manager.handler }
```