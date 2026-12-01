# Summer Body Bot

A Telegram bot for Kesäkuntoon, the inter-guild exercise competition at Aalto University. Students register for their guild, join or create a team, log their weekly exercise and healthy habits for points, and follow the guild, team and personal rankings in the chat. Organisers get the standings as charts and as a PDF for announcements. More than 500 students used it in the 2025 competition.

![A page of the standings PDF: guild logos, total and average points, participants and top members per guild](docs/screenshots/standings-pdf.png)

*The standings PDF that `scripts/generateStatsPDF.js` makes for announcements, here with generated test data.*

## Status

`main` is the version that ran the 2025 competition. The [2025 competition release](https://github.com/EppuRuotsalainen/summer-body-bot/releases/tag/v2025) marks its state when the points were frozen. TypeScript work from December 2025 is on the `review/typescript-main` branch and isn't merged.

More about the project: [case study](https://eppuruotsalainen.com/projects/summer-body-bot/).

## Stack

- **Node.js** – [nodejs.org](http://nodejs.org/)
- **Telegraf** – [telegraf.js.org](https://telegraf.js.org/#/)
- **MongoDB** – [mongodb.github.io/node-mongodb-native](https://mongodb.github.io/node-mongodb-native/)
- **Docker** – [docs.docker.com](https://docs.docker.com/get-docker/)

## Quick start

You need a bot token from [@BotFather](https://t.me/BotFather) and a MongoDB database.

1. Clone the repository:

   ```bash
   git clone https://github.com/EppuRuotsalainen/summer-body-bot.git
   cd summer-body-bot
   ```

2. Create `.env` from the example and fill it in:

   ```bash
   cp .env-example .env
   ```

   `TELEGRAM_TOKEN`, `MONGODB_URI`, `COMPETITION_START_DATE`, `COMPETITION_END_DATE` and `ADMINS` (Telegram user ids) are the ones to set. The comments in `.env-example` explain the rest.

3. Run it with Docker. The image copies `.env` in, so build again after changing it:

   ```bash
   docker build -t summer-body-bot .
   docker run -d --name summer-body-bot summer-body-bot
   docker stop summer-body-bot   # to stop it
   ```

   Or without Docker (Node.js 18 or later):

   ```bash
   npm ci
   npm start
   ```

### Scripts

```bash
npm run populate         # fills the database in MONGODB_URI with test guilds, teams and users
npm run generate-stats   # standings PDF
npm run generate-charts  # SVG charts
```

Run `populate` against a test database only. The other two write their files into the current folder.

## Project Structure

```
.
├── bot.js                           # Telegram bot initialization and middleware configuration
├── database.js                      # MongoDB connection and disconnection logic
├── Dockerfile                       # Docker configuration file
├── package.json                     # Project metadata and dependency definitions
├── config                           # Configuration files and constants
│   ├── constants.js                 # Core constants (env settings, commands, etc.)
│   ├── index.js                     # Consolidated configuration export
│   ├── logger.js                    # Simple logging functions
│   └── multipliers.js               # Point multipliers and activity definitions
├── flows                            # Conversation flows for user interactions
│   ├── adjust-points.js             # Admin flow for adjusting user points
│   ├── create-team.js               # Flow for creating a new team
│   ├── delete-user.js               # Flow for user deletion and cleanup
│   ├── exercise-scores.js           # Flow for logging kilometre‑based or hour‑based exercises
│   ├── index.js                     # Exports all flow scenes for use by the bot
│   ├── join-team.js                 # Flow for joining an existing team
│   ├── register.js                  # Flow for user registration and terms acceptance
│   ├── week-scores.js               # Flow for submitting weekly competition scores
│   ├── information-flows            # Informational flows used in private chats and groups
│   │   ├── help.js                  # Help and commands overview
│   │   ├── how-to-points.js         # Instructions on how to earn points
│   │   ├── start.js                 # Introduction and getting started guide
│   │   ├── stats-info.js            # Overview of statistics and leaderboard commands
│   │   └── terms.js                 # Competition terms and conditions
│   └── statistics-flows             # Flows displaying competition statistics
│       ├── guild-comparison.js      # Detailed guild comparison by averages, totals, and categories
│       ├── guild-standings.js       # Guild standings based on average points
│       ├── team-member-rankings.js  # Rankings of team members for the user's team
│       ├── team-rankings.js         # Team rankings sorted by average points per member
│       ├── top-users.js             # Top 15 participants by total points
│       └── user-summary.js          # Personal points summary for a user
├── scripts                          # Scripts for data population and statistics generation
│   ├── populateTestData.js          # Script to generate sample data for testing
│   ├── generateCharts.js            # Script to generate SVG charts of competition statistics
│   └── generateStatsPDF.js          # Script to produce PDF reports of competition statistics
├── models                           # Mongoose models defining the data schema
│   ├── team-model.js                # Team schema and methods for point aggregation
│   └── user-model.js                # User schema including points, team, and guild information
├── services                         # Business logic for data manipulation
│   ├── point-service.js             # Functions to add, adjust, and aggregate points
│   ├── team-service.js              # Functions to create teams and manage team membership
│   └── user-service.js              # Functions to create, find, delete users and send reminders
├── utils                            # Utility functions and shared code
│   ├── can-add-points.js            # Check if a user can add new points based on submission dates
│   ├── check-private.js             # Ensures certain commands are only used in private chats
│   ├── error-handler.js             # Global error handling and logging
│   ├── exit-on-text.js              # Prompts users to use buttons instead of text replies
│   ├── flow-helpers.js              # Helper functions for interactive inline questions
│   ├── format-list.js               # Utility for formatting lists with padded titles and values
│   ├── is-comp-active.js            # Checks if the competition is currently active
│   ├── schedule-reminders.js        # Schedules weekly reminder messages via node-schedule
│   ├── texts.js                     # Texts and messages used throughout the bot
│   └── validate-team-name.js        # Validates team names for allowed characters and length
└── index.js                         # Application entry point to start the bot and schedule reminders
```

## Credits

- 2024 version: [arttukauppinen](https://github.com/arttukauppinen) and [Mikmokki](https://github.com/Mikmokki)
- 2025 version: [EppuRuotsalainen](https://github.com/EppuRuotsalainen)
- TypeScript work on `review/typescript-main`: [AJBogo9](https://github.com/AJBogo9) and [Tomip123](https://github.com/Tomip123)

## License

MIT, see [LICENSE](LICENSE).
