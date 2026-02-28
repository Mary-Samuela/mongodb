# MongoDB Contact Checkpoint

## Database

contact

## Collection

contactlist

## Operations Performed

### Insert Documents

Inserted 5 contacts into contactlist collection.

### Display All Contacts

Used Atlas interface to display all documents.

### Display Contact by ID

Used filter with ObjectId.

### Display Contacts age > 18

Filter used:
{ "age": { "$gt": 18 } }

### Display Contacts age >18 and name contains "ah"

Filter used:
{ "age": { "$gt": 18 }, "firstName": { "$regex": "ah", "$options": "i" } }

### Update Contact

Updated firstName from "Seif" to "Anis".

### Delete Contacts age < 5

Deleted contacts with age less than 5.

## Screenshots

See screenshots folder.
