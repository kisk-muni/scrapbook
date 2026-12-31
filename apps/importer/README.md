# importer

importer takes a csv file from survey on students and imports the data in the database

## Usage

```bash
npm run start /path/to/data.csv
```

## Import only posts with a WordPress tag

For a blog that mixes course work with other posts, use a [WordPress tag feed](https://wordpress.com/support/feeds/#specific-feeds) as the portfolio's `feed_url`. For example, if the tag archive is `https://example.wordpress.com/tag/study-notes/`, the feed is `https://example.wordpress.com/tag/study-notes/feed/`. Use the slug from the archive URL. Open the feed first to confirm it contains the intended posts.

Keep the blog address in `url`. The importer sets `feed_url` to the site-wide `/feed` for addresses it detects as WordPress, even if you put a tag URL in the CSV. Set the tag feed on the portfolio record after importing and check it again before re-importing, since the upsert uses both `profile_id` and `feed_url` to identify a portfolio.
