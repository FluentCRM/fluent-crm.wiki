FluentCRM has the following PHP api functions so you can easily add/modify contacts.

````php
<?php

$contactApi = FluentCrmApi('contacts');

/*
* Find a contact by Email or Contact ID
* You can find a contact by email or contact id (ContactId is not the user ID).
* @return: false or Contact Model Object
/*
$contact = $contactApi->getContact($emailOrContactId);

/*
* Find a contact by user_id
* You can find a contact by user_id
/*
$contact = $contactApi->getContact($userId);

/*
* get current logged in user's contact profile
* 
/*
$contact = $contactApi->getCurrentContact();
````

## Accessing Contact Properies
````php
/*
* Accessing contact properties
*/
$contact->first_name;
$contact->last_name;
$contact->email;
$contact->tags; // Tags array that are assigned to the contact 
$contact->lists; // Lists array that are assigned to the contact
````

## Updating Contact Properies
````php
/*
* Accessing contact properties
*/
$contact->first_name = 'New First Name';
$contact->last_name = 'Last Name';
$contact->save();
````


