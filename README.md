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

greeting": "Hi! Thank you for downloading Jayson.",
  "message": "Jayson is a simple yet powerful JSON viewer that makes it easy to browse JSON.\n\nJayson was designed to make it easy to import JSON from any part of iOS. For more information on this, navigate to the \"view_from_sources\" key of this document.",
  "release_year": 2019,
  "view_from_sources": [{
    "title": "Clipboard",
    "description": "When you open Jayson, you'll see a clipboard icon in the upper right corner. Press it to parse the contents of your clipboard as JSON. If you have a link in your clipboard, Jayson will ask if you want to load the contents of the link and parse it as JSON."
  }, {
    "title": "Shortcuts",
    "description": "Jayson was designed to integrate well with the Shortcuts app. For more information on this, please visit settings and see the videos in the \"Getting Started with Siri Shortcuts\" guide."
  }, {
    "title": "Share Sheet",
    "description": "You can view JSON text and files from any app that use the Share Sheet. For more information on this, please visit settings and see the videos in the \"Using the Share Sheet Actions\" guide."
  }, {
    "title": "URL Scheme",
    "description": "Jayson has a URL scheme that supports parsing text, reading contents of the clipboard as JSON and loading a URL and parsing its contents as JSON. You can find the documentation of the URL scheme in settings."
  }]
}