## Step 1: Create a new migration file
Open your terminal and navigate to our project root directory where you clone the repository. Run:

`php artisan make:migration create_TABLENAME_table`

Naming convention for TBALENAME: plural, lowercase

**Exampel:**

`php artisan make:migration create_materials_table`

This creates a new file in `database/migrations/` with a template.

## Step 2: Open the migration file
Navigate to database/migrations/ and open the newly created file. You'll see:

```
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    public function up(): void
    {
        Schema::create('TABLE_NAME', function (Blueprint $table) {
            $table->id();
            $table->timestamps();
        });
    }

    public function down(): void
    {
        Schema::dropIfExists('TABLE_NAME');
    }
};
```

## Step 3: Define your table structure
Add columns between `$table->id();` and `$table->timestamps();`:

```
public function up(): void
{
    Schema::create('TABLE_NAME', function (Blueprint $table) {
        $table->id();
        // Add your columns here
        $table->string('BEISPIELNAME'); // This is an example for a column with datatype string
        $table->timestamps();
    });
}
```

You can find all possible data types in Laravel [here](https://laravel.com/docs/12.x/migrations#available-column-types).