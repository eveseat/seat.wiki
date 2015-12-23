![SeAT](http://i.imgur.com/aPPOxSK.png)
Frequently Asked Questions. The place where you come to check if there is any common problems, and hopefully solutions to them!

#### Q. When I try and install SeAT, I get an error like: `[InvalidArgumentException] Could not find package eveseat/seat with stability stable.`
A. Make sure you have at **least** PHP 5.5.14 installed.

#### Q. When viewing certain pages, I get an error like: `'The Symfony\Component\Intl\NumberFormatter\NumberFormatter::__construct() method's argument $style value 0 behavior is not implemented. The available styles are: CURRENCY, DECIMAL..  Please install the "intl" extension for full localization capabilities.'`
A. Ensure that you have the `php-intl` package installed.