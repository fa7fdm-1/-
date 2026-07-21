##import pandas as pd
import sys
import os

def perform_pandas_operations(file_path):
    if not os.path.exists(file_path):
        print(f"Error: File not found at {file_path}")
        return

    try:
        df = pd.read_csv(file_path)
        print("First 5 rows of the DataFrame:")
        print(df.head().to_markdown(index=False))

        # Example: Calculate mean of a numeric column if available
        numeric_cols = df.select_dtypes(include=['number']).columns
        if not numeric_cols.empty:
            col_to_analyze = numeric_cols[0] # Take the first numeric column
            mean_value = df[col_to_analyze].mean()
            print(f"\nMean of column '{col_to_analyze}': {mean_value}")
        else:
            print("\nNo numeric columns found to calculate mean.")

    except Exception as e:
        print(f"An error occurred: {e}")

if __name__ == "__main__":
    if len(sys.argv) < 2:
        print("Usage: python pandas_operations.py <csv_file_path>")
    else:
        perform_pandas_operations(sys.argv[1])

