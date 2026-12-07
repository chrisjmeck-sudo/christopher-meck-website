# Christopher Meck · Final Web Development Project

Extract the ZIP and open the project folder in Visual Studio or Visual Studio Code. This static site does not require a build.

- `index.html` is the professional homepage and HTML résumé.
- `byu-football.html` is the BYU football page and links to the résumé and game.
- `byu-football-pick-em.html` is the single-file football game.

## GitHub Pages

Upload the contents of the extracted project folder to the root of your GitHub repository so that `index.html` is at the top level. In the repository's **Settings → Pages**, choose **Deploy from a branch**, select your branch and **/ (root)**, then save. Open the live URL GitHub displays and check the YouTube and Tableau embeds. For the scratch-page submission, append `byu-football.html` to the live site URL.

## Tableau

The page embeds ESPN The Fan’s fourth-down analysis on Tableau Public. The custom seven-game winning-margin chart is also available on the page with a decade filter.

To use the seven-game dataset in Tableau itself, import `byu-home-wins.csv` into Tableau Public, create a horizontal bar chart with Winning Margin on Columns, and place Rank, Opponent and Year on Rows as discrete fields. Sort by Rank, show a filter for Decade, and add both scores and Key Moment to Tooltip. Publish it to your Tableau Public profile. Use the published view's embed URL in the Tableau iframe and update the link and heading in that section.

## Credits

The professional homepage adapts the attached Start Bootstrap Clean Blog template (MIT). Game facts are linked to BYU Athletics on the football page. The mountain and stadium photos were provided for this project.
