# Copilot Instructions - Business Analysis Project

## Project Overview
This is a **business data analysis and association rule mining system** for retail goods. It analyzes product purchase patterns to discover frequently co-purchased items using the Apriori algorithm. Key workflows: data loading → exploratory analysis → market basket analysis → rule generation → visualization.

## Architecture & Data Flow

### Key Components
1. **Data Layer** (`data/GoodsOrder.csv`, `data/GoodsTypes.csv`)
   - **GoodsOrder**: Transaction-level data with `id` (order ID) and `Goods` (product name)
   - **GoodsTypes**: Product catalog mapping `Goods` → `Types` (category/classification)
   - Encoding: **GBK** (Chinese text) - always use `encoding='gbk'` when reading CSVs

2. **Algorithm Module** (`code/Apriori.py`)
   - Core implementation of Apriori algorithm for frequent itemset mining
   - Key functions:
     - `createC1(dataSet)`: Generate 1-item candidates
     - `scanD(D, Ck, minSupport)`: Calculate support and filter by threshold
     - `aprioriGen(Lk, k)`: Generate k-i0tem candidates with pruning
     - `apriori(dataSet, minSupport)`: Main algorithm - returns frequent itemsets `L` and `supportData`
     - `calcConf()` and `gen_rule()`: Generate association rules with confidence and lift metrics

3. **Analysis Notebook** (`code/experiment.ipynb`)
   - Sequential exploratory analysis sections (代码8-1 through 代码8-7)
   - Performs data transformation for Apriori input format (transaction lists)
   - Generates visualizations (bar charts, pie charts)

## Critical Patterns & Conventions

### Data Pipeline Pattern
```python
# Always follows this sequence:
1. Load data with GBK encoding
2. Merge GoodsOrder + GoodsTypes via `pd.merge()`
3. Aggregate by grouping: `data.groupby(['column']).sum().reset_index()`
4. Transform product names: consolidate multiple items per transaction
   - Use lambda: `data['Goods'].apply(lambda x: ','+x)`
   - Split into lists: `p = i[0].split(',')`
5. Pass list-of-lists to apriori()
```

### Transaction Format Requirement
- **Input to Apriori**: List of lists where each inner list is items in a transaction
- Example: `[['product_A', 'product_B'], ['product_C'], ...]`
- **NOT** dictionaries or DataFrames - must be simple lists/frozensets

### Visualization Conventions
- Always set Chinese font: `plt.rcParams['font.sans-serif'] = 'SimHei'`
- Set figure size early: `plt.figure(figsize=(8, 6))`
- Save outputs to `../tmp/` directory (PNG files)
- Bar charts: `plt.barh()` for horizontal layout (better for Chinese labels)
- Pie charts: use `explode` parameter for spacing emphasis

### Support & Confidence Parameters
- **minSupport**: Typically 0.02 (2%) - frequency threshold for itemsets
- **minConf**: Typically 0.35 (35%) - confidence threshold for association rules
- Rule also requires **lift > 1** for meaningful associations
- Support/Confidence are printed with `round(..., 6)` for 6 decimal places

## Development Workflow

### Running Analysis
```
1. Open experiment.ipynb in Jupyter/VS Code
2. Run cells sequentially - each section builds on previous data state
3. Verify intermediate outputs in console and check ../tmp/ for generated files
```

### Common Modifications
- **Adjust sensitivity**: Change `minSupport` (higher = fewer itemsets, faster)
- **Stricter rules**: Increase `minConf` to filter weaker associations
- **Category filtering**: Use `loc[data['Types'] == 'category_name']` for subset analysis (see 代码8-5)
- **Export results**: CSV output uses `encoding='gbk'` and `index=False`

## Important Gotchas
- **String encoding**: CSV files are GBK-encoded for Chinese characters - never use default UTF-8
- **Support calculation**: `supportData` is a dict keyed by frozenset items, not string names
- **Duplicate handling**: Apriori uses frozenset for uniqueness - ensure no duplicate items in transactions
- **Rule generation**: `gen_rule()` requires minimum 2-item frequent sets; 1-item sets don't generate rules
- **Variable lifecycle**: notebook cells reuse variables - `data` and `sort_links` are transformed multiple times
