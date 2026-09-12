# 🧪 Testing

<p align="justify">
The project includes a small unit test suite that can be run with a single command once the required environment variables are set.
</p>

## Running the tests

```bash
python -m unittest discover
```

<p align="justify">
TELEGRAM_TOKEN and ENCRYPTION_KEY must both be set in the environment first, since importing app.py requires them. A placeholder value works for TELEGRAM_TOKEN and a freshly generated Fernet key works for ENCRYPTION_KEY, so no real bot token or network access is needed to run the suite.
</p>

## What each test file checks

| File | Checks |
|---|---|
| `test_find_response.py` | A generated key always renders wrapped in backticks, so it appears as copyable code in a Telegram reply rather than plain text |
| `test_export_partition.py` | A DM saved entry never appears in a group export and a group saved entry never appears in a DM export. A team export for one group never includes another group's entries. Only /numeric and /alphanumeric carry the credit spending decorator, and /save, /find, /delete, /delete_all_my_data and /export_my_data do not |