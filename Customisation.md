## Configuration

You can change integration options, permissions and other preferences in the package config files, which are published to `config/packages/riari/laravel-forum` (L4) or `config` (L5).

## Controller methods

You can override any of the methods in the controller to adjust the behaviour of your forum. The default path for this controller is `app/controllers/ForumController.php` (L4) `app/Http/Controllers/ForumController.php` (L5).

## Views

You can modify the views as published in `app/views/packages/riari/laravel-forum` (L4) or `resources/views/vendor/riari/laravel-forum` (L5). I suggest editing the master view to make it extend your app's main layout to easily integrate the forum with your design.