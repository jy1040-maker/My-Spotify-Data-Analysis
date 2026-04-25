# My-Spotify-Data-Analysis
final date Apr 9th
# 🔍 Project Motivation：

This project explores my personal Spotify journey. As someone who uses music for studying, working, and relaxing, I wanted to go beyond the annual "Wrapped" and extract my own insights from 3 years of raw data. While currently focused on my personal history, the long-term goal is to build a scalable workflow that can analyze data for any Spotify user.

# 📊 My Proposed Project

My project uses 8+ personal Spotify JSON files to output an interactive dashboard showcasing listening patterns and trends. I used Python and SQL (SQLite3) to execute this idea. Using Python allowed me to utilize pandas for data cleaning (merging files, handling UTC to New York time conversions) and hvplot for dynamic visualization. I used SQLite3 to run complex queries, such as categorizing sessions by time of day and calculating skip rates based on msPlayed. For the final output, I used the Panel framework to serve a local web app that displays my results, which can be launched via the panel serve command.

# 🛠 Tools Used

Volumetry: Processed 8 JSON files covering 2.5 years of listening history, providing a comprehensive view of my long-term habits.

User Retention: My Spotify usage shows an upward trend, with a steady increase in both total hours played and the frequency of sessions each year.

Consumption Habits: While I have a core set of favorite tracks, my library is versatile, featuring a high volume of distinct artists. Music remains my primary content, though podcast consumption is growing.

Listening Behavior: Time: Usage peaks during 9-5 work hours and weekday commutes, with a significant shift toward relaxation playlists on weekends.

Device: My phone is the dominant device for on-the-go listening, while desktop usage is strictly reserved for focused work sessions.

Skipping Actions: I tend to skip more frequently on mobile than on desktop. Most skips occur within the first 10 seconds, indicating a quick decision-making process during discovery.

Top Rankings: My top artists and songs remain relatively stable year-over-year, though new podcast entries reflect a shift in my interests toward educational content.

# 📸 Resources & References
Main Inspiration: https://www.youtube.com/watch?v=nHjIsKZ79-M
https://www.youtube.com/watch?v=OLxqUuiwO_g

Tutorials: https://www.python.org/about/gettingstarted/

Data Source: Spotify Extended Streaming History. (How to download: https://www.makeuseof.com/tag/download-privacy-data-spotify/)
# Tableau
https://emerald-tableau-vision.lovable.app/
