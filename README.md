# Mean Reversion Strategy

## Summary

This compact notebook:

1. **Tests 20 top cryptocurrencies** - Automatically fetches data for the most popular cryptos
2. **Optimizes parameters** - Grid search across multiple parameter combinations
3. **Finds best strategy** - Identifies the most profitable crypto + parameter combination
4. **Compact code** - Removes unnecessary features, focuses on core functionality
5. **Exports results** - Saves best parameters and summary for future use

## Key Features:

- Mean reversion strategy using Bollinger Bands
- **LONG positions** when price hits **lower band**
- **SHORT positions** when price hits **upper band**
- CLOSE positions when price returns to moving average
- Stop loss protection for both LONG and SHORT positions
- **Averaged optimization** - Tests each parameter combination across ALL cryptos
- **Summary tables** - Shows which parameters work best on average
- **Performance breakdown** - Detailed results for each cryptocurrency
- Export to CSV for further analysis

## Usage:

Run all cells to automatically find the best strategy parameters for the current market conditions.

## Output Files:

- `mean_reversion_averaged_results.csv` - All parameter combinations ranked by average return
- `mean_reversion_best_params_by_crypto.csv` - Performance of best parameters on each crypto
- `mean_reversion_summary.csv` - Summary of best parameters for each crypto

## Strategy Details:

### Entry Signals:

- **LONG**: When price hits or drops below the lower Bollinger Band
- **SHORT**: When price hits or rises above the upper Bollinger Band

### Exit Signals:

- **LONG Exit**: When price returns to or crosses above the moving average
- **SHORT Exit**: When price returns to or crosses below the moving average

### Stop Loss:

- **LONG Stop Loss**: If price drops by the stop loss percentage
- **SHORT Stop Loss**: If price rises by the stop loss percentage

## Performance Metrics:

- Average Return (%) - Average return across all tested cryptos
- Win Rate (%) - Percentage of profitable trades
- Profit Factor - Ratio of gross profit to gross loss
- Profitable Cryptos - Number of cryptocurrencies that were profitable
- Return Standard Deviation - Consistency of returns across cryptos

## Visualization

To save performance charts:

1. Run the visualization cells in the notebook
2. The plots will display the cumulative returns for selected cryptocurrencies
3. Right-click on each plot and select "Save image as..." to save the images

Expected results:

### Performance with Custom Parameters (BB=25, Std=2, MA=20, SL=3%)

![Custom Parameters Performance](images/custom_parameters.png)
