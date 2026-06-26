# CallMeBot WhatsApp Test

A minimal single-file HTML page to test sending WhatsApp messages via the [CallMeBot](https://www.callmebot.com/) API — no backend, no dependencies, just open it in a browser.

## What it does

Sends a WhatsApp message to your phone number using the CallMeBot free API. Useful for testing alert notifications before integrating them into a larger application.

## Setup

### 1. Get your CallMeBot API key

1. Save the CallMeBot number **+34 644 61 71 89** as a contact in your phone (e.g. "CallMeBot")
2. Send the following message to that contact via WhatsApp:

   ```
   I allow callmebot to send me messages
   ```

3. Within a few seconds you'll receive a reply containing your personal API key

### 2. Use the test page

1. Open `index.html` in any browser (no server needed)
2. Fill in:
   - **Phone number** — your number in international format, without `+` (e.g. `31612345678`)
   - **API key** — the key you received from CallMeBot
   - **Message** — whatever you want to send
3. Click the button — the WhatsApp message should arrive within seconds

## Notes

- The CallMeBot API does not include CORS headers, so the browser cannot read the response. The message is sent regardless — check your phone to confirm delivery.
- Free tier limit: 140 messages/day per phone number.
- API endpoint used: `https://api.callmebot.com/whatsapp.php?phone=PHONE&text=MESSAGE&apikey=KEY`

## License

MIT
