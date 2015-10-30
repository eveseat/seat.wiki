![SeAT](http://i.imgur.com/aPPOxSK.png)
## Quick install

To get up and running for development purposes, follow the next few quick steps:

- Get composer if don't already have it: `curl -sS https://getcomposer.org/installer | php`  
- Create the seat project: `php composer.phar create-project eveseat/seat -s dev`. This will leave SeAT in the `seat` directory relative to the one you ran the `create-project` command in.  
- `cd` to the `seat` directory and publish the packages migrations / assets: `php artisan vendor:publish --force`  
- Edit `.env` with your MySQL database details
- Run the migrations: `php artisan migrate`  
- Serve the development server: `php artisan serve`