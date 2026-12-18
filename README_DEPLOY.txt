VICKY FF STORE - DEPLOYMENT NOTES
================================

Files
- fff.py: Telegram bot source
- local_products_db.json: four fixed categories; no demo products
- local_users_db.json: preserved original user records
- local_config_db.json: preserved existing payment settings plus new VICKY settings
- requirements.txt: Python dependencies
- .env.example: environment variable template

Install
  python -m pip install -r requirements.txt

Configure
1. Set BOT_TOKEN in the hosting environment (recommended). The existing source
   token remains as a legacy fallback so the supplied bot configuration is not
   silently replaced.
2. Start the bot with: python fff.py
3. Open /admin -> SATYAM API & CHANNEL SETTINGS.
4. Set the Satyam API key. Do not share it in chat or commit it to source control.
5. In Store Builder, open one of the four fixed categories, add a product (shown
   as a Panel in the legacy admin UI), add a validity plan, set both prices, and
   set that plan's Satyam PID. A plan with a Satyam PID is fulfilled via Satyam;
   a plan without a PID continues to use the legacy local-key stock flow.
6. Enable source-channel posting by setting the source channel ID and making
   this bot a member with permission to read channel posts. Set update and proof
   channels separately as needed.

Important safety notes
- Existing FamPay payment code and existing payment JSON credentials were kept.
- Product migrations archive non-fixed legacy categories under legacy_categories
  and expose only the four fixed categories in the user store.
- A Satyam timeout is recorded as UNKNOWN and blocks automatic retry until an
  admin reconciles it. The supplied API contract does not document a status or
  idempotency endpoint, so the bot cannot safely auto-resolve ambiguous timeouts.
- API orders are not live-tested. Configure a test PID/key in a supplier-approved
  test environment before allowing real customer purchases.
- Source-channel/group text, photo, video, document and captions are copied.
  Media-group items are copied individually; album grouping is not reconstructed.
- Admin channel IDs or public @usernames must be supplied and the bot must have
  required membership and permissions. Telegram channel tests are available in
  the settings menu.
- See TEST_REPORT.txt for the exact checks performed and tests not run.

Security
- Rotate credentials if this original ZIP was shared outside your trusted team.
- Keep local_config_db.json and .env out of public repositories/backups.
