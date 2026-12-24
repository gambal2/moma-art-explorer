# MoMA Art Explorer

[![MoMA Art Explorer](thumbnail.png)](https://gambal2.github.io/moma-art-explorer/)

**[Open the live page](https://gambal2.github.io/moma-art-explorer/)**

I cleaned MoMA's on-view collection in Excel and built an interactive page that finds any artist's work by nationality, name and year.

## What it does

Pick a nationality and the artist list narrows to match. Pick an artist and you see how many of their works are on display, the years of the earliest and latest, and the full record and image of a single piece. Add a minimum year and the page finds their earliest work from that point on.

## How I solved it

1. **Clean and prepare the data (Excel).** I looked up the artist for each of the 1,142 artworks, including 52 that list several artist IDs in one cell. I also pulled a four-digit year out of free-text dates and removed the extra characters from the gallery locations.
2. **Extract artist information (web page).** Two linked dropdowns drive the count, earliest year and latest year, with the working shown under each result.
3. **Display their work (web page).** A validated Min Year box filters the artist's works, and the earliest one is shown with its details and image.

## Files

| File | Contents |
|---|---|
| `index.html` | The whole page, with the data built in |
| `MoMA_OnView_Cleaned.xlsx` | The cleaned workbook, with the Artist and CleanDate formulas (needs a recent version of Excel) |
| `thumbnail.png` | Project thumbnail |

## Data

[Download the source data](https://maven-datasets.s3.us-east-1.amazonaws.com/MoMA+Collection/MoMA+Art+Collection.zip) (10.5 MB zip). Artwork images load from moma.org and belong to their respective rights holders. This is a personal project and is not affiliated with MoMA.
