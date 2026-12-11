WEDDING INVITATION TEMPLATE – VENUE UPDATE

Upload all these files together to the GitHub Pages repository root:
- index.html
- groom.json
- bride.json
- wedding-venue.json
- reception-venue.json
- bor.png
- kone.png

Venue setup:
1. Open wedding-venue.json to set the wedding venue name, full address and Google Maps link.
2. Open reception-venue.json to set the reception venue name, full address and Google Maps link.
3. Copy the Google Maps share link from Google Maps and paste it between the quotes after "mapLink".
4. Save the JSON files and commit/upload them to GitHub.

Example:
{
  "venueName": "Chaitanya Community Hall",
  "address": "Kankpur, West Bengal, India",
  "mapLink": "https://maps.app.goo.gl/your-real-share-link"
}

The website displays the venue name and address automatically. The Google Maps button appears only when a valid Google Maps HTTPS link is provided. Wedding venue appears below the wedding calendar; reception venue appears below the reception calendar.

Keep the existing wedding/reception date settings in index.html unchanged unless you need to change the dates.
