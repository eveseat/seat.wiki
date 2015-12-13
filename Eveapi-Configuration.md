![SeAT](http://i.imgur.com/aPPOxSK.png)
**Package**: eveseat/eveapi  
**Config**: [here](https://github.com/eveseat/eveapi/tree/master/src/Config)

### File: `eveapi.access_bits.php`
Defnies the minimum access_masks required for some EVE API calls.

```php

return [

    'char' => [
        'chatchannels'           => 536870912,
        'bookmarks'              => 268435456,
        'locations'              => 134217728,
        'contracts'              => 67108864,
        'contractitems'          => 67108864,
        'accountstatus'          => 33554432,
        'characterinfo'          => 8388608,
        'wallettransactions'     => 4194304,
        'walletjournal'          => 2097152,
        'upcomingcalendarevents' => 1048576,
        'standings'              => 524288,
        'skillqueue'             => 262144,
        'skillintraining'        => 131072,
        'research'               => 65536,
        'notificationtexts'      => 32768,
        'notifications'          => 16384,
        'medals'                 => 8192,
        'marketorders'           => 4096,
        'mailmessages'           => 2048,
        'mailinglists'           => 1024,
        'mailbodies'             => 512,
        'killmails'              => 256,
        'industryjobs'           => 128,
        'facwarstats'            => 64,
        'contactnotifications'   => 32,
        'contactlist'            => 16,
        'charactersheet'         => 8,
        'calendareventattendees' => 4,
        'planetarycolonies'      => 2,
        'planetarypins'          => 2,
        'planetaryroutes'        => 2,
        'planetarylinks'         => 2,
        'assetlist'              => 2,
        'accountbalance'         => 1,
    ],

    'corp' => [
        'bookmarks'              => 67108864,
        'membertrackingextended' => 33554432,
        'locations'              => 16777216,
        'contracts'              => 8388608,
        'contractitems'          => 8388608,
        'titles'                 => 4194304,
        'wallettransactions'     => 2097152,
        'walletjournal'          => 1048576,
        'starbaselist'           => 524288,
        'standings'              => 262144,
        'starbasedetail'         => 131072,
        'shareholders'           => 65536,
        'outpostservicedetail'   => 32768,
        'outpostlist'            => 16384,
        'medals'                 => 8192,
        'marketorders'           => 4096,
        'membertrackinglimited'  => 2048,
        'membertracking'         => 2048,
        'membersecuritylog'      => 1024,
        'membersecurity'         => 512,
        'killmails'              => 256,
        'industryjobs'           => 128,
        'facwarstats'            => 64,
        'containerlog'           => 32,
        'contactlist'            => 16,
        'corporationsheet'       => 8,
        'membermedals'           => 4,
        'assetlist'              => 2,
        'customsoffices'         => 2,
        'accountbalance'         => 1,
    ]
];
```

#### Options 
* *log_requests*  
Specify whether requests to the SeAT API should be logged.