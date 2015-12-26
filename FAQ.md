![SeAT](http://i.imgur.com/aPPOxSK.png)
Frequently Asked Questions. The place where you come to check if there is any common problems, and hopefully solutions to them!

#### Q. Can I upgrade SeAT 0.x to SeAT 1.x?
A. No. SeAT 1.x is **very** different under the hood when compared to SeAT 0.x. Some work is being done to get migration scripts to import data into a SeAT 1.x installation from SeAT 0.x.

#### Q. When I try and install SeAT, I get an error like: `[InvalidArgumentException] Could not find package eveseat/seat with stability stable.`
A. Make sure you have at **least** PHP 5.5.14 installed.

#### Q. When viewing certain pages, I get an error like: `'The Symfony\Component\Intl\NumberFormatter\NumberFormatter::__construct() method's argument $style value 0 behavior is not implemented. The available styles are: CURRENCY, DECIMAL..  Please install the "intl" extension for full localization capabilities.'`
A. Ensure that you have the `php-intl` package installed.

#### Q. Opps! It broke! How do I report it?
A. See [https://github.com/eveseat/seat/wiki/Reporting-Bugs](https://github.com/eveseat/seat/wiki/Reporting-Bugs)