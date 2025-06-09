## Step 1: Generate unit test template

Run `php artisan make:test TESTCASENAMETest` in console to generate a new Template.

Naming convention for TESTCASENAME: Name of the class you want to test or were the method for testing is.

## Step 2: Open the test file

Navigate to tests/Feature/ and open your newly created test file:
```
<?php

namespace Tests\Feature;

use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Foundation\Testing\WithFaker;
use Tests\TestCase;

class InstitutionTest extends TestCase
{
    /**
     * A basic feature test example.
     */
    public function test_example(): void
    {
        $response = $this->get('/');

        $response->assertStatus(200);
    }
}
```