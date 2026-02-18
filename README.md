# 🔮 Ask the Oracle

A web-based interactive game featuring Alara the Oracle, built with HTML, CSS, and JavaScript. Hosted free on GitHub Pages.

## 📁 Project Structure

```
ask-the-oracle/
├── index.html              ← The entire game (open this to play!)
├── README.md               ← This file
└── videos/
    ├── 00_LOGO.mp4          ← Studio logo intro (8 seconds)
    ├── 01_MENU.mp4          ← Start menu background (loops)
    ├── 02_MAIN_MENU.mp4     ← Main menu with Alara (loops)
    ├── 03_CHARACTER_BUILDS.mp4  ← ⬅ ADD YOUR VIDEO
    ├── 04_PC_COMPONENTS.mp4     ← ⬅ ADD YOUR VIDEO
    ├── 05_MUSIC.mp4             ← ⬅ ADD YOUR VIDEO
    ├── 06_TECH_SUPPORT.mp4      ← ⬅ ADD YOUR VIDEO
    └── 07_FASHION.mp4           ← ⬅ ADD YOUR VIDEO
```

## 🎮 Game Flow

1. **Logo Video** → plays once automatically (8s), then fades to...
2. **Start Menu** → "Ask the Oracle" title loops, click START to continue
3. **Main Menu** → Alara asks "What can I help you with?" — 6 buttons:
   - **Character Builds** → plays video, returns to menu
   - **PC Components** → plays video, returns to menu
   - **Career Advice** → launches visual novel, returns to menu
   - **Music** → plays video, returns to menu
   - **Tech Support** → plays video, returns to menu
   - **Fashion** → plays video, returns to menu
4. Each segment has a **"Return to Menu"** button in the top-right corner
5. Videos auto-return to the Main Menu when they finish

---

## 🚀 SETUP GUIDE (Complete Beginner)

### Step 1: Create a GitHub Account
1. Go to [github.com](https://github.com) and click **Sign Up**
2. Follow the prompts to create your free account
3. Verify your email address

### Step 2: Install GitHub Desktop (Easiest Method)
1. Go to [desktop.github.com](https://desktop.github.com) and download the app
2. Install it and sign in with your GitHub account

### Step 3: Create a New Repository
1. Open **GitHub Desktop**
2. Click **File → New Repository**
3. Fill in:
   - **Name**: `ask-the-oracle`
   - **Local Path**: choose where to save it on your computer
   - Check **"Initialize this repository with a README"**
4. Click **Create Repository**

### Step 4: Add Your Game Files
1. Open the folder where GitHub Desktop created the repository
2. Copy ALL the files from this project into that folder:
   - `index.html`
   - `videos/` folder (with all .mp4 files inside)
3. **IMPORTANT**: Add your 5 segment videos to the `videos/` folder with these exact names:
   - `03_CHARACTER_BUILDS.mp4`
   - `04_PC_COMPONENTS.mp4`
   - `05_MUSIC.mp4`
   - `06_TECH_SUPPORT.mp4`
   - `07_FASHION.mp4`

### Step 5: Publish to GitHub
1. Back in **GitHub Desktop**, you'll see all the new files listed as changes
2. At the bottom-left, type a summary like: `Initial game upload`
3. Click **Commit to main**
4. Click **Publish repository** (top bar)
5. Uncheck "Keep this code private" if you want it publicly accessible
6. Click **Publish Repository**

### Step 6: Enable GitHub Pages (This Makes It Live!)
1. Go to [github.com](https://github.com) in your browser
2. Navigate to your repository: `github.com/YOUR-USERNAME/ask-the-oracle`
3. Click **Settings** (tab at the top)
4. In the left sidebar, click **Pages**
5. Under **Source**, select **Deploy from a branch**
6. Under **Branch**, select **main** and **/ (root)**
7. Click **Save**
8. Wait 2-3 minutes, then your game will be live at:
   ```
   https://YOUR-USERNAME.github.io/ask-the-oracle/
   ```

### Step 7: Share Your Game! 🎉
Send that URL to anyone — they can play it in their browser!

---

## ⚠️ Important Notes

### Video File Size Limits
- GitHub has a **100MB per file** limit
- GitHub recommends keeping repositories **under 1GB total**
- If your videos are large, consider:
  - Compressing them with [HandBrake](https://handbrake.fr) (free)
  - Using H.264 codec at medium quality
  - Keeping resolution at 1920×1080 or 1280×720

### If Videos Are Too Large for GitHub
You can host videos externally and update the paths in `index.html`:
1. Upload videos to a service (see options below)
2. In `index.html`, find the `SEGMENT_VIDEOS` object and update the URLs:
```javascript
const SEGMENT_VIDEOS = {
  'character-builds': 'https://your-host.com/03_CHARACTER_BUILDS.mp4',
  // etc.
};
```

**Free video hosting options:**
- **Cloudflare R2** (10GB free)
- **Backblaze B2** (10GB free)
- **GitHub Releases** (2GB per file) — attach videos as release assets

---

## ✏️ Customizing the Visual Novel (Career Advice)

Open `index.html` and find the section labeled `VN_SCRIPT`. This is the visual novel story for the "Career Advice" button. You can edit the script like this:

```javascript
const VN_SCRIPT = [
  {
    type: 'dialogue',          // Simple dialogue — click to advance
    speaker: 'Alara',          // Character name shown
    text: 'Hello adventurer!', // What they say
    bg: 'linear-gradient(...)' // Background color/gradient
  },
  {
    type: 'choice',            // Shows clickable choice buttons
    speaker: 'Alara',
    text: 'What do you choose?',
    choices: [
      { text: 'Option A', next: 3 },  // Jumps to index 3
      { text: 'Option B', next: 6 },  // Jumps to index 6
    ]
  },
  {
    type: 'dialogue',
    speaker: 'Alara',
    text: 'The end!',
    end: true   // ← When clicked, returns to main menu
  }
];
```

**Tips:**
- `next` values in choices refer to the array index (starting from 0)
- Add `end: true` to the last dialogue in each path
- You can add as many dialogue steps and choices as you want
- Background images can be added later too (see comments in code)

---

## 🛠 Troubleshooting

| Problem | Solution |
|---------|----------|
| Video doesn't play | Make sure the filename matches exactly (case-sensitive!) |
| "Video not found" alert | Add the missing .mp4 file to the `videos/` folder |
| Game won't load | Open browser console (F12) and check for errors |
| START button doesn't work | Click directly on the "START" text area in the video |
| GitHub Pages shows 404 | Wait 5 minutes after enabling Pages; check the branch is set to `main` |

---

## 📝 Updating Your Game Later

Whenever you want to make changes:
1. Edit the files on your computer
2. Open **GitHub Desktop**
3. You'll see the changes listed
4. Write a summary, click **Commit to main**
5. Click **Push origin** (top bar)
6. Changes go live in 1-2 minutes!

---

Built with ❤️ by -273.15°C/-459.67°F Games
