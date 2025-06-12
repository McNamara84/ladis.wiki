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