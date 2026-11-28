# Royal Courier

A card game of bluffing and deduction for 2 to 6 players, played online with friends in the browser. It uses the same 21 cards as the reference card (0 Spy to 9 Princess).

- Seats around an oval table, with a gold glow on whoever's turn it is
- Invite links that open straight to your table, so friends tap the link and join
- A card count showing what has been played, what is in your hand and what is still out there
- Bots to fill empty seats, and a practice mode against bots
- Sound effects with a mute button
- Live "online" count. If someone leaves mid-game, their turns are played automatically.

Online play uses **Firebase** (free plan), so friends don't need any account. The same `index.html` also runs as a Claude artifact, where it uses Claude's built-in storage instead.

---

## The 4 files

| File | What it is |
| --- | --- |
| `index.html` | The whole game (HTML, CSS and JavaScript in one file) |
| `firebase-config.js` | Your Firebase settings. Fill this in. |
| `firestore.rules` | Security rules. Paste them into the Firebase console. |
| `README.md` | This guide |

Only `index.html` and `firebase-config.js` go on your website, and they must stay in the same folder.

---

## Setup (about 10 minutes)

### 1. Create a Firebase project

1. Go to <https://console.firebase.google.com> and click **Create a project**. Pick any name, for example `royal-courier`. Google Analytics is not needed.
2. On the project's home page, click the **Web** icon (`</>`) to add a web app. Give it a nickname. You don't need Firebase Hosting at this step.
3. Firebase shows a `firebaseConfig` object. Copy its values into **`firebase-config.js`**: `apiKey`, `authDomain`, `projectId`, `storageBucket`, `messagingSenderId` and `appId`.
   You can find them again later under **Project settings → General → Your apps → SDK setup and configuration → Config**.

### 2. Turn on anonymous sign-in

**Build → Authentication → Get started → Sign-in method → Anonymous → Enable → Save.**

Players never see a sign-in screen. The game quietly gives each browser its own anonymous id, and the security rules use that id.

### 3. Create the database

**Build → Firestore Database → Create database.**

- Choose **production mode**.
- Pick a location close to your players. For Myanmar, `asia-southeast1` (Singapore) is a good choice. You can't change the location later.

### 4. Publish the security rules

Firestore Database → **Rules** tab → delete everything there → paste the whole of `firestore.rules` → **Publish**.

### 5. Put the site online

Choose **one** of these.

**A. Vercel**

- **From GitHub:** put the files in a GitHub repository, then import it at <https://vercel.com/new>. Choose the framework preset **Other** and leave the build command empty. Click **Deploy** and you get a link like `https://royal-courier.vercel.app`.
- **From a computer:** run `npx vercel` in this folder.

**B. Firebase Hosting**

```bash
npm install -g firebase-tools
firebase login
firebase init hosting      # choose your project; public directory: .  ; single-page app: No
firebase deploy --only hosting
```

`firebase init` creates its own small settings files. Your game is then at `https://YOUR-PROJECT-ID.web.app`.

**C. Any static host**

Upload `index.html` and `firebase-config.js` together, for example with Netlify Drop or GitHub Pages.

### 6. Play

1. Open your site, type your name, and tap **Open a table**.
2. Tap **Invite friends**. On a phone this opens the share sheet (Messenger, Viber, Telegram…). Elsewhere it copies the link.
3. Friends tap the link, type their name and tap **Join table ABCD**. They can also pick your table from **Play online**, or type the 4-letter code.
4. Add bots to fill seats if you like, then tap **Start**.

Seals needed to win depend on the number of players: 6 for 2 players, 5 for 3, 4 for 4, and 3 for 5 or 6.

---

## How the online part works

- Every table is a single Firestore document, `tables/ABCD`, that holds the whole game. Every player's browser listens to it live.
- **Each move is saved in a transaction.** The game reads the table, checks that nobody changed it in the meantime, and writes the new state. If two people act at the same instant, one move counts and the other player sees the table refresh. Moves can never overwrite each other.
- **Joining doesn't need the host.** A friend who opens the invite link seats themselves, even while the host's phone is in another app.
- **Presence.** Each player writes a small "I'm here" heartbeat every 30 seconds, in `tables/ABCD/hb/<id>`. The top bar shows how many players are online. If a player has been gone for about 1.5 minutes, the host's page plays their turns.
- **The host runs the bots.** If the host leaves, the next player still at the table takes over automatically.
- Hidden cards are hidden on screen, but every player can read the whole game state. That's fine for friends, but it isn't tournament-proof.

### Cost

Games among friends fit in Firebase's free **Spark** plan, which includes 50,000 Firestore document reads and 20,000 writes per day. The allowance resets around midnight Pacific time.

A full 6-player table uses roughly 15 writes and 100 reads per minute, which covers several hours of play a day for free. Smaller tables use much less. You can watch your usage under Firestore → **Usage**.

---

## Troubleshooting

| What you see | What to do |
| --- | --- |
| "Online play isn't set up on this site yet" | `firebase-config.js` still has the placeholder values, or wasn't uploaded next to `index.html`. |
| "Firebase sign-in failed (auth/operation-not-allowed)" | Anonymous sign-in is off. Turn it on (step 2). |
| "Firebase sign-in failed (auth/unauthorized-domain)" | Authentication → Settings → **Authorized domains** → add your site's domain (for example `royal-courier.vercel.app`). |
| "Firebase refused the request" / "rules refused it" | Publish `firestore.rules` again (step 4). |
| "Couldn't reach the table" | Check the internet connection, and that the Firestore database exists (step 3). |
| A friend's turn never comes | They may have closed the game. After about 1.5 minutes the host's page plays for them. The host can also tap **Play for them**. |

---

## Changing the game

Everything is in `index.html`:

- **Card names, counts and text:** the `V` list near the top of the script.
- **Seals needed to win:** `GOAL={2:6,3:5,4:4,5:3,6:3}`.
- **Bot names:** `BOTS`.
- **Colors:** the CSS variables at the top of `<style>` (`--felt`, `--gold`, …).
- **Sounds:** the `Sfx` block. All sounds are generated in the browser, so there are no audio files.
