# saltpage

Keep your business ledger and household book by chatting. Say what you sold, bought or spent, and it is written into
your [saltpage](https://saltpage.com) account. saltpage is a bookkeeping service for people in Korea, with a simple
business ledger (간편장부) for sole proprietors and a household book (가계부) for private money.

## Try saying

- "I sold 50,000 won by card today and spent 20,000 won on materials. Add it to my ledger."
- "Put 9,000 won for lunch in my household book."
- "I put 300,000 won into my savings account today."
- "Sum up this month's sales and costs."
- "Change the materials I just added to 25,000 won."
- "Whose pass runs out this week?"
- "Mark Kim Minsu as attended today."
- "Attach the receipt photos in this folder to their entries." (Claude Code, Codex and other apps that can send files)

You can name several entries at once. Korean works just as well.

## Get started

1. Add the plugin and connect saltpage.
2. Sign in to saltpage and press **연결하기** (Connect). If you have no account, you can sign up for free on the way.

The ledger and the members of a shop (회원관리) need a business registered at saltpage. The household book works right
away. You can disconnect at any time on your saltpage account page.

## If something does not work

- **The app says saltpage is not connected:** open the connector's settings in your AI app, connect it again and press
  **연결하기** (Connect).
- **The ledger or the members cannot be used:** register your business at [saltpage](https://app.saltpage.com) first.
- **An entry landed in the wrong book or has a wrong amount:** say so in the chat and it is moved or corrected. You can
  also edit it at saltpage.
- **A file cannot be attached:** connect your Google Drive first. Open any entry at saltpage and press **파일 추가** (Add
  file). An app that cannot send files itself cannot attach them; add the file at saltpage instead.
- **Anything else:** write to help@saltpage.com.

## Data

- The plugin connects to one host only, `app.saltpage.com`: to `https://app.saltpage.com/mcp`, where you sign in with OAuth,
  and to links there, good for an hour, for files you ask to attach. The plugin runs nothing on your computer.
- Entries you ask for are stored in your saltpage account. The AI app can read, add, change and delete entries in both
  books. It can also see your name and nickname, and your business's name and VAT type.
- The AI app can also read and change the members of your business: their passes, pauses, payments and attendance. It
  cannot delete a member. A member's phone number is sent with its middle hidden. The full number, the address, the
  birthday, the email and the notes are sent only when they are asked for.
- An AI app that can send files itself can attach them to an entry of either book. They are kept in your own Google Drive,
  which you connect at saltpage. The AI app learns how many files an entry has, but cannot open them or
  take one off. When it deletes an entry, the files of that entry go to the trash of your Google Drive.
- Your own email and your business registration number are not sent to the AI app. Names written in an entry, such as a
  customer's, are shown with that entry.
- saltpage does not move money, does not file taxes and does not fetch bank or card records by itself.

[Privacy policy](https://saltpage.com/privacy) · [Terms](https://saltpage.com/terms) · help@saltpage.com
