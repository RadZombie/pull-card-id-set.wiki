This tool is able to provide a CSV of all of the Scryfall IDs from any set in its entirety.

To use, run cardSetPull.py, answer the prompts, and the csv containing the Scryfall IDs will be placed in the home folder of the user running the script.

This is particularly useful if you purchase a complete set of a commander or commander anthology release and want to upload the data to lovely places such as archidekt.com via the collection import feature. Here's how:

Please note: this tool only generates a single entry per unique card in a set! For example, in most complete commander sets, there will be a "Command Tower" card for every deck in the set meaning you will have 4 or 5 in the set. This tool will only 1 copy of each unique card, so in this case it will only upload 1 Command Tower.

1. Navigate to your collection in archidekt.com and click on "import".
2. In the pop-up dialogue, select File Type: "CSV", Number of Columns: "1", and for the only Column: "Scryfall ID"
3. Click on "Advanced Options" and deselect "Skip first line of csv (column labels)". (otherwise the first item in the csv file will be skipped as the CSV file this tool provides will not have a header row/column label.
4. Select your preferences of parameters for the rest of the "Advanced Options" section.
5. Drag your csv file in the file upload area.
6. Click "Upload" and you're done! You should see the cards you just uploaded at the top of the listing of your collection.