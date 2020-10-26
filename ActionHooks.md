FluentCRM trigger action hook on different life-cycle of your contact and other modules.

## Contact Specific Actions Hooks

````php
<?php

// New contact created
 do_action('fluentcrm_contact_created', $contact);

// contact updated
do_action('fluentcrm_contact_updated', $contact);

// contact updated
do_action('fluentcrm_contact_updated', $contact);

// Contact added to lists
do_action( 'fluentcrm_contact_added_to_lists', $listIds, $contact);

// Contact removed from
do_action( 'fluentcrm_contact_removed_from_lists', $listIds, $contact);

// Contact added to tags
do_action( 'fluentcrm_contact_added_to_tags', $tagIds, $contact);

// Contact removed from tags
do_action( 'fluentcrm_contact_removed_from_tags', $tagIds, $contact);

// contact status change to subscribed
do_action('fluentcrm_subscriber_status_to_subscribed', $contact, $oldStatus);

// contact status change to unsubscribed
do_action('fluentcrm_subscriber_status_to_unsubscribed', $contact, $oldStatus);



````