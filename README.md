# Tesla and GameStop share prices and revenue

How did each company's share price move alongside reported revenue? This IBM Coursera assignment brings together historical prices and revenue tables from two different sources.

[Open the assignment notebook](Final%20Assignment.ipynb)

## My contribution

I wrote the exercise solutions to request price histories for Tesla and GameStop with `yfinance`, move the date index into a column and extract revenue from course-hosted HTML using Requests and Beautiful Soup. I prepared the pandas tables and paired each company's data in calls to the supplied chart function.

The course provided the prompts and Plotly helper. The two panels show closing price in US dollars and revenue in millions of US dollars along a shared time axis.

## Environment and limitations

The notebook uses Jupyter, Python, yfinance, pandas, requests, beautifulsoup4, html5lib, plotly and nbformat. It requests external data and assumes the mamba package manager is available.

The revenue loops use `DataFrame.append`, which is unavailable in pandas 2.0 and later. Both parsers select the first HTML table body. Check the table heading and date intervals before treating the figures as quarterly revenue. A change in page layout could put annual figures in the same chart.

[Technical notes](docs/technical-notes.md)
