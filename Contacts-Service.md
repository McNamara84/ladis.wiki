<!-- References Index -->
[JSON-LD]: https://json-ld.org/
[Schema.org]: https://schema.org/
[Laravel File Storage]: https://laravel.com/docs/12.x/filesystem
[Laravel Cache]: https://laravel.com/docs/12.x/cache
<!-- End References Index -->

The contacts service provides a way to get contacts as [JSON-LD] data from a [file based storage][Laravel File Storage]. It acts as the central point for all contact data that is displayed in the application, much like an address book. The data is stored in JSON files following [Schema.org] rules and can be displayed in a structured way using the [[Contact View Component]].

This approach allows for a single source of truth for the contact data and makes it easy to reuse the data in several places throughout the application.

## Configuration

The Contacts Service uses the following configuration:

- `cache_key`: The key to use for the cache. Defaults to `contacts`.
- `storage`: An array with the following keys:
  - `directory`: The directory to store the contacts in. Defaults to `contacts`. The full path is `storage/app/private/contacts`.
  - `file_extension`: The file extension to use for the contacts files. Defaults to `json`.

The default configuration is merged into the application configuration during the application boot process by the `ContactsServiceProvider`.

The default configuration can be overridden by publishing the configuration file using the following command:

```bash
php artisan vendor:publish --provider="App\Providers\ContactsServiceProvider"
```

This will create a `contacts.php` file in the `config` directory. Run the following command to get more information about the `vendor:publish` command:

```bash
php artisan help vendor:publish
```

### Roles Mapping

Certain functional roles are mapped to specific contacts. This is done in the `config/site.php` configuration file. The `contacts` array stores the mapping of roles to contacts.

```php
'contacts' => [
    'role' => 'contact-id',
],
```

This way only the configuration file needs to be updated to change the specific contact information that belongs to a role and and not the contact data itself. An example of this is the contact information for the person responsible for privacy matters.

## Caching

The contacts service uses [Laravel's cache system][Laravel Cache] to reduce the number of file reads. 

Use the following command to clear the cache manually to see the latest data after making changes to the contacts data:

```bash
php artisan cache:clear [$CACHE_KEY]
```

The `$CACHE_KEY` is the key used to store the contacts data in the cache. It defaults to `contacts`.

## Public API

The contacts service provides the following methods for checking and retrieving contacts data:

- `__isset($id)`: Checks if a contact exists.
- `__get($id)`: Returns a single contact by ID.
- `all()`: Returns all contacts.
- `getMultiple(array $ids)`: Returns multiple contacts by ID.

## References

- [JSON-LD - JSON for Linked Data][JSON-LD]
- [Schema.org]
- [Laravel File Storage]
- [Laravel Cache]
