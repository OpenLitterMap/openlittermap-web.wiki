# How to add new tags

1. Add column to category table

```
php artisan make:migration add_cigarette_butts_to_smoking --table=smoking

// add this to the migration
$table->integer('butts')->unsigned()->nullable();
```

2. Update the frontend 

```
litterkeys.js

    // add new record
    // increment "id"
    // make sure the "key" matches the value of the column created in the migration
    // Add a comment of the litter string

    smoking: [
        { id: 0, key: 'butts' }, // Cigarette/Butts 
    ]
```

3. Add translation value for the key

```
// we need to do this for every language.

resources/js/langs/en/litter.json

    "smoking": {
        "butts": "Cigarettes/Butts"
     }

```

4. Listeners/AddTags/CompileResultsString.php

// todo - there is some duplication here with CompileResultsString.php command. We need to extract the code and share it 

```
   if ($smoking->butts) {
       $smoking_string .= 'Cigarette/Butts: ' . $smoking->butts; // todo - add translation keys here
   }
```

5. Add the data to the Export class

```

CreateCSVExport.php

// 1. Add the column to the headings

// Smoking
'cigaretteButts', // this is what the user will see in the CSV header. It does not need to match the column you defined earlier.

// 2. During the loop, add the value to this column if it exists

// Smoking
$row->smoking ? $row->smoking->butts : null,

```