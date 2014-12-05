to register your own handlers just follow [[Implement your own handler]] guide.

Then register your class a service in the container, and add the **patch_manager.handler** tag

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