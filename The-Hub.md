# The Hub

## SP Metadata in the Hub
The Hub has a unique way of managing metadata for SP's. Normally, there is a special file that holds all the SP metadata
( .../simplesamlphp/simplesamlphp/metadata/saml20-sp-remote.php).  In the hub, by contrast, that file has php code that
pulls metadata in from other files in that folder and its sub-folders.  It will try to pull in metadata from any file 
that has a name that matches "sp-*.php".

For that to work, those files need to return the metadata in an array. For example,
```php
/**
 * SAML 2.0 remote SP metadata for SimpleSAMLphp.
 * Each entry in the array is the metadata for one SP.
 */
return [
    "our-first-sp" => [
        'AssertionConsumerService' => 'https://our-first-sp.org/module.php/saml/sp/saml2-acs.php/ssp-hub',
        ...
    ],
    ...
    "our-last-sp" => [
        'AssertionConsumerService' => 'https://our-last-sp.org/module.php/saml/sp/saml2-acs.php/ssp-hub',
         ...
    ]
];
```

This setup allows for SP metadata to be organized in separate folders and files. For example, you can have the following 
folder structure under the **metadata** folder.

 * first_org/
   * sp-team11.php
   * sp-team12.php
 * second_org/
   * sp-team21.php
   * sp-team22.php
   