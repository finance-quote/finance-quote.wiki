# Documentation
This page includes documentation that is not included in the PODs derived from the Perl Modules.

* FAQ
* Hackers' Guide (draft HTML at SourceForge - [http://finance-quote.sourceforge.net/Hackers-Guide.html](http://finance-quote.sourceforge.net/Hackers-Guide.html)).
* GnuCash Documentation [A.1, “Finance::Quote Sources”](https://www.gnucash.org/viewdoc.phtml?rev=5&lang=C&doc=help) (out of date).

# Finance::Quote Sources
Brief description of currency and quote modules and methods.

## Currency
Describe currency rates functionality. Default module/method and how to change through code and environment variable.

## Individual Sources
Table of individual sources.
| GnuCash Name | Finance::Quote Name | URL, Notes |
| :----------- | :------------------ | :--------- |
| AlphaVantage | alphavantage | '''API Key Required'''
<ol>
<li>Register at https://www.alphavantage.co/ and</li>
<li>Store the key which you got there in <tt>Edit->Preferences</tt> tab <tt>Online Quotes</tt>.</li>
</ol>
Watch the restrictions of the Free API Key in their FAQ!
|

## Multiple or Failover Sources
A failover or multiple source is a method name that is advertised by multiple modules. The built-in failover functionality of Finance::Quote will try the method in each of the modules until one of them results in success.

There are 7 such methods as of 2024-10-22.

| Method | Modules |
| ------ | ------- |
|canada|AlphaVantage, TMX|
|europe|ASEGR, BVB, Bourso, Consorsbank, Sinvestor, Stooq, Tradegate, XETRA|
|india|BSEIndia, NSEIndia|
|nasdaq|AlphaVantage, FinanceAPI, Fool, GoogleWeb, MarketWatch, StockData, YahooJSON|
|nyse|AlphaVantage, FinanceAPI, Fool, GoogleWeb, MarketWatch, StockData, YahooJSON|
|ukfunds|FTfunds, MorningstarUK|
|usa|AlphaVantage, FinanceAPI, Fool, YahooJSON|