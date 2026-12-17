Execute a zero-trust security audit across the target files/changes:
1. Verify all external inputs, file paths, URLs, and SQL statements are strictly validated and escaped.
2. Check that API keys/tokens are stored only in encrypted Vault storage and never logged or exposed.
3. Verify privilege boundaries (`audience`, `publisherTier`, workspace path ownership).
4. List every finding with exploit scenario and exact surgical fix.
