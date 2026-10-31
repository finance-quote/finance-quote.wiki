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
Updated 2025-05-29
| GnuCash Name | Finance::Quote Name | URL, Notes |
| :----------- | :------------------ | :--------- |
| AlphaVantage | alphavantage | '''API Key Required'''<ol><li>Register at https://www.alphavantage.co/ and</li><li>Store the key which you got there in <tt>Edit->Preferences</tt> tab <tt>Online Quotes</tt>.</li></ol>Watch the restrictions of the Free API Key in their FAQ!|
| Association of Mutual Funds In India, IN | amfiindia | https://www.amfiindia.com |
| Athens Stock Exchange, GR | asegr | https://www.athexgroup.gr |
| Australian Stock Exchange, AU | asx | https://www.asx.com.au Requires at least F::Q 1.41 to get quotes for stocks starting with 'X', like “XRO”, which are not indices. |
| Italian Stock Exchange, IT | borsa_italiana | https://www.borsaitaliana.it |
| BSE India (formerly known as Bombay Stock Exchange Ltd.), IN | bseindia | https://www.bseindia.com |
| Bucharest Stock Exchange, RO | bvb or tradeville | https://www.bvb.ro |
| Colombo Stock Exchange, LK | cse | https://www.cse.lk |
| comdirect, DE | comdirect | https://www.comdirect.de |
| Consors Bank, DE | consorsbank | https://www.consorsbank.de |
| Deka Investments, DE | deka | https://www.deka.de |
| Financial Times Funds service, GB | ftfunds | https://funds.ft.com |
| Finanzpartner, DE | finanzpartner | https://www.finanzpartner.de |
| Finnhub, US | finnhub | '''API Key Required''' <ol> <li>Register at https://finnhub.io and</li> <li>Export the key as <code>FINNHUB_API_KEY</code> environment variable before starting GnuCash.</li> </ol> |
| FondsWeb, DE | fondsweb | https://www.fondsweb.com |
| GoldMoney precious metals | goldmoney | https://www.goldmoney.com |
| Google Web, US Stocks | googleweb or bats | https://www.google.com/finance |
| MarketWatch | marketwatch | https://www.marketwatch.com |
| Morningstar, JP | morningstarjp | https://www.morningstar.co.jp |
| Motley Fool, US | fool | https://www.fool.com |
| New Zealand stock eXchange, NZ | nzx | https://www.nzx.com |
| National Pension Scheme, IN | npsnav | https://npsnav.in |
| NSE (National Stock Exchange), IN | nseindia | https://www.nseindia.com |
| OnVista, DE | onvista | https://www.onvista.de |
| Paris Stock Exchange/Boursorama, FR | bourso | https://www.boursorama.com |
| S-Investor, DE | sinvestor | https://web.s-investor.de |
| Sharenet, ZA | za | https://www.sharenet.co.za |
| SIX Swiss Exchange, CH | six | https://www.six-group.com includes former sources sixfunds and sixshares |
| StockData | stockdata | '''API Key Required''' <ol> <li>Register at https://www.stockdata.org and</li> <li>Export the key as <code>STOCKDATA_API_KEY</code> environment variable before starting GnuCash.</li> </ol> Watch the restrictions of the Free API Key in their pricing info! |
| Stooq, PL | stooq | https://stooq.com |
| Swiss Fund Data AG, CH | swissfunddata | https://swissfunddata.ch/<br>Obtains quotes for CH Unit Trusts<br>Use ISIN |
| Tesouro Direto bonds, BR | tesouro_direto | https://www.tesourodireto.com.br |
| Toronto Stock eXchange, CA | tsx or tmx | https://money.tmx.com |
| Tradegate, DE | tradegate | Part of https://web.s-investor.de |
| Treasury Direct bonds, US | treasurydirect | https://www.treasurydirect.gov |
| Twelve Data | twelvedata | '''API Key Required''' <ol> <li>Register at https://twelvedata.com and</li> <li>Export the key as <code>TWELVEDATA_API_KEY</code> environment variable before starting GnuCash.</li> </ol> Watch the restrictions of the Free API Key in their pricing info! |
| Union Investment, DE | unionfunds | https://www.union-invest.de |
| US Savings Bonds, US | usbonds | http://www.treasurydirect.gov/BC/SBCPrice - Savings Bond Calculator <br/> Symbol Format - SS-DDDDD-YYYY-MM <br/> <ul> <li>SS    = series (EE, E, or I)</li> <li>DDDDD = denomination</li> <li>YYYY  = year issued</li> <li>MM    = month issued</li> </ul>Example: EE-50-2022-05|
| US Govt. Thrift Savings Plan, US | tsp | https://www.tsp.gov |
| XETRA, DE | xetra | Part of https://web.s-investor.de |
| Yahoo as JSON, US | yahoo_json | https://finance.yahoo.com/  through &quot;JavaScript Object Notation&quot; (query1/v7) |
| Yahoo, US | yahooweb | https://finance.yahoo.com/  through &quot;JavaScript Object Notation&quot; (query2/v1) |
| YH Finance (FincanceAPI) | financeapi | '''API Key Required''' <ol> <li>Register at https://financeapi.net and</li> <li>Store the key which you got there in <tt>Edit->Preferences</tt> tab <tt>Online Quotes</tt>.</li> </ol> Watch the restrictions of the Free API Key in their pricing info! |

