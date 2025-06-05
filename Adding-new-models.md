## Step 1: Create a new model template
Open your terminal and navigate to your Laravel project root directory. Run:

`php artisan make:model MODEL_NAME`

Example: `php artisan make:model Material`

Naming convention for Laravel models: Singular, first letter capitalized, rest camel case

## Step 2: Open the model file
Navigate to `app/Models/` and open your newly created model file:

```
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;

class Product extends Model
{
    //
}
```