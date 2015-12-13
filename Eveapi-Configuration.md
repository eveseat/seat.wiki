![SeAT](http://i.imgur.com/aPPOxSK.png)
**Package**: eveseat/eveapi  
**Config**: [here](https://github.com/eveseat/eveapi/tree/master/src/Config)

### File: `eveapi.config.php`

```php

return [

    'pheal'            => [
        'user_agent' => 'Testing SeAT 1.0 (harro foxfour!)',
        'cache_path' => storage_path() . '/app/pheal/',
        'log_file'   => storage_path('logs/pheal.log')
    ],

    'cache_keys'       => [
        'down'                   => 'eve_api_down',
        'down_until'             => 'eve_api_down_until',
        'api_error_count'        => 'eve_api_error_count',
        'connection_error_count' => 'eve_api_conn_error_count'
    ],

    'limits'           => [
        'eveapi_errors'     => 150,
        'connection_errors' => 15
    ],

    'disabled_workers' => [
        'api'         => [],
        'character'   => [
            // Seat\Eveapi\Api\Character\AccountBalance::class,
        ],
        'corporation' => [],
        'eve'         => [],
        'map'         => [],
        'server'      => []
    ]
];
```

#### Options 
* *pheal.user_agent*  
Specify the HTTP User-Agent string that is sent to the CCP EVE XMLAPI Server.

* *pheal.cache_path*  
Specify the path to use for the Pheal XML cache. This cache is used to write the downloaded XML files for later retrieval if the cached_until timers have not yet expired.

* *pheal.log_file*  
Specify the log file to write Pheal access and error logs to.

* *cache_keys.down*  
The key to use when referring to the EVE API Down status