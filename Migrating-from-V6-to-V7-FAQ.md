Will document common questions here on migrating from V6 API to V7 API:

1) Open/High/Low values have moved from StockPrint to StockMarketSummary to cut down on traffic.  The old OpnPrice (in the StockPrint message) is now IniPrice (in the StockMarketSummary message).