## Multiple or Failover Sources
A failover or multiple source is a method name that is advertised/provided by multiple modules. The built-in failover functionality of Finance::Quote will try the method in each of the modules until one of them results in success.

There are 8 such methods as of 2026-09-08.

| Method | Modules |
| ------ | ------- |
|canada|AlphaVantage, TMX|
|europe|ASEGR, BVB, Bourso, Consorsbank, Sinvestor, Stooq, Tradegate, XETRA|
|germany|Comdirect, Consorsbank, Deka, Finanzpartner, OnVista, Sinvestor, Tradegate, Union, XETRA|
|india|BSEIndia, NSEIndia|
|nasdaq|AlphaVantage, FinanceAPI, Finnhub, Fool, GoogleWeb, MarketWatch, StockData, YahooJSON|
|nyse|AlphaVantage, FinanceAPI, Finnhub, Fool, GoogleWeb, MarketWatch, StockData, YahooJSON|
|ukfunds|FTfunds|
|usa|AlphaVantage, FinanceAPI, Finnhub, Fool, YahooJSON|

## API Keys/Tokens
Some of the sources require the user to have an API key, sometimes called a token, to be able to retrieve data. Acquiring a key typically requires the user to create an account on the provider's website. While the sources utilizing API keys are more stable than others, the free/basic keys are limited to the number of requests per day or month. This could be problematic for users that want to get pricing for large numbers of securities or funds.

Current API Keys - 2025-05-30
| Key-Token Name | Usage | Basic Key Limit | Website |
| :------------- | :---- | :-------------- | :------ |
| ALLRATESTODAY_API_KEY | Currency | TBD - There is a lifetime limit | https://allratestoday.com/api/open/latest/ |
| ALPHAVANTAGE_API_KEY | Securities and Currency | 25/Day | https://www.alphavantage.co/ |
| CURRENCYFREAKS_API_KEY | Currency | 1000/Month | https://currencyfreaks.com/ |
| FINANCEAPI_API_KEY | Securities and Currency | 100/Day | https://financeapi.net/ |
| FINNHUB_API_KEY | Securities | 60 per minute | https://finnhub.io/ |
| FIXER_API_KEY | Currency | 100/Day | https://fixer.io/ |
| OPENEXCHANGE_API_KEY | Currency | 1000/Month | https://openexchangerates.org/ |
| STOCKDATA_API_KEY | Securities | 100/Day | https://www.stockdata.org/ |
| TWELVEDATA_API_KEY | Securities | 800/Day? | https://twelvedata.com/ |
