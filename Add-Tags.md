# How to add new tags

1. Add column to category table

```
php artisan make:migration add_cigarette_butts_to_smoking --table=smoking

// add this to the migration
$table-integer('butts')->unsigned()->nullable();
```

2. Update the frontend 

```
litterkeys.js

    // add new record, increment "id", and make sure the "key" matches the value of the column created in the migration

    smoking: [
        { id: 0, key: 'butts' },            // Cigarette/Butts 
    ]
```

3. Add translation for the value

```
// we need to do this for every language.

resources/js/langs/en/litter.json

    "smoking": {
        "butts": "Cigarettes/Butts"
     }

```

4. Listeners/AddTags/CompileResultsString.php

```
            if ($smoking->butts) {
                $smoking_string .= 'Cigarette/Butts: ' . $smoking->butts; // todo - translation key-value pair
            }
```