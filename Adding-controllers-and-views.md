A quick start guide for adding new controllers.
> [!TIP]
> - Troubleshooting is easier if you commit and push after every step.

## Step 1: Generating a new controller file
Run `php artisan make:controller CONTROLLERNAMEController` to generate a new, empty controller file.

## Step 2: Generating a new view file
Run `php artisan make:view VIEWNAME` to generate a new, empty controller file.

## Step 3: Adding index() method
To ensure that the view is displayed as soon as the new controller is called, we should create a small method called `index()`:
```
public function index()
    {
        return view('changelog');
    }
```

## Step 4: Adding a route to the controller
Open the file `routes\web.php` and add a new route. In my case I would like to make a route for `/changelog`:
```
Route::get('/changelog', [ChangelogController::class, 'index']);
```
> [!NOTE]
>When we now call [localhost:8000/changelog](http://localhost:8000/changelog), this route calls the `index()` method in the controller (in my case, ChangelogController). Since we only wrote in `index()` that the new view should be called, our newly created view is now displayed at [localhost:8000/changelog](http://localhost:8000/changelog).