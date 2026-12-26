# Kids TV

A simple YouTube player for young children, for iPad and iPhone. Your child watches a playlist you choose, and a short quiz of 3 questions appears every few minutes of watching.

**Open it here:** https://hanpergmail.github.io/kidstv/

- Big buttons for Watch, My videos and Search
- Picture searches, such as dinosaurs or trains, for children who can't type yet
- Quizzes for different ages: picture quizzes for children who don't know numbers yet, then levels that mix pictures with numbers, from counting to sums up to 1000
- Search can be turned off, so only your playlist is available
- Settings are behind a passcode only you know
- Works upright and sideways
- A soft, warm look by day and a dim one when the device is in Dark Mode. To switch by itself in the evening, set **Settings → Display & Brightness → Automatic** on the device.

## What you need

- An iPad or iPhone
- A YouTube playlist set to **Public** or **Unlisted**. Private playlists don't work.
- A free YouTube API key, if you want search and video titles. The playlist plays without one.

## 1. Create a YouTube API key

This is easiest on a computer.

1. Sign in to the [Google Cloud console](https://console.cloud.google.com/) and create a project. Any name is fine.
2. Open [YouTube Data API v3](https://console.cloud.google.com/apis/library/youtube.googleapis.com) and press **Enable**.
3. Open [Credentials](https://console.cloud.google.com/apis/credentials), then choose **Create credentials** and **API key**.
4. Limit the key, so it is of little use to anyone else:
   - **Application restrictions:** choose **Websites** and add `https://hanpergmail.github.io/*`. If you host your own copy, use its address instead.
   - **API restrictions:** choose **Restrict key** and select only **YouTube Data API v3**.
5. Save. The limits can take about 5 minutes to start working.

Google's own guide is [Manage API keys](https://docs.cloud.google.com/docs/authentication/api-keys).

> **Keep the key private.** Type it only into the app's settings. Never put it in this repository, which anyone can read.

## 2. Allow the websites in Screen Time, if the device is restricted

Skip this step if the device can open any website. This is a setting on the device, separate from the API key's website list in step 1.

If Screen Time allows only approved websites, add these two:

| Website | Needed for |
| --- | --- |
| `hanpergmail.github.io` | Opening Kids TV. If you host your own copy, use its address instead. |
| `youtube.com` | Playing videos. You don't need the YouTube app. |

Where to add them depends on the device's version:

- **iOS or iPadOS 27, with Family Sharing:** on your own device, open **Settings**, tap **Family**, then your child's name. Tap **Apps & Websites**, tap the **Add** button and enter the website. Check that it appears under **Allowed**.
- **iOS or iPadOS 26 and earlier:** on your child's device, open **Settings**, then **Screen Time**, then **Content & Privacy Restrictions**. Tap **App Store, Media, Web & Games**, then **Web Content**. Under **Only Approved Websites**, add the website.

To check, open both websites in Safari on your child's device. If Kids TV then works but something is still missing, also allow `googleapis.com` (search and video titles), `ytimg.com` (video pictures) or `googlevideo.com` (the videos themselves).

Allowing `youtube.com` also lets your child open YouTube in Safari, so don't skip step 5.

## 3. Add Kids TV to the Home Screen

1. On the iPad or iPhone, open https://hanpergmail.github.io/kidstv/ in **Safari**.
2. Tap **Share**, then **Add to Home Screen**. If you see **Open as Web App**, turn it on.
3. Tap **Add**, then open Kids TV from its new icon.

Do this before entering any settings, because the icon and Safari can store settings separately.

## 4. Enter your settings

1. Tap **Parents** and choose a 4-digit passcode. You'll need it each time you open the settings. (A device set up before passcodes were added asks one long multiplication first.)
2. Fill in the settings:

| Setting | What it does |
| --- | --- |
| YouTube playlist link | The videos under My videos. In YouTube, open the playlist, tap **Share**, then copy the link. |
| YouTube API key | The key from step 1. |
| Search | **On** searches all of YouTube with its strict filter. **Off** leaves only your playlist. |
| Search pictures | The pictures on the Search screen, such as `🦕 Dinosaurs, 🚂 Trains`. "for kids" is added to every search, typed ones too. |
| Level | Every quiz mixes its questions at random. **Pictures only**: for children who don't know numbers yet. **Easy**: pictures, counting to 5 and adding up to 5. **Medium**: pictures and patterns, adding and taking away up to 10. **Hard**: harder pictures and patterns, adding and taking away up to 20, and times tables up to 5 × 5. **Harder**: up to 100, and times tables up to 9 × 9. **Expert**: up to 1000. Turn a voice on for younger children, so they hear the question. |
| Voice | Reads the quiz aloud in Chinese or English, or stays off. |
| Minutes between quizzes | How long your child can watch before the next quiz. |
| After a wrong answer | Keeps each quiz at 3 questions, or adds an extra question for each one answered wrong, up to 10 in all. |

3. Tap **Save**.

Settings stay on that device only, so repeat steps 2 to 4 on each iPad or iPhone.

## 5. Lock the device to Kids TV

YouTube's player contains links that open YouTube itself, and YouTube doesn't allow apps to remove them. Apple's [Guided Access](https://support.apple.com/en-us/ht202612) keeps your child in Kids TV.

1. In the device's **Settings**, go to **Accessibility**, then **Guided Access**. Turn it on and set a passcode.
2. Open Kids TV and triple-click the side button on iPhone, or the top button on iPad. On devices with a Home button, triple-click that instead.
3. Tap **Start**.

To finish, triple-click again and enter the passcode.

## Good to know

- **No filter is perfect.** Strict filtering can miss things. For the most control, turn Search off and use your own playlist. When a video pauses, Kids TV shows its own screen instead of YouTube's suggestions, but they can still appear for a moment.
- **Search limit:** YouTube allows 100 searches a day by default, shared by every device that uses the same key. Scrolling far down the results can use up to 4. Each device remembers its searches for a day, even after closing, so repeating one is free. If the limit runs out, older results still show for up to 30 days.
- **Watching sideways:** the menu hides. Tap ☰ to bring it back for 3 seconds.
- **During a quiz:** a parent can tap the gear, then **Reset timer**, to skip it.
- **Wrong passcode:** after every 5 wrong tries there is a wait of 1 to 5 minutes.

## If something goes wrong

| Problem | Try this |
| --- | --- |
| "Search is resting" | Open Parents. The reason is shown under the API key. |
| You forgot the passcode | Tap **Parents**, then **Forgot passcode?** Answer 3 long multiplications (a calculator is fine) and choose a new one. Your settings stay. If your old passcode suddenly stops working, someone else may have done this. |
| My videos is empty | Check the playlist link, and that the playlist is Public or Unlisted. |
| "Can't reach YouTube" | Check the internet connection, then tap **Try again**. If search works but videos don't, the device is probably blocking youtube.com. Allow it as in step 2, and check Screen Time for any time limit on YouTube. |
| A video doesn't play | Open Parents. The reason is shown under the playlist link. |
| An update hasn't appeared | Close Kids TV fully and reopen it. It can take about 10 minutes. |

## Host your own copy

The whole app is `index.html`, plus an icon. There is nothing to build.

1. Fork this repository.
2. In your copy, go to **Settings**, then **Pages**. Under **Branch**, choose **main** and **/ (root)**, then press **Save**.
3. Your address will be `https://YOUR-GITHUB-NAME.github.io/kidstv/`. Add it to your API key's website restriction.

Kids TV isn't made by or connected with YouTube or Google.
