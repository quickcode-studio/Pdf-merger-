# Pdf-merger-
Simple Python script to merge multiple PDF files into one.

import pandas as pd
import sys

def clean_csv(input_file, output_file):
    try:
        df = pd.read_csv(input_file)

        # Remove duplicate rows
        df = df.drop_duplicates()

        # Strip spaces from text columns
        df = df.applymap(lambda x: x.strip() if isinstance(x, str) else x)

        # Save cleaned file
        df.to_csv(output_file, index=False)
        print(f"✅ Cleaned file saved as {output_file} ({len(df)} rows).")

    except Exception as e:
        print("❌ Error:", e)

if __name__ == "__main__":
    if len(sys.argv) < 3:
        print("Usage: python clean_csv.py input.csv output.csv")
        sys.exit(1)

    input_file = sys.argv[1]
    output_file = sys.argv[2]
    clean_csv(input_file, output_file)
