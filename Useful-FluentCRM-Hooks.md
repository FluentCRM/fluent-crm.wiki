### Disable Email Open Tracking

```php

add_filter('fluentcrm_disable_email_open_tracking', '__return_true');

```

### Disable Email Click Tracking

```php

add_filter('fluent_crm/track_click', '__return_false');

```

### Add Custom Name Prefixes for FluentCRM Contacts

```php
add_filter('fluentcrm_contact_name_prefixes', function ($prefixes) {
   $prefixes[] = 'Dr.';
   $prefixes[] = 'Eng.';
   return $prefixes;
});
```

