# Countdown Clock: PowerPoint add-in

A live countdown clock (1 to 30 minutes) that you place on any slide. It keeps running during the slide show.

- Click the clock to **start** or **pause**. Hover over it to see **−1**, **+1** and **reset**.
- A gold dot runs round the rim once a minute, and one block per minute shrinks away.
- In the last minute the clock counts down in seconds and turns coral. At zero it shows **"Time's up!"** and plays a chime, if the chime is switched on.
- Click **⚙** (shown only while editing) to set the length, choose minutes or minutes:seconds, pick a colour theme, and switch the chime, auto-start and progress ring on or off. The settings are saved in the presentation.

The add-in has two parts:

| File | What it is |
|---|---|
| `timer.html` + `assets/` | The clock itself: a web page. It must be online at an **https** address. |
| `manifest.xml` | A small file that tells PowerPoint where the clock page is. You install this in PowerPoint. |

---

## Step 1. Put the clock online (free, about 10 minutes)

These steps use **GitHub Pages**, which is free. Any https web host works.

1. Create a free account at **github.com** (skip this if you have one).
2. Click **+ → New repository**. Name it **`countdown-clock`**, choose **Public**, and click **Create repository**.
3. Click **uploading an existing file**. Drag in `timer.html`, `README.md` and the **`assets`** folder, then click **Commit changes**.
4. Open the repository's **Settings → Pages**. Under *Branch*, choose **main** and **/(root)**, then click **Save**.
5. Wait 1 to 2 minutes, then open `https://YOUR-GITHUB-NAME.github.io/countdown-clock/timer.html`. You should see the clock.

## Step 2. Point the manifest at your copy

Open `manifest.xml` in Notepad (Windows) or TextEdit (Mac). Replace **YOUR-GITHUB-NAME** (it appears 4 times) with your GitHub user name, then save.

## Step 3. Install it in PowerPoint

**PowerPoint on the web (simplest)**
Open any presentation and go to **Home → Add-ins → More Add-ins** (or **Insert → Add-ins**). Choose **My Add-ins → Upload My Add-in**, then pick `manifest.xml`.

**PowerPoint on Windows (shared folder)**
1. Make a folder, for example `C:\AddIns`, and copy `manifest.xml` into it.
2. Right-click the folder and choose **Properties → Sharing → Share**. Share it with yourself, then copy the network path it shows (for example `\\MY-PC\AddIns`).
3. In PowerPoint, go to **File → Options → Trust Center → Trust Center Settings → Trusted Add-in Catalogs**. Paste the path into **Catalog Url**, click **Add catalog**, tick **Show in Menu**, then click **OK**.
4. Close and reopen PowerPoint. Go to **Home → Add-ins → Advanced** (or **Insert → My Add-ins**), choose **SHARED FOLDER**, select **Countdown Clock**, and click **Add**.

**PowerPoint on Mac**
Copy `manifest.xml` into `~/Library/Containers/com.microsoft.Powerpoint/Data/Documents/wef`. Create the `wef` folder if it isn't there. Restart PowerPoint, then go to **Insert → Add-ins → My Add-ins**.

**Whole organisation (Microsoft 365 admin)**
An admin can upload `manifest.xml` in the **Microsoft 365 admin centre → Settings → Integrated apps → Upload custom apps**. The clock then appears for every chosen user.

## Step 4. Use it

1. Go to the slide and insert **Countdown Clock** (**Insert → My Add-ins**).
2. Move and resize it like a picture. A square shape works best.
3. Click **⚙** to set the minutes and options, then click **Save and close**.
4. Present as usual. Click the clock when the activity starts.

## Good to know

- The clock page loads from the internet, so **the computer needs internet when the slide opens**. Without internet, use the built-in timers already in the Me Daakye Hu Banbɔ PowerPoint decks.
- Each clock you insert is separate and remembers its own settings.
- If a colleague opens your presentation, PowerPoint may ask them to trust the add-in.
- **"Start by itself"** depends on how PowerPoint loads add-ins during the slide show. If it doesn't start on its own on your computer, just click the clock.
- If you see *"This add-in could not be started"*, check that the address in `manifest.xml` opens the clock in a browser.
