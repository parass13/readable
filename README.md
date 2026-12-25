**Keep Supabase Alive**

Automated GitHub Actions workflow that sends lightweight, scheduled REST API queries to Supabase Free-tier projects so they stay active and avoid automatic pausing after 7 days of inactivity.

How It Works

1. Scheduled Triggers: A GitHub Actions cron workflow runs twice a week—every Monday and Thursday at 12:00 UTC—alongside a manual trigger (workflow_dispatch) for on-demand testing.
2. Lightweight Database Read: Using curl, the runner sends a read-only GET request (limit=1) to a dedicated keep_alive table in each configured Supabase project.
3. Zero Exposed Credentials: Project URLs and public keys are stored securely in GitHub Repository Secrets, keeping the workflow file completely safe to host in a public repository. [1] (/goto?url=CAESggEBxCJF1_TzjRqVR1fWVzjNfA9t8MJvmOWx6sM-AsqTHDmKarXJOLS8qHrnkX8MJLxnbkD2qC-ZMWbs4JrlJDEy1BWGMShvszUWjOmiNnjJhtxlkv93PRxxkvGm90rO4fwS3t9hyY2zZssW7FG5H8cncRvlXkljZu_blF2_SZ5CqoWC)


Maintenance Notes

• 60-Day GitHub Schedule Rule: GitHub automatically pauses scheduled (cron) workflows if a repository has no new commits for 60 days. If you receive an email notice from GitHub, open the Actions tab and click Enable workflow.
• Best-Effort Keep-Alive: Scheduled pings help maintain regular database traffic, though Free-tier projects do not carry an uptime SLA—always keep an eye on your inbox for any Supabase inactivity notices. [1] (/goto?url=CAESqgEBxCJF1-3HjWJSTPT8gB9P7NB9fro3QfmRZivNxrkrkE7nAFXiNp9hClQwDcT51c-xiOYxnCCVkuURZvS1F7bUVWcI0YpRVrVDe0z2HSF9Vmb_PbARSRx9y_d2WAOstcM0gFon85F5LVLxBSpadT8aYjMmqXO74YSO7hVIH7Q3WOecyie44K2uztfNyyO1Nl5TpmSewFzs2w8XAUPpyJ2YgQLVNvXkGxhPAw)
To add it, click the green Add a README button on your repository's main page, paste the content inside, and click Commit changes....
Would you like to include a live GitHub Actions status badge at the top of the README so you can see at a glance whether the latest ping passed?
