This script reads a folder on my desktop which contains downloaded html files of Yahoo Finance pages. Each stock has its own directory, which is referred to as "each_dir" in the code, and by the actual stock name in the path. It then takes the following elements:

+The script takes the ticker symbol(ticker) by splitting the path of the folder by backslashes and taking the second-to-last one or [-1].

+For each html file, it takes the date(date_stamp) found in the file name and converts it to unix time(unix_time).

+For each html file, it takes the Debt-to-Equity Ratio(value) by splitting the file by the HTML tags surrounding the desired value. Price(stock_price) is taken the same way.

The script also reads YAHOO-Index_GSPC.csv, a file containing SP500 data, and saves it to a dataframe (sp500_df). sp500_df is organized by date, so the script goes goes row by row and saves the adjusted close to the variable sp500_value. Some of the sp500 data is taken on a weekend, so the script will subtract 3 days if the date does not match the day of unix_time. This serves to avoid weekends and 3 day holidays. This is a somewhat crude way to do this task and it can definitely be improved but it is a decent estimation for now.

The above variables(date_stamp,unix_time,ticker,value,stock_price,sp500_value) are taken for every Yahoo HTML file that I have saved. The script appends this information to a Pandas dataframe, and saves it as a csv file. 
